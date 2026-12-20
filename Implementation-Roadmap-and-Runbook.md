# Implementation Roadmap and Runbook

This self-contained Wave 1–4 execution runbook governs **EyeEh** deployment on `TitanHold-Cloudflare-agy` (`3.8 GiB` RAM, zero swap, `antigravity-cloudflare`), modeled on `TitanHold-Intel/docs/NEON_EXECUTION_HANDOFF.md`. Every step preserves existing `titanhold.ca` services (`E8`) and shared Cloudflare Free-tier quotas (`E1`–`E5`).

> [!IMPORTANT]
> **Related Docs:** [Home](Home) · [Architecture & Quota Design](Architecture-and-Quota-Design) · [UI & Data Contracts](UI-and-Data-Contracts) · [Security & Edge Hardening](Security-and-Edge-Hardening) · [Canadian Service Catalog](Canadian-Service-Catalog) · [ADRs & Audits](Architecture-Decision-Records-and-Audits)
>
> **Golden Rule:** Never read, print, or commit `wrangler.deploy.jsonc` or raw Cloudflare UUIDs/32-hex IDs. Never run bare `build_blocklist.py` or `apply_hardening.py` without a single-zone config. Never extract OAuth tokens or export `CLOUDFLARE_API_TOKEN` when running `cf 1.1.0`.

---

## 0. Execution Overview & Pre-Flight Environment

```mermaid
flowchart LR
    W1["Wave 1: Probes, Private D1 & R2 (Done)"] --> W2["Wave 2: Route-less Poller Live (Done)"]
    W2 --> W3["Wave 3: Pure-Static Pages Live (Done)"]
    W3 --> W4["Wave 4: titanhold.ca Edge Cutover (Done)"]
    W4 --> RB["2-Min Rollback Ready (~/backups/)"]
```

Run on `TitanHold-Cloudflare-agy` (`bash`, repos rooted at `/home/ubuntu/repos/TitanHold/`):

```bash
export NODE_OPTIONS="--max-old-space-size=1536"
export NODE_EXTRA_CA_CERTS=/etc/ssl/certs/ca-certificates.crt
export NODE_USE_SYSTEM_CA=1

cd /home/ubuntu/repos/TitanHold/EyeEh
git rev-parse --show-object-format   # expect: sha256
cf -q whoami                         # expect: native OAuth session
wrangler --version                   # expect: >= 4.173.1
gh auth status                       # expect: repo, read:org, workflow, gist (no admin:org)
```

---

## 1. Wave 1 Status — Completed vs Intentionally Gated

| Workstream | Status | Evidence & Notes |
| :--- | :--- | :--- |
| Live vendor feed probing & `schema_version: 2` catalog | **Completed** | All machine-readable feeds verified HTTP `200` on smallest official endpoints (`status.json` + `incidents/unresolved.json`, Google Atom, AWS RSS, Azure `rssfeed.azure.status.microsoft`, Slack v2.0.0, Stripe `/current`); `11/11/11` shards; `<= 24` worst-case subrequests/shard |
| Private D1 database `eyeeh-db` (`ENAM`) | **Completed** | Created in `ENAM`; `migrations/d1/0001_init.sql` applied remotely (**7 tables**: `service_state`, `incidents`, `state_transitions`, `hourly_rollups`, `daily_rollups`, `artifact_digests`, `quota_ledger`; **5 indexes**) |
| Private R2 bucket `eyeeh-snapshots` (`ENAM`) | **Completed** | Created in `ENAM`; **`r2.dev` disabled**, **zero** custom domains attached, zero public read exposure |
| Local gitignored `wrangler.deploy.jsonc` | **Completed** | Generated locally from `<D1_DATABASE_ID>` placeholder in `wrangler.jsonc` (never committed, never printed) |
| \$1 Cloudflare account billing alert | **Completed (Wave 4)** | Dedicated `billing_budget_alert` (`\$1` threshold) configured for R2 overage protection |
| Pure-static Pages project `eyeeh` (`eyeeh.pages.dev`) | **Completed (Wave 3–4)** | Live at `https://eyeeh.titanhold.ca/` (HTTP `200`, `active`, zero `_worker.js`/`functions/`, exact CSP incl. `object-src 'none'`, dedicated `auto_install: false` RUM beacon active, `eyeeh.pages.dev/` → `301` redirect) |
| R2 Custom Domain `eyeeh-data.titanhold.ca` | **Completed (Wave 4)** | Attached to `eyeeh-snapshots` with `r2.dev` disabled, `minTLS: "1.3"`, Smart Tiered Cache ON, `ownership: active`, serving HTTP/2 behind `ceh_waf_1` + `ceh_redir_eyeeh_allowlist` + `ceh_rw_eyeeh_strip_qs` + `ceh_cache_eyeeh_data` + `ceh_hdr_2` |
| Rogers & Bell official outage URL probe | **Completed** | Verified HTTP `200` in Wave 1 (`https://www.rogers.com/support/outage`, `https://support.bell.ca/outage-check`; `wave1_probe_required: false` in `config/services.json`); both stay `official_link_only` (HTML/JS only, zero probing, zero false outages) |

