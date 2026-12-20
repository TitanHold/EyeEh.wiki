# Security and Edge Hardening

This document defines the threat model, primary-code-verified `titanhold.ca` edge-coexistence blueprint, exact Wirefilter expressions, measured character budgets, upstream quarantine controls (`E6`), Zero-XSS pipeline (`E7`), and supply-chain hygiene (`E10`–`E12`) for **EyeEh** (`https://eyeeh.titanhold.ca` and `https://eyeeh-data.titanhold.ca`).

> [!IMPORTANT]
> **Related Docs:** [Home](Home) · [Architecture & Quota Design](Architecture-and-Quota-Design) · [UI & Data Contracts](UI-and-Data-Contracts) · [Canadian Service Catalog](Canadian-Service-Catalog) · [Implementation Roadmap & Runbook](Implementation-Roadmap-and-Runbook) · [ADRs & Audits](Architecture-Decision-Records-and-Audits)

---

## 1. Threat and Abuse Matrix

EyeEh is designed and operated to survive adversarial internet traffic at \$0/month on a shared Cloudflare Free-tier account alongside `titanhold-intel` (`ops.titanhold.ca`), `titanhold-agent-intake` (`intake.titanhold.ca`), and `agy-ssh.titanhold.ca`.

| Threat Vector | Blast Radius / Abuse Goal | Primary Controls | Residual Risk & Backstop |
| :--- | :--- | :--- | :--- |
| **Query-string cache busting** (`GET /v1/status.json?r=1..N`) | Bypass CDN cache, inflate R2 Class B reads past `10M/month` (\$0.36/M overage) | `http_request_transform` strips `uri.query` on `eyeeh-data.titanhold.ca`; Cache Rule sets `cache: true`, Ignore Query String, and `edge_ttl.mode: "respect_origin"` (`E4`) | \$1 Cloudflare account billing alert; Smart Tiered Cache collapses PoP misses |
| **Random-path `404` flooding** (`GET /<random-hex>`) | Every unknown key triggers an uncached R2 Class B `HEAD`/`GET` lookup, exhausting `10M/month` | Exact **39-path allowlist** + `GET`/`HEAD` lock in `ceh_waf_1` (`403` at WAF Phase 1, `0` R2 reads) (`E4`) | If `ceh_waf_1` nears `4,096` chars later, shift allowlist to Single Redirect fallback (§3.3) |
| **Shared-account D1 / Worker / Cron starvation** | Runaway poller consumes `100K/day` D1 writes or `5M/day` reads, starving `titanhold-intel` / `titanhold-agent-intake` | Public reads hit **0** Workers (`E1`); `1` Cron (`*/2 * * * *`, account `4/5`) (`E2`); coalesced D1 schema + `quota_ledger` `CHECK` constraints (`d1_writes <= 25,000`, `d1_reads <= 500,000`, `r2_class_a <= 5,000`) (`E5`) | TypeScript verifies `meta.rows_written > 0`; circuit breaker skips writes until next UTC day |
| **Upstream SSRF & redirect hijacking** | Compromised vendor feed redirects poller to RFC 1918, link-local, ULA, metadata IP, or arbitrary external host | Static HTTPS port-443 `allowed_hosts` per service; reject IP literals & private ranges; `redirect: "manual"`, max `1` allowlisted HTTPS hop; zero auth/cookie headers (`E6`) | DNS rebinding mitigated by Cloudflare Workers egress isolation + strict host allowlist |
| **`128 MB` / `10 ms` XML & JSON memory/CPU bombs** | Billion-laughs DTD expansion, giant history JSON (`> 300 KB`), or stalled HTTP bodies crash the isolate | Smallest official endpoints (`status.json` + `incidents/unresolved.json`, Google Atom `8–37 KB`); `<= 512 KB` streaming cap; `AbortSignal.timeout(4000)`; mandatory `await res.body?.cancel()`; linear non-DTD XML token parser capped at `20` entries (`E3`, `E6`) | `4` concurrent fetch cap keeps isolate peak RAM far under `128 MB` |
| **Stored XSS via hostile vendor payloads** | `<script>`, `javascript:` links, SVG event handlers, or raw `CDATA` execute in visitor browsers | HTML stripped at ingestion (`title <= 160`, `summary <= 400`); incident URLs validated against `https://` + `allowed_hosts`; Atom `<summary type="text">`; hardcoded-name SVGs; DOM `textContent` / `createElement` only (`E7`) | `site/_headers` CSP + `ceh_hdr_2` `Content-Security-Policy: default-src 'none'; sandbox` |
| **R2 CORS cache-poisoning race** | Dynamic `Origin` header caches headerless or wrong-origin response for `60s`–`300s`, breaking `fetch()` or embeds | **No `Vary: Origin`**; unconditional `ceh_hdr_2` sets `Access-Control-Allow-Origin: *` and `Cross-Origin-Resource-Policy: cross-origin` post-cache on `eyeeh-data.titanhold.ca` (`E8`) | Simple `GET`/`HEAD` only; zero credentials or CORS preflight `OPTIONS` |
| **`titanhold.ca` ruleset clobbering** | Full-phase `PUT` silently deletes `ceh_waf_5` (`agy-ssh.titanhold.ca`), `intake`/`ops`/`mta-sts` clauses, `ceh_hdr_2`, or `ceh_cfg_1..2` | Live `~/backups/` (`chmod 600`) + immediate rollback `--validate-only`; scoped single-zone config; live-`ceh_` subset check; native `cf 1.1.0` OAuth `--validate-only` + `replace` (`E8`) | 2-minute restore from stripped `*-rollback.json` files (see [Implementation Roadmap & Runbook §4.6](Implementation-Roadmap-and-Runbook)) |
| **Free-plan Bot Fight Mode interaction** | Inline JS detection breaks strict CSP on `eyeeh.titanhold.ca`; non-skippable JS challenges could affect RSS/Camo on `eyeeh-data.titanhold.ca` | `site/_headers` keeps `'unsafe-inline'` in `script-src` only for Bot Fight Mode; `ceh_waf_2..4` add `eyeeh-data.titanhold.ca` to `skip_hosts` (`E8`, `E9`) | Empirical Wave 4 probe with RSS, `curl`, and GitHub Camo User-Agents (§4) |
| **Supply-chain & secret/ID leakage** | Compromised npm postinstall script, committed D1 UUID / account ID, or leaked Cloudflare token | `"dependencies": {}`, `"allowScripts": ["workerd", "esbuild"]`, `gh api advisories` pre-check, route-less poller with zero API tokens (`E2`), placeholder `wrangler.jsonc`, `verify_repo.py` UUID/hygiene scan (`E11`) | Gitignored `wrangler.deploy.jsonc`; `64`-char SHA-256 Git + pinned `actions/checkout@v7` |