To recreate gitignored `wrangler.deploy.jsonc` on a fresh host (using `<D1_DATABASE_ID>` from your private vault/env):

```bash
cd /home/ubuntu/repos/TitanHold/EyeEh
read -rsp "D1_DATABASE_ID: " D1_DATABASE_ID; echo
export D1_DATABASE_ID
python3 -c '
import os, pathlib
tpl = pathlib.Path("wrangler.jsonc").read_text(encoding="utf-8")
assert "<D1_DATABASE_ID>" in tpl
out = pathlib.Path("wrangler.deploy.jsonc")
out.write_text(tpl.replace("<D1_DATABASE_ID>", os.environ["D1_DATABASE_ID"]), encoding="utf-8")
out.chmod(0o600)
'
unset D1_DATABASE_ID
wrangler d1 migrations list eyeeh-db --remote --config wrangler.deploy.jsonc
```

---

## 2. Wave 2 — Route-less Sharded Poller & Test Suite (**Completed**)

> [!TIP]
> **Wave 2 Live Deployment Verified (`2026-12-20T01:05:16Z`):** Route-less `eyeeh-poller` (`132.22 KiB` / gzip `27.30 KiB`, startup `2 ms`, `workers_dev: false`, `preview_urls: false`, `1` Cron Trigger `*/2 * * * *`) completed all 3 shards at `01:00Z`, `01:02Z`, and `01:04Z` (~7m initial Cloudflare Cron propagation).
> - **`service_state` (`33/33`, `0` `unknown`, `0` errors):** `17` `operational`, `13` `link_only`, `2` `degraded` (`cloudflare`, `square`), `1` `partial_outage` (`moneris`), `4` active incidents (`1` CA-impacted), `20` `hourly_rollups`.
> - **`artifact_digests` (`39/39`, private R2, `r2.dev` OFF, zero domains):** 6 static artifacts + 33 `/badges/<slug>.svg`, zero `s-maxage` headers.
> - **`quota_ledger` (`2026-12-20`, `cron_runs: 3`):** `258` / `500,000` `d1_reads` (0.05%), `265` / `25,000` `d1_writes` (1.06%, incl. seeding + 39 digests), `59` / `5,000` `r2_class_a` (1.18%).
> - **Offline tests:** `bun test` (`37/37` pass; CI runs Node 24 `node --test tests/ts/*.test.ts`), `python -m unittest discover -s tests` (`27/27` OK under normal and `-O`).

### 2.1 TypeScript Module Layout (`"dependencies": {}`)

| File | Responsibility & Invariant |
| :--- | :--- |
| `src/index.ts` | `scheduled()` entrypoint only (`workersDev: false`, `previewUrls: false`, zero `fetch()` routes); computes `shard = Math.floor(controller.scheduledTime / 120_000) % shardCount` (`*/2 * * * *`), checks `quota_ledger`, runs shard, publishes dirty artifacts (`E2`, `E3`) |
| `src/catalog.ts` | Static typed loader for `config/services.json` (`schema_version: 2`, `33` services, `11/11/11` shards, hardcoded display names & `allowed_hosts`) |
| `src/quarantine-fetch.ts` | HTTPS port-443 + `allowed_hosts` guard, IP/RFC 1918/link-local/ULA block, `redirect: "manual"` max `1` hop, `<= 512 KB` stream cap, `AbortSignal.timeout(4000)`, mandatory `await res.body?.cancel()`, `User-Agent`, `429`/`Retry-After` `6m -> 18m -> 60m` backoff (`E6`) |
| `src/xml-tokens.ts` | Linear non-DTD XML token parser rejecting `<!DOCTYPE`/`<!ENTITY`, capped at `20` entries per feed, 5 standard XML entities + valid numeric refs (`E6`) |
| `src/sanitize.ts` | Strips HTML & control chars (`title <= 160`, `summary <= 400`); validates `vendor_url` against `https://` + `allowed_hosts`; XML-escape helper (`E7`) |
| `src/adapters/statuspage.ts` | `status.json` + optional `incidents/unresolved.json` (Square `status.json`-only); never `summary.json` (`E3`) |
| `src/adapters/rss-atom.ts` | Parses Azure/AWS/GCP/GWS RSS & Atom feeds via `xml-tokens.ts`, applying Canadian `region_filters` |
| `src/adapters/custom-json.ts` | Parses Slack `api/v2.0.0/current` and Stripe `/current` JSON |
| `src/d1-ledger.ts` | Coalesced `db.batch()` (`<= 50` statements) across `service_state`, `incidents`, `state_transitions`, `hourly_rollups`, `daily_rollups`; authoritative `quota_ledger` accounting actual `meta.rows_read` / `meta.rows_written` (`CHECK <= 25,000` writes, `<= 500,000` reads, `<= 5,000` R2 Class A; checks `meta.rows_written > 0`!) (`E5`) |
| `src/artifacts/json.ts` | Renders `/v1/status.json`, `/v1/history-24h.json`, `/v1/history-90d.json`, `/v1/incidents.json`, `/v1/catalog.json` |
| `src/artifacts/atom.ts` | Renders RFC 4287 Atom 1.0 `/feed.xml` with `<summary type="text">` only (zero `CDATA`) (`E7`) |
| `src/artifacts/svg.ts` | Renders `/badges/<slug>.svg` from hardcoded display name + fixed status enum + `role="img"` + `<title>` (`E7`) |
| `src/r2-publisher.ts` | Computes SHA-256 digest, compares against `artifact_digests`, calls `R2.put()` **only on delta** with exact RFC 9111 `Cache-Control` (zero `s-maxage`, zero `R2.list()`) (`E4`, `E5`) |

### 2.2 Supply-Chain Pre-Check, Install & Memory Guards (`3.8 GiB` VM)

```bash
cd /home/ubuntu/repos/TitanHold/EyeEh
gh api advisories --method GET -f ecosystem=npm -f package=cf
gh api advisories --method GET -f ecosystem=npm -f package=wrangler
npm install --allow-scripts=workerd,esbuild
```

- Keep `"dependencies": {}` (zero runtime npm packages) and `"allowScripts": ["workerd", "esbuild"]`.
- Configure Vitest (`@cloudflare/vitest-pool-workers`) with `singleWorker: true` (fall back to `maxWorkers: 1` if removed in installed version) and concurrency `1`, always exporting `NODE_OPTIONS="--max-old-space-size=1536"`.

### 2.3 Deterministic Unit & Fixture Test Checklist

- **Redirect & SSRF quarantine:** Reject `http://`, non-443 ports, IPv4/IPv6 literals, RFC 1918, `169.254.169.254`, `fc00::/7`, cross-host redirects outside `allowed_hosts`, and `> 1` redirect hop.
- **Stream cap & body hygiene:** Stream `> 512 KB` aborts cleanly and invokes `body.cancel()`; `304`, `404`, `500`, and redirects all call `body.cancel()`.
- **Backoff (`429` / `Retry-After`):** Verify `6m -> 18m -> 60m` escalation for repeated `429`s, numeric `Retry-After`, HTTP-date `Retry-After`, and clamp bounds.
- **XML parser bombs:** Reject `<!DOCTYPE` / `<!ENTITY` billion-laughs fixtures immediately; truncate `> 20` entries cleanly without excessive CPU.
- **Zero-XSS pipeline:** Test `<script>`, `<img onerror=...>`, `javascript:` URLs, `http://` links, and `]]>` `CDATA` breakouts across JSON, Atom `<summary type="text">`, and SVG badges.
- **`quota_ledger` circuit breaker:** Trip at `25,001` D1 writes, `500,001` D1 reads, and `5,001` R2 Class A ops; assert `meta.rows_written > 0` check detects silent `ON CONFLICT ... WHERE` 0-row rejections without throwing.
- **SHA-256 R2 delta gate:** Re-publishing byte-identical JSON/Atom/SVG performs **0** `R2.put()` calls and increments `r2_class_a` by `0`.
- **`official_link_only` guarantee:** Assert `0` outbound `fetch()` calls for all link-only services (e.g., `microsoft-365`, `synology`, `interac`, `rogers`, `bell`, `purolator`, `cra`).