---

## 2. `titanhold.ca` Edge Coexistence Blueprint (`ceh_*` Preservation)

EyeEh shares the `titanhold.ca` Free-plan zone, which already uses all **5 of 5** custom WAF rule slots (`ceh_waf_1..4` from `profile: "open_source"` plus `ceh_waf_5` protecting `agy-ssh.titanhold.ca`). **Never** add a 6th WAF rule and **never** run bare `build_blocklist.py` or `apply_hardening.py` against a stale 5-zone `config.json`.

### 2.1 Edge Evaluation Pipeline

```mermaid
flowchart TB
    CLIENT["Client / Browser / RSS / GitHub Camo"] --> EDGE{"Cloudflare Edge (titanhold.ca)"}
    EDGE -->|"Host: eyeeh.titanhold.ca"| PAGES_WAF["ceh_waf_1..4 + ceh_cfg_1 (disable_rum: true)"]
    PAGES_WAF --> PAGES["Cloudflare Pages 'eyeeh' (pure-static site/)"]
    PAGES --> SITE_HDR["site/_headers CSP + COOP + CORP: same-site"]

    EDGE -->|"Host: eyeeh-data.titanhold.ca"| WAF1["Phase 1: ceh_waf_1 (GET/HEAD + 39-path block -> 403)"]
    WAF1 -->|"Allowed path"| WAF24["ceh_waf_2..4 (skip_hosts exempts eyeeh-data)"]
    WAF24 --> RW["http_request_transform (strip uri.query -> '')"]
    RW --> CACHE["http_request_cache_settings (Ignore QS, respect_origin)"]
    CACHE -->|"MISS (Smart Tiered Cache)"| R2["R2 Custom Domain 'eyeeh-snapshots' (minTLS 1.3, h2)"]
    CACHE -->|"HIT"| HDR["http_response_headers_transform: ceh_hdr_1 -> ceh_hdr_2"]
    R2 --> HDR
    HDR --> RESP["CORP: cross-origin, ACAO: *, CSP: default-src 'none'; sandbox"]

    EDGE -->|"Host: agy-ssh / intake / ops / mta-sts"| PRESERVED["Preserved ceh_waf_5 + intake/ops/mta-sts + ceh_cfg_2"]
```