### 2.4 Wave 2 Verification & Private Deployment Gate

```bash
cd /home/ubuntu/repos/TitanHold/EyeEh
NODE_OPTIONS="--max-old-space-size=1536" npx vitest run
python3 scripts/verify_repo.py
python3 -m unittest discover -s tests -v
NODE_OPTIONS="--max-old-space-size=1536" cf deploy --dry-run
wrangler deploy --config wrangler.deploy.jsonc
```

Verify the first 3 ticks (`6` minutes, covering shards `0`, `1`, `2`): confirm `eyeeh-poller` triggers `0` HTTP routes (`workers_dev: false`, `preview_urls: false`), `d1_writes` stays well under `25,000/day`, and `eyeeh-snapshots` (still private!) receives all `6` artifacts + `33` `/badges/<slug>.svg` objects.

---

## 3. Wave 3 — Pure-Static Pages Dashboard & Seed Artifacts (**Completed**)

> [!NOTE]
> **Wave 3 Live Status (`2026-12-20`):**
> - Pure-static Pages project `eyeeh` is live at `https://eyeeh.pages.dev/` (**HTTP `200`**, zero `_worker.js`/`functions/`, exact CSP incl. `object-src 'none'`, `style-src 'self'`, `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`).
> - **Wrangler 4.173+ quirk:** Run `wrangler pages project create eyeeh --production-branch main --force` from a neutral CWD on initial creation only; without `--force`, Wrangler 4.173.1 delegates creation to Workers and attempts to load `wrangler.jsonc`. Do **not** pass `--force` on subsequent deploys.
> - **Live-data helper smoke test:** Executed `site/assets/js/eyeeh.js` (`globalThis.__EYEEH_PURE__`) against the real downloaded `v1/status.json` (`33` services: `17 operational`, `2 degraded`, `1 partial_outage`, `13 link_only`, `4` active incidents, `1` CA-impacted incident, `0` invalid URLs, `stale: false`).
> - **Pending user/Wave 4 items:** Visual Chrome inspection awaits user enabling `chrome://inspect/#remote-debugging` (`DevToolsActivePort` unavailable headless); dedicated `auto_install: false` Web Analytics RUM binding (`build_config`-only PATCH + fresh deploy), custom domains (`eyeeh.titanhold.ca` & `eyeeh-data.titanhold.ca`), and `\$1` account budget alert are gated to Wave 4 cutover.

1. **Build `site/` Static Assets (Zero Workers, Zero Inline `<script>`):**
   - Required files: `index.html`, `404.html`, `assets/css/eyeeh.css`, `assets/js/eyeeh.js`, `_headers`, `robots.txt`, `llms.txt`, `.well-known/security.txt`, and `<indexnow-key>.txt` (if IndexNow is enabled).
   - Confirm **zero** `_worker.js`, **zero** `functions/`, **zero** inline `<script>` or `style="..."` attributes, and **zero** `innerHTML` / `outerHTML` / `insertAdjacentHTML`.
2. **UX, Zero-XSS & WCAG 2.2 AA Verification Checklist:**
   - Semantic landmarks (`<header>`, `<main>`, `<nav>`, `<footer>`), keyboard-accessible incident detail drawer and copy-badge/RSS dialog (focus trap + `Escape` return).
   - Light/dark `prefers-color-scheme` CSS tokens with `>= 4.5:1` text contrast and non-color status text/icons.
   - `>= 60s` + `[0..15s]` jittered auto-refresh, `document.hidden` pause, exponential error backoff, `> 15m` stale-data banner, simple `GET` only (zero CORS preflights).
   - Confirm the Wave 1-verified Rogers (`https://www.rogers.com/support/outage`) and Bell (`https://support.bell.ca/outage-check`) links open cleanly with no broken UI affordances; both remain `official_link_only`.
3. **Create Pages Project `eyeeh` & Link Dedicated `auto_install: false` Web Analytics (`E9`):**
   - Create Pages project `eyeeh` (production branch `main`, static output dir `site/`).
   - Create a dedicated `auto_install: false` Web Analytics site in Cloudflare (`cf rum site-info ...`).
   - Apply a **`build_config`-only `PATCH`** to `/accounts/<ACCOUNT_ID>/pages/projects/eyeeh` setting `web_analytics_tag` and `web_analytics_token` (**never** echo back `deployment_configs`, which blanks masked `secret_text`).
   - Trigger a **fresh Pages deploy** so Cloudflare activates the beacon, and publish a cookieless analytics disclosure in `site/index.html`.
4. **Configure \$1 Billing Alert & Verify Pre-Cutover R2 Seed:**
   - In Cloudflare Dashboard (**Billing -> Notifications**), configure a **\$1 account budget alert** as the R2 Class B overage backstop (`E4`).
   - Confirm all `39` objects exist in private `eyeeh-snapshots` (6 `/v1/*.json` + `/feed.xml` + 33 `/badges/<slug>.svg`) with expected RFC 9111 `Cache-Control` (zero `s-maxage`) and `Content-Type` headers before proceeding to Wave 4.

---

## 4. Wave 4 — `titanhold.ca` Edge Cutover, Live Verification & Rollback (**Completed**)

> [!TIP]
> **Wave 4 Live Cutover Verified (`2026-12-20T04:10Z` UTC, `EyeEh` commit `e8f95bdd729ffa473dc478c81c48465c1afc1f8fed5a1e6b0b29c6c04643d59c`):**
> - **Mode:** `redirect_fallback` (live `titanhold.ca` WAF `v15` Rule 1 was `3,730` chars, so inline 39-path candidate would be `4,735 >= 4,096`).
> - **Live `titanhold.ca` ruleset versions (all `ceh_*` rules, `mcp-gemini`, `mcp-eng`, `intake`, `ops`, `/oauth/authorize`, `mta-sts.`, `/.env.`, `wlwmanifest.xml`, and `ceh_waf_5` preserved verbatim):**
>   - `http_request_transform` **`v1`**: `ceh_rw_eyeeh_strip_qs` (`40` chars)
>   - `http_request_cache_settings` **`v2`**: `ceh_cache_eyeeh_data` (`40` chars; `edge_ttl.mode: "respect_origin"`, **`browser_ttl.mode: "respect_origin"`**, `cache_key.custom_key.query_string.exclude.all: true` — prevents zone `browser_cache_ttl=14400` from rewriting `GET` `max-age=60`/`300` to `14400`)
>   - `http_response_headers_transform` **`v2`**: `ceh_hdr_1` (unchanged) followed by `ceh_hdr_2` (`40` chars)
>   - `http_config_settings` **`v6`**: `ceh_cfg_1` (`disable_rum: true`) + `ceh_cfg_2` (unchanged)
>   - `http_request_dynamic_redirect` **`v1`**: `ceh_redir_eyeeh_allowlist` (`950` chars, `39` exact paths → `302 https://eyeeh.titanhold.ca/404`, `preserve_query_string: false`)
>   - `http_request_firewall_custom` **`v16`**: `ceh_waf_1=3,824`, `ceh_waf_2=925`, `ceh_waf_3=4,019`, `ceh_waf_4=1,336`, `ceh_waf_5=290`
> - **Account & zone prerequisites:** Smart Tiered Cache `on`, `pages_dev_redirects` entry `#10` (`eyeeh.pages.dev/` → `https://eyeeh.titanhold.ca/` `301`), dedicated `\$1` `billing_budget_alert`, `eyeeh` added to Pages Production Deployment Failures alert (`9` → `10` projects), `auto_install: false` RUM beacon active and unique on `https://eyeeh.titanhold.ca/`, clean `c51120e1...` Pages deploy active, and `TitanHold/EyeEh` registered in `TitanHold-Intel` (`27/27` allowlisted repos).
> - **Live verification (`scripts/verify_live.py`):** **`15/15 PASS`** (`site_home` `200`, `pages_dev_redirect` `301`, `status_json_get_1` `200` `max-age=60`, `status_json_get_2_hit` `HIT`, `status_json_bust_collapse` `HIT`, `unknown_path_shield` `302`, `method_lock_post` `403`, `badge_security_and_camo_ua` `200` `max-age=300`, `feed_xml_python_requests_ua` `200` `max-age=60`, `feed_xml_rss_reader_ua` `200 HIT`, plus all `5` coexistence checks and `mcp-gemini` `403` / `mcp-eng` `401`). `eyeeh.titanhold.ca` is `active`; `eyeeh-data.titanhold.ca` serves HTTPS `200` (`ownership: active`, `minTLS: "1.3"`, `r2.dev` off, `ssl: pending` completing edge sync).
> - **Hardening commits:** `73efced8f50f41f19879a5317a262c4b0ee51b834c5e868f4b18c492e8290376` (`PRESERVED_WAF1_HOSTS` + `PRESERVED_WAF1_PATTERNS`, CI & CodeQL `success`) and `e8f95bdd729ffa473dc478c81c48465c1afc1f8fed5a1e6b0b29c6c04643d59c` (`browser_ttl: respect_origin`).
> - **Operational note:** Run `scripts/wave4_cutover.sh` from a neutral working directory outside the repo so `cf 1.1.0` does not attempt to load `cloudflare.config.ts`. No headless browser binary is installed on `TitanHold-Cloudflare-agy`, so visual desktop/mobile screenshot inspection remains optional.