### 2.2 Primary-Code Verification of `TitanHold/cloudflare-edge-hardening`

Direct inspection of `scripts/build_blocklist.py`, `scripts/sync_cloudflare.py`, `scripts/sync_waf_rules.py`, and `scripts/apply_hardening.py` identified **six critical behaviors** that operators must account for before touching `titanhold.ca`:

| Source File & Symbol | Verified Behavior (Line Reference) | Operational Implication for EyeEh Cutover |
| :--- | :--- | :--- |
| `build_blocklist.py` — `build_r1()` (`L480–539`, `L569`) | Defaults `allow_zaraz_post = True`, injecting `starts_with(http.request.uri.path, "/cdn-cgi/zaraz/")` (`+59` chars) | Private config **must** set `"allow_zaraz_post": false` on `titanhold.ca` to keep Zaraz `POST` blocked and save `59` chars |
| `build_blocklist.py` — Rule 3 trim loop (`L1065–1070`) & `< 4096` guard (`L712–717`) | Trim loop measures bare `r3_test = "(ip.src.asnum in {...} and not cf.client.bot)"` against `<= 3600` chars **without** `exempt_clause` or `host_guard` overhead | On `titanhold.ca` (`open_source` + `2` extra `exempt_paths` + `5` `skip_hosts`), overhead adds **`+453` chars** (`3,600 + 453 = 4,053 / 4,096` — only **`43` chars** of margin unless patched to `RULE3_MAX_CHARS = 3946` with worst-case overhead) |
| `sync_cloudflare.py` — `tag_managed_rules()` (`L335–342`) | Uses `r.setdefault("ref", f"{MANAGED_REF_PREFIX}{ref_prefix}_{idx}")` | Explicit pre-set refs (`ceh_waf_5`, `ceh_hdr_2`, `ceh_cfg_2`) survive tagging; untagged rules receive positional refs (`ceh_waf_1..4`) |
| `sync_cloudflare.py` — `find_unmanaged_rules()` (`L345–365`) & `guard_entrypoint_put()` (`L368–392`) | Line `360` skips **every** rule whose `ref` starts with `ceh_` (`if ref.startswith(MANAGED_REF_PREFIX): continue`) | **Critical safety gap:** unpatched `guard_entrypoint_put()` will **not** refuse a full-replace `PUT` that drops live `ceh_waf_5`, `ceh_hdr_2`, or `ceh_cfg_2`. Always enforce `live_ceh_refs <= desired_ceh_refs` in offline verification and preserve tail rules verbatim from `~/backups/` |
| `sync_waf_rules.py` — `sync_waf_rules()` (`L95–100`) | Hard-caps `len(rules) <= 5` and `len(r["expression"]) < 4096`; issues full-replace `PUT` on `http_request_firewall_custom` | Use offline Python rendering + native `cf 1.1.0` OAuth (`--validate-only` + `replace`) instead of running `sync_waf_rules.py` with extracted tokens |
| `apply_hardening.py` — `_apply_response_headers()` (`L122–151`), `_apply_url_rewrites()` (`L178–203`), `_apply_rum_config_rule()` (`L206–237`) | All three emit **single-shape** rulesets: `response_headers` emits `ceh_hdr_1` only (`expression: "true"`); `url_rewrites` emits `concat(prefix, path)` only (no query stripping); `rum_config_rule` emits `allow_auto_rum_hosts` only (no `ceh_cfg_1` + `ceh_cfg_2`) | Do **not** let bare `apply_hardening.py` replace these three phases on `titanhold.ca`. Render complete ordered JSON payloads preserving `ceh_hdr_1` + `ceh_hdr_2`, existing `ceh_rw_*` + query-stripper, and `ceh_cfg_1` + `ceh_cfg_2`, then apply via `cf rulesets entrypoint replace`. `_apply_pages_projects()` (`L352–377`) patches `compatibility_date` only — safe pattern to follow when patching `build_config` |

### 2.3 Preserved `titanhold.ca` Assets & Settings