### 4.1 Backup ALL Live `titanhold.ca` Phases (`chmod 600`) & Validate Rollbacks FIRST

```bash
mkdir -p ~/backups && chmod 700 ~/backups
cd /home/ubuntu/repos/TitanHold/cloudflare-edge-hardening

for phase in \
  http_request_firewall_custom \
  http_request_transform \
  http_request_cache_settings \
  http_response_headers_transform \
  http_config_settings; do
  cf -q rulesets entrypoint get --zone-name titanhold.ca --phase "$phase" \
    > ~/backups/titanhold-"${phase}"-backup.json || echo "INFO: $phase absent (404)"
  [ -f ~/backups/titanhold-"${phase}"-backup.json ] && chmod 600 ~/backups/titanhold-"${phase}"-backup.json
done

# Confirm exact account-scope flag via `cf cli search "rulesets entrypoint"` if needed:
cf -q rulesets entrypoint get --phase http_request_redirect > ~/backups/account-bulkredir-backup.json
chmod 600 ~/backups/account-bulkredir-backup.json

# Strip read-only fields (id, version, last_updated) into rollback payloads and validate IMMEDIATELY:
python3 -c '
import json, pathlib
for src in sorted(pathlib.Path("~/backups").expanduser().glob("titanhold-*-backup.json")):
    if src.stat().st_size == 0:
        continue
    data = json.loads(src.read_text(encoding="utf-8"))
    rs = data.get("result", data)
    rules = [{k: v for k, v in r.items() if k not in ("id", "version", "last_updated")} for r in rs.get("rules", [])]
    dst = src.with_name(src.name.replace("-backup.json", "-rollback.json"))
    dst.write_text(json.dumps({"rules": rules}, indent=2) + "\n", encoding="utf-8")
    dst.chmod(0o600)
'
for phase in http_request_firewall_custom http_request_transform http_request_cache_settings http_response_headers_transform http_config_settings; do
  f=~/backups/titanhold-"${phase}"-rollback.json
  [ -s "$f" ] && cf rulesets entrypoint replace --zone-name titanhold.ca --phase "$phase" --validate-only --file "$f"
done
```

### 4.2 Render Single-Zone Payloads Offline & Assert `ceh_*` Preservation

Create gitignored `config.titanhold-eyeeh.json` scoped strictly to `titanhold.ca` (setting `"allow_zaraz_post": false`, adding `"eyeeh-data.titanhold.ca"` to `skip_hosts`, retaining `intake.titanhold.ca`, `ops.titanhold.ca`, `mta-sts.titanhold.ca`, and copying `ceh_waf_5` verbatim as `rules[4]`):

1. Run offline checks:
   ```bash
   cd /home/ubuntu/repos/TitanHold/cloudflare-edge-hardening
   python3 -m unittest discover -s tests -v
   python3 scripts/build_blocklist.py --config config.titanhold-eyeeh.json
   python3 scripts/verify_blocklist.py
   ```
2. **Compose & assert programmatically** (note: `build_blocklist.py` `build_zone_rules()` at `L563-620` ignores `extra_rules` and does **not** inject `intake`/`ops`/`eyeeh-data` clauses into `ceh_waf_1`):
   - Build `output/titanhold-http_request_firewall_custom-entrypoint.json` explicitly offline by combining `output/waf_rules_bundle.json` (`ceh_waf_1..4` base) + live `intake.titanhold.ca` / `ops.titanhold.ca` clauses from `~/backups/titanhold-http_request_firewall_custom-backup.json` + `scripts/verify_repo.py:build_ceh_waf_1_expression()` (`999` chars) + live `ceh_waf_5` (`rules[4]`), then run `sync_cloudflare.tag_managed_rules(..., "waf")`.
   - `len(waf_rules) == 5` and `waf_rules[4]["ref"] == "ceh_waf_5"` with `expression` **byte-equal** to `~/backups/titanhold-http_request_firewall_custom-backup.json`.
   - `live_ceh_refs <= desired_ceh_refs` for every phase (compensating for `find_unmanaged_rules()` skipping `ceh_*` refs — see [Security & Edge Hardening §2.2](Security-and-Edge-Hardening)).
   - Every rule `expression` length is `< 4096` chars (if `ceh_waf_1 >= 4096`, switch immediately to the `88`-char `GET`/`HEAD` lock + `950`-char `http_request_dynamic_redirect` fallback from [Security & Edge Hardening §3.3](Security-and-Edge-Hardening)).
   - `http_response_headers_transform` places `ceh_hdr_2` **strictly after** `ceh_hdr_1`.
   - `http_config_settings` preserves `ceh_cfg_1` (`disable_rum: true`) followed by `ceh_cfg_2` (`bic: false`).
   - `http_request_transform` preserves existing `ceh_rw_*` rules and adds `ceh_rw_eyeeh_strip_qs`.

### 4.3 Validate & Apply via Native `cf 1.2.0` OAuth (`scripts/wave4_cutover.sh`)

```bash
# Default mode is validate-only (zero live mutations):
scripts/wave4_cutover.sh --zone-id "$CF_ZONE_ID" --account-id "$CF_ACCOUNT_ID" \
  --bundle /path/to/waf_rules_bundle.json

# Verified cf 1.2.0 positional syntax (run via --apply ONLY after reviewing render-summary.json):
for phase in http_request_transform http_request_cache_settings http_response_headers_transform http_config_settings http_request_firewall_custom; do
  cf rulesets entrypoint replace "$phase" --zone "$CF_ZONE_ID" \
    --body "$(cat "rendered/titanhold-${phase}-entrypoint.json")" --validate-only
done

# Apply live, then run verify_live.py:
scripts/wave4_cutover.sh --zone-id "$CF_ZONE_ID" --account-id "$CF_ACCOUNT_ID" \
  --bundle /path/to/waf_rules_bundle.json --apply
```

Append entry #10 (`eyeeh.pages.dev/` -> `https://eyeeh.titanhold.ca/`, `301`) to `pages_dev_redirects` (`http_request_redirect`).

### 4.4 Attach Custom Domains (After Edge Shield Is Live)

1. Attach R2 Custom Domain `eyeeh-data.titanhold.ca` to `eyeeh-snapshots`, verify `r2.dev` remains **disabled**, set `minTLS: "1.3"`, and confirm **Smart Tiered Cache ON**. Verify `min_tls_version` via Cloudflare API read-back (`cf -q zones settings get min_tls_version`), because hosts behind WARP Gateway TLS inspection terminate local TLS 1.2 probes at `Gateway CA`.
2. Attach custom domain `eyeeh.titanhold.ca` to Pages project `eyeeh`.

### 4.5 Live Verification Probe Matrix

Wait ~150s for edge propagation, then verify every check:

| Probe | Command / Action | Expected Result |
| :--- | :--- | :--- |
| Dashboard live | `curl -sI https://eyeeh.titanhold.ca/` | `200`, CSP + `COOP` + `CORP: same-site`, `0` Worker headers |
| `pages.dev` canonical | `curl -sI https://eyeeh.pages.dev/` | `301` -> `https://eyeeh.titanhold.ca/` |
| Data cache `HIT` | Call `curl -sI https://eyeeh-data.titanhold.ca/v1/status.json` twice | 2nd returns `Cf-Cache-Status: HIT`; `Cache-Control` has `stale-while-revalidate` and **zero** `s-maxage` |
| Query-strip collapse | `curl -sI 'https://eyeeh-data.titanhold.ca/v1/status.json?bust=999'` | `Cf-Cache-Status: HIT` (same cached object, stripped query) |
| Unknown path blocked | `curl -sI https://eyeeh-data.titanhold.ca/random-nonexistent-path` | **`403`** from WAF (`0` R2 reads; or `302` to `/404` if fallback active) |
| Non-`GET`/`HEAD` blocked | `curl -sI -X POST https://eyeeh-data.titanhold.ca/v1/status.json` | **`403`** from `ceh_waf_1` |
| Cross-origin headers | `curl -sI -H 'Origin: https://example.org' https://eyeeh-data.titanhold.ca/badges/cloudflare.svg` | `Access-Control-Allow-Origin: *`, `Cross-Origin-Resource-Policy: cross-origin`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy: default-src 'none'; sandbox`, `Referrer-Policy: no-referrer` |
| Bot Fight Mode / Camo / RSS | `curl -sA 'github-camo (abc123)' -o /dev/null -w '%{http_code}\n' https://eyeeh-data.titanhold.ca/badges/cloudflare.svg` & `python-requests/2.32` on `/feed.xml` | `200` (no JS challenge) |
| Existing zone services | Spot-check `intake.titanhold.ca`, `ops.titanhold.ca/healthz`, `mta-sts.titanhold.ca/.well-known/mta-sts.txt`, and `agy-ssh.titanhold.ca` (`ceh_waf_5`) | All unchanged; `ceh_cfg_1` `disable_rum: true` intact |