| Asset / Setting | Required Preserved State |
| :--- | :--- |
| `ceh_waf_5` (`agy-ssh.titanhold.ca`) | Byte-equal `expression`, `action`, `action_parameters` (if present), `enabled`, `description`, and `ref: "ceh_waf_5"` copied as `rules[4]` after `ceh_waf_1..4` |
| `websockets: "on"` | Preserved solely for `agy-ssh.titanhold.ca` Access SSH tunnel |
| `intake.titanhold.ca` | Host-scoped `POST` (`/v1/reports`, `/mcp`), `PATCH` (`/v1/admin/reports/*`), `OPTIONS` in `ceh_waf_1`; `skip_hosts` in `ceh_waf_2..4`; `/.well-known/agent-intake.json` in `exempt_paths` |
| `ops.titanhold.ca` | Host-scoped `titanhold-intel` API exemptions in `ceh_waf_1`; `skip_hosts` in `ceh_waf_2..4`; `ceh_cfg_2` (`bic: false`, `disable_rum: true`) |
| `mta-sts.titanhold.ca` | `skip_hosts` in `ceh_waf_2..4`; `/.well-known/mta-sts.txt` in `exempt_paths` worldwide |
| `ceh_cfg_1` | `expression: "true"`, `disable_rum: true` (must precede `ceh_cfg_2`) |
| `http_ratelimit` | Single Free-plan zone rate-limit rule retained untouched |
| Zone TLS / HTTP settings | `min_tls_version: "1.3"`, `tls_1_3: "zrt"`, `http3: "on"`, `ech: "on"`, `0rtt: "on"`, `always_use_https: "on"`, HSTS preload (`allow_zaraz_post: false`) |
| R2 Custom Domain `eyeeh-data.titanhold.ca` | `r2.dev` disabled, `minTLS: "1.3"`, Smart Tiered Cache ON; **note:** R2 custom domains serve HTTP/1.1 & HTTP/2 only (`alpn="h2"`) and do **not** inherit zone `http3: "on"` |

---

## 3. Exact Wirefilter Expressions & Measured Character Budgets

All lengths below were measured directly by importing `scripts/verify_repo.py` (`build_ceh_waf_1_expression`) and `scripts/build_blocklist.py` (`build_waf_rules_bundle` with `profile: "open_source"`, `allow_zaraz_post: false`, `exempt_paths: ["/.well-known/mta-sts.txt", "/.well-known/agent-intake.json"]`, and `skip_hosts`).

### 3.1 Measured Rule-Length Budget Table (Cloudflare Limit: `< 4,096` chars)

| Rule / Component | Measured Length | Delta vs Baseline | Headroom to `4,096` | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `published_artifacts` (`6` paths) | `98` raw chars | — | — | `/v1/*.json` + `/feed.xml` |
| Badge paths (`33` `/badges/<slug>.svg`) | `658` raw chars | — | — | Derived strictly from `config/services.json` |
| Quoted 39-path Wirefilter set `{...}` | `874` chars | — | — | `6 + 33 = 39` exact paths |
| **EyeEh 39-path `ceh_waf_1` clause** | **`999` chars** | — | — | Includes host guard + `GET`/`HEAD` check |
| **EyeEh `GET`/`HEAD`-only clause (fallback)** | **`88` chars** | `-911` vs 39-path | — | Paired with Single Redirect fallback |
| **Single Redirect 39-path expr (fallback)** | **`950` chars** | — | `3,146` | Separate `http_request_dynamic_redirect` phase |
| `build_r1()` base (`allow_zaraz_post: false`) | `1,927` chars | `-59` vs `true` (`1,986`) | `2,169` | Default in `build_blocklist.py` is `true` (`1,986`) |
| `build_r1()` `or` EyeEh 39-path (`+6` wrap) | `2,932` chars | `+1,005` | `1,164` | Without `intake`/`ops` host clauses |
| `build_r1()` + est. `intake`(`268`) + `ops`(`171`) + EyeEh 39-path | **`3,369` chars** | `+1,442` | **`727`** | Primary design — fits cleanly with `727` chars spare |
| `build_r1()` + est. `intake`(`268`) + `ops`(`171`) + `GET`/`HEAD`(`88`) | **`2,458` chars** | `+531` | **`1,638`** | Fallback design if future subdomains consume `> 727` chars |
| `ceh_waf_2` (`4` -> `5` `skip_hosts`) | `537` -> `563` chars | **`+26` chars** | `3,533` | Adds `"eyeeh-data.titanhold.ca"` |
| `ceh_waf_3` overhead at bare `3,600` cap | `4,027` -> **`4,053` chars** | **`+26` chars** | **`43` chars** | `+427` (4 hosts) / `+453` (5 hosts) — apply `RULE3_MAX_CHARS = 3946` patch before adding any more `skip_hosts` or `exempt_paths`! |
| `ceh_waf_4` (`4` -> `5` `skip_hosts`) | `948` -> `974` chars | **`+26` chars** | `3,122` | Adds `"eyeeh-data.titanhold.ca"` |

> [!WARNING]
> **Check actual live `ceh_waf_1` length in Wave 4:** The `intake` (`268` chars) and `ops` (`171` chars) figures above are representative estimates modeled on `TitanHold-Intel/AGENTS.md` and `cloudflare-sites-and-edge/SKILL.md`. Always assert `len(rules[i]["expression"]) < 4096` against the **live backup** from `~/backups/titanhold-waf-backup.json` before submitting `--validate-only`.

### 3.2 `ceh_waf_1` — Primary 39-Path + `GET`/`HEAD` Lock (`999` chars)

```text
(http.host eq "eyeeh-data.titanhold.ca" and (not (http.request.method in {"GET" "HEAD"}) or not (http.request.uri.path in {"/v1/status.json" "/v1/history-24h.json" "/v1/history-90d.json" "/v1/incidents.json" "/v1/catalog.json" "/feed.xml" "/badges/microsoft-365.svg" "/badges/microsoft-azure.svg" "/badges/google-workspace.svg" "/badges/google-cloud.svg" "/badges/aws.svg" "/badges/cloudflare.svg" "/badges/github.svg" "/badges/slack.svg" "/badges/zoom.svg" "/badges/atlassian.svg" "/badges/1password.svg" "/badges/okta.svg" "/badges/cisco-duo.svg" "/badges/ubiquiti.svg" "/badges/synology.svg" "/badges/ring.svg" "/badges/cisco-meraki.svg" "/badges/clover.svg" "/badges/shopify.svg" "/badges/square.svg" "/badges/stripe.svg" "/badges/moneris.svg" "/badges/interac.svg" "/badges/intuit-quickbooks.svg" "/badges/xero.svg" "/badges/wagepoint.svg" "/badges/dayforce.svg" "/badges/rogers.svg" "/badges/bell.svg" "/badges/telus.svg" "/badges/canada-post.svg" "/badges/purolator.svg" "/badges/cra.svg"})))
```

Action: `block` (`403 Forbidden`, `0` R2 Class B reads). Combine with the base `build_r1()` expression via `or` (`(base_r1 or eyeeh_clause)`).

### 3.3 Overflow Fallback — Zone Single Redirect + `88`-Char `GET`/`HEAD` Lock

If future `titanhold.ca` host-scoped clauses push the combined `ceh_waf_1` expression near or above `4,096` chars:

1. **In `ceh_waf_1` (`88` chars only):**
   ```text
   (http.host eq "eyeeh-data.titanhold.ca" and not (http.request.method in {"GET" "HEAD"}))
   ```
2. **In Zone Single Redirects (`http_request_dynamic_redirect`, Free-plan `10`-rule budget; `950` chars):**
   ```text
   (http.host eq "eyeeh-data.titanhold.ca" and not (http.request.uri.path in {"/v1/status.json" "/v1/history-24h.json" "/v1/history-90d.json" "/v1/incidents.json" "/v1/catalog.json" "/feed.xml" "/badges/microsoft-365.svg" "/badges/microsoft-azure.svg" "/badges/google-workspace.svg" "/badges/google-cloud.svg" "/badges/aws.svg" "/badges/cloudflare.svg" "/badges/github.svg" "/badges/slack.svg" "/badges/zoom.svg" "/badges/atlassian.svg" "/badges/1password.svg" "/badges/okta.svg" "/badges/cisco-duo.svg" "/badges/ubiquiti.svg" "/badges/synology.svg" "/badges/ring.svg" "/badges/cisco-meraki.svg" "/badges/clover.svg" "/badges/shopify.svg" "/badges/square.svg" "/badges/stripe.svg" "/badges/moneris.svg" "/badges/interac.svg" "/badges/intuit-quickbooks.svg" "/badges/xero.svg" "/badges/wagepoint.svg" "/badges/dayforce.svg" "/badges/rogers.svg" "/badges/bell.svg" "/badges/telus.svg" "/badges/canada-post.svg" "/badges/purolator.svg" "/badges/cra.svg"}))
   ```
   - Action: `redirect` -> static `target_url: "https://eyeeh.titanhold.ca/404"`, `status_code: 302`, `preserve_query_string: false`.
   - **Why primary `ceh_waf_1` `403` is preferred over fallback `302`:** `403` terminates random-path floods immediately without encouraging redirect-following scanners to hit `eyeeh.titanhold.ca`. Never use `301` on unknown paths — clients and proxies could permanently cache a future badge slug.