### 4.6 2-Minute Emergency Rollback Procedure

1. **Restore `titanhold.ca` rulesets immediately from pre-validated rollbacks:**
   ```bash
   for phase in http_request_firewall_custom http_request_transform http_request_cache_settings http_response_headers_transform http_config_settings; do
     f=~/backups/titanhold-"${phase}"-rollback.json
     [ -s "$f" ] && cf rulesets entrypoint replace "$phase" --zone "$CF_ZONE_ID" --body "$(cat "$f")"
   done
   ```
2. **Halt R2 Class B exposure (if flooding bypasses edge rules):** Detach Custom Domain `eyeeh-data.titanhold.ca` from `eyeeh-snapshots` (leaving `r2.dev` disabled) — public data plane goes dark in seconds with zero impact on `titanhold.ca`.
3. **Halt poller writes (if `quota_ledger` or upstream errors spike):** Run `wrangler rollback --config wrangler.deploy.jsonc` or remove the `*/2 * * * *` cron trigger temporarily in Cloudflare Dashboard (**Workers & Pages -> `eyeeh-poller` -> Triggers**); Pages UI degrades gracefully via stale banner (`> 15m`) and CDN `stale-if-error=86400`.

---

## 5. Self-Contained `TitanHold-Cloudflare-agy` Bootstrap Prompt

> **Prompt for `antigravity-cloudflare` (`TitanHold-Cloudflare-agy`, `3.8 GiB` RAM, zero swap):**
>
> Working in `/home/ubuntu/repos/TitanHold/EyeEh` (SHA-256 Git repository) and `/home/ubuntu/repos/TitanHold/cloudflare-edge-hardening`, read `AGENTS.md`, `Security-and-Edge-Hardening`, `Architecture-and-Quota-Design`, `UI-and-Data-Contracts`, and `Implementation-Roadmap-and-Runbook` in full. Wave 1 (live probing to `schema_version: 2`, private D1 `eyeeh-db` with `0001_init.sql`, private R2 `eyeeh-snapshots` with `r2.dev` disabled, local gitignored `wrangler.deploy.jsonc`) is complete; execute Waves 2–4.
>
> Export `NODE_OPTIONS="--max-old-space-size=1536"`, `NODE_EXTRA_CA_CERTS=/etc/ssl/certs/ca-certificates.crt`, and `NODE_USE_SYSTEM_CA=1`; install with `npm install --allow-scripts=workerd,esbuild` after `gh api advisories`; keep `"dependencies": {}` and Vitest `singleWorker: true` (or `maxWorkers: 1`). Never read/print/commit `wrangler.deploy.jsonc` or raw IDs; keep `workers_dev: false`, `preview_urls: false`, zero routes, `1` cron (`*/2 * * * *`), `quota_ledger` (`meta.rows_written > 0`), RFC 9111 `Cache-Control` (zero `s-maxage`), and Zero-XSS (`textContent`/`createElement` only). In Wave 4, back up every `titanhold.ca` phase to `~/backups/` (`chmod 600`), validate stripped rollback files first, assert `len(waf_rules) == 5`, `ceh_waf_5` byte-equality, `live_ceh_refs <= desired_ceh_refs`, `"allow_zaraz_post": false`, and `len(expr) < 4096` (falling back to Single Redirect if needed), apply via native `cf 1.1.0` OAuth (`--validate-only` + `replace`), then attach domains and run the full §4.5 probe matrix.