### 3.4 `ceh_waf_2..4` — `skip_hosts` Extension

Add `"eyeeh-data.titanhold.ca"` to `waf.skip_hosts` on `titanhold.ca` (producing `+26` chars on each rule):

```json
"skip_hosts": [
  "agy-ssh.titanhold.ca",
  "intake.titanhold.ca",
  "ops.titanhold.ca",
  "mta-sts.titanhold.ca",
  "eyeeh-data.titanhold.ca"
]
```

This prevents `ceh_waf_2` (Tor/IP threat list), `ceh_waf_3` (hosting/cloud/VPN ASNs), and `ceh_waf_4` (empty UA, `python-requests`, `go-http-client`, `httpx`, `libwww-perl`) from issuing JS challenges to headless RSS aggregators, uptime tools, and GitHub Camo (`camo.githubusercontent.com`) fetching `/feed.xml` and `/badges/*.svg`.

### 3.5 `http_request_transform` — Query-String Stripper (`E4`)

Append (preserving any existing `ceh_rw_*` rules) into phase `http_request_transform`:

```json
{
  "ref": "ceh_rw_eyeeh_strip_qs",
  "description": "Strip query strings on eyeeh-data.titanhold.ca to prevent cache busting",
  "enabled": true,
  "expression": "(http.host eq \"eyeeh-data.titanhold.ca\")",
  "action": "rewrite",
  "action_parameters": {
    "uri": {
      "query": {
        "value": ""
      }
    }
  }
}
```

### 3.6 `http_request_cache_settings` — Cache Rule (`E4`, RFC 9111)

```json
{
  "ref": "ceh_cache_eyeeh_data",
  "description": "Cache eyeeh-data.titanhold.ca ignoring query strings and respecting origin RFC 9111 headers",
  "enabled": true,
  "expression": "(http.host eq \"eyeeh-data.titanhold.ca\")",
  "action": "set_cache_settings",
  "action_parameters": {
    "cache": true,
    "cache_key": {
      "ignore_query_strings_order": true,
      "custom_key": {
        "query_string": {
          "exclude": {
            "all": true
          }
        }
      }
    },
    "edge_ttl": {
      "mode": "respect_origin"
    },
    "browser_ttl": {
      "mode": "respect_origin"
    }
  }
}
```

- **Why `edge_ttl.mode: "respect_origin"` and `browser_ttl.mode: "respect_origin"`:** On Cloudflare Free plans, `override_origin` enforces a **2-hour minimum edge TTL floor**, which breaks 60-second status freshness. Setting `browser_ttl.mode: "respect_origin"` alongside `edge_ttl.mode: "respect_origin"` prevents the zone-level `browser_cache_ttl=14400` (4h) setting on `titanhold.ca` from rewriting `GET` `max-age=60`/`300` headers on `eyeeh-data.titanhold.ca` (verified live on `http_request_cache_settings` `v2`).
- **Why NO `s-maxage`:** Per **RFC 9111 §4.2.4**, including `s-maxage` disables `stale-while-revalidate`. EyeEh publishes:
  - `/v1/status.json` & `/feed.xml`: `"public, max-age=60, stale-while-revalidate=300, stale-if-error=86400"`
  - `/v1/history-24h.json`, `/v1/history-90d.json`, `/v1/incidents.json`, `/v1/catalog.json`, & `/badges/*.svg`: `"public, max-age=300, stale-while-revalidate=900, stale-if-error=86400"`

### 3.7 `http_response_headers_transform` — `ceh_hdr_2` (Ordered After `ceh_hdr_1`)

Because Cloudflare executes `http_response_headers_transform` rules sequentially, `ceh_hdr_2` **must** appear **after** `ceh_hdr_1` so it overrides `Cross-Origin-Resource-Policy: same-site` on `eyeeh-data.titanhold.ca` without relaxing `titanhold.ca` or `eyeeh.titanhold.ca`.

```json
{
  "ref": "ceh_hdr_2",
  "description": "Allow cross-origin read and sandbox artifacts on eyeeh-data.titanhold.ca",
  "enabled": true,
  "expression": "(http.host eq \"eyeeh-data.titanhold.ca\")",
  "action": "rewrite",
  "action_parameters": {
    "headers": {
      "Cross-Origin-Resource-Policy": { "operation": "set", "value": "cross-origin" },
      "Access-Control-Allow-Origin": { "operation": "set", "value": "*" },
      "X-Content-Type-Options": { "operation": "set", "value": "nosniff" },
      "Content-Security-Policy": { "operation": "set", "value": "default-src 'none'; sandbox" },
      "Referrer-Policy": { "operation": "set", "value": "no-referrer" }
    }
  }
}
```

### 3.8 `pages_dev_redirects` Bulk Redirect Entry #10

Append to the account-level `pages_dev_redirects` list (`http_request_redirect`, managed via `apply_hardening.py` `_apply_bulk_redirects` pattern):

```json
{
  "source_url": "eyeeh.pages.dev/",
  "target_url": "https://eyeeh.titanhold.ca/",
  "status_code": 301,
  "include_subdomains": true,
  "subpath_matching": true,
  "preserve_query_string": true,
  "preserve_path_suffix": true
}
```

---

## 4. `site/_headers` CSP, Bot Fight Mode & Pages Analytics (`E1`, `E9`)

`eyeeh.titanhold.ca` is deployed as a pure-static Cloudflare Pages project (`site/`), with zero `_worker.js` and zero `functions/` directories. Current `site/_headers` policy:

```text
/*
  Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline' https://static.cloudflareinsights.com; style-src 'self'; img-src 'self' https://eyeeh-data.titanhold.ca; connect-src 'self' https://eyeeh-data.titanhold.ca https://cloudflareinsights.com; object-src 'none'; frame-ancestors 'none'; base-uri 'none'; form-action 'none'
  X-Content-Type-Options: nosniff
  Referrer-Policy: no-referrer
  Permissions-Policy: camera=(), microphone=(), geolocation=()
  X-Frame-Options: DENY
  Cross-Origin-Opener-Policy: same-origin
  Cross-Origin-Resource-Policy: same-site
```

- **Why `'unsafe-inline'` appears in `script-src`:** `titanhold.ca` has Free-plan Bot Fight Mode enabled (`enable_js: true`, `fight_mode: true`). Cloudflare's API rejects `fight_mode: true` when `enable_js: false` (`[10400] cannot enable Fight_Mode while EnableJS is disabled`), and edge JS detections inject an inline `<script>` into HTML responses even when source HTML contains zero inline scripts.
- **Zero `'unsafe-inline'` in `style-src`:** Keep Cloudflare Fonts disabled on `titanhold.ca` so HTML is not rewritten with inline `@font-face` blocks; `assets/js/eyeeh.js` uses CSS classes only (zero `style="..."` mutations).
- **Free-Plan Bot Fight Mode Residual Trade-Off:** Unlike Super Bot Fight Mode (Pro+), Free Bot Fight Mode **cannot** be bypassed using a Custom WAF `skip` rule. `ceh_waf_2..4` `skip_hosts` prevents *custom-rule* challenges on `eyeeh-data.titanhold.ca`, but Wave 4 must empirically probe `/feed.xml` and `/badges/*.svg` with `curl`, `python-requests`, and GitHub Camo User-Agents to confirm Bot Fight Mode does not JS-challenge static R2 artifacts.
- **Dedicated Pages Web Analytics (`E9`):** Keep `ceh_cfg_1` `disable_rum: true` active zone-wide. Attach a dedicated `auto_install: false` RUM site to project `eyeeh` via a **`build_config`-only `PATCH`** (`web_analytics_tag` + `web_analytics_token` — never echo back `deployment_configs`, which blanks masked `secret_text` values), trigger a **fresh Pages deploy**, and publish a cookieless analytics disclosure.

---

## 5. Upstream Fetch & Parser Quarantine (`E6`)

Every outbound request from `eyeeh-poller` routes through a single quarantine layer (`src/quarantine-fetch.ts`):

1. **Static Allowlist:** Only `https:` URLs on port `443` matching the service's `allowed_hosts` array in `config/services.json`. Reject IPv4/IPv6 literals, RFC 1918 (`10/8`, `172.16/12`, `192.168/16`), loopback, link-local (`169.254/16`, `fe80::/10`), ULA (`fc00::/7`), and IPv4-mapped IPv6 addresses.
2. **Redirect Control:** `redirect: "manual"`. Follow at most **1** redirect hop (`301`/`302`/`303`/`307`/`308`), re-validating `Location` against the exact same `https://` port-443 `allowed_hosts` check; cancel the redirect body before following.
3. **Byte & Time Bounds:** `AbortSignal.timeout(4000)`; streaming `ReadableStream` byte reader hard-aborts at **`512 KB`** (`524,288` bytes); mandatory `await res.body?.cancel()` on `304`, non-`200`, redirect, oversized, or discarded responses (`E3`, `E6`).
4. **Header Hygiene:** Zero cookies, zero `Authorization` headers, conditional `If-None-Match` / `If-Modified-Since` only, and explicit `User-Agent: EyeEh-StatusMonitor/1.0 (+https://eyeeh.titanhold.ca)`.
5. **Backoff Discipline:** On HTTP `429` or `Retry-After` (supporting numeric seconds and HTTP-date, clamped), escalate per-service `backoff_until_ms` across `6m -> 18m -> 60m`.
6. **Non-DTD Linear XML Parser (`src/xml-tokens.ts`):** Reject `<!DOCTYPE` / `<!ENTITY` declarations outright, tokenize linearly in `O(n)` with zero nested backtracking regexes, decode only the 5 standard XML entities + valid numeric char refs, and stop after **`20` entries** per feed.

---

## 6. Zero-XSS Output Pipeline (`E7`)

- **Ingestion Plain-Text Normalization (`src/sanitize.ts`):** Strip all HTML tags and control characters at ingestion, capping `title <= 160` chars and `summary <= 400` chars.
- **Link Allowlisting:** Store `vendor_url` only if parsed `scheme === "https:"`, default/empty port, and `hostname` matches the service's `allowed_hosts`; otherwise fall back to `official_status_url`.
- **SVG Badges (`/badges/<slug>.svg`):** Rendered exclusively from hardcoded vendor display names in `config/services.json` + fixed status enum labels, XML-escaped, served with `Content-Type: image/svg+xml; charset=utf-8`, `Content-Security-Policy: default-src 'none'; sandbox`, and `X-Content-Type-Options: nosniff`.
- **Atom 1.0 (`/feed.xml`):** Emits `<summary type="text">` with XML-escaped plain text only — zero `CDATA` blocks and zero `<content type="html">`.
- **Dashboard UI (`site/assets/js/eyeeh.js`):** Strictly `document.createElement` + `textContent` / `setAttribute` (never `href` from unvalidated URLs). Zero `innerHTML`, `outerHTML`, `insertAdjacentHTML`, or inline `<script>` tags (enforced by `scripts/verify_repo.py`).

---

## 7. Attribution, Contact & Supply-Chain Hygiene (`E10`–`E12`)

- **Official-Source & Non-Affiliation Policy (`E10`):** Only official vendor feeds or honest `official_link_only` links (never probed, never shown as an outage; WAF `401`/`403`/`404` blocks are never outages). Zero Downdetector scraping and zero redistributed vendor logos.
- **Public Contact Separation (`E10`):** Publish only `+1 (437) 332-1211` (Telegram `TitanHoldCA` / Signal) and `security@titanhold.ca` (GitHub Private Vulnerability Reporting in `SECURITY.md`).
- **SHA-256 Git & Dependency Hygiene (`E11`):** `64`-character SHA-256 Git object format; `actions/checkout@v7` pinned by full SHA; BOM-free UTF-8 + LF (`\n`); `"dependencies": {}` runtime dependency budget; `"allowScripts": ["workerd", "esbuild"]`; pre-check `devDependencies` (`cf`, `wrangler`) via `gh api advisories` before updating pins; zero raw Cloudflare account IDs, zone IDs, or D1 UUIDs in tracked files.
- **Protected Title Restriction (`E12`):** Never use the legally protected Canadian professional title (or any compound variant) for Andrew Paolucci anywhere in code, docs, comments, or metadata.
