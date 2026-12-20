# Architecture Decision Records and Audits

This document records the durable architectural decisions (`ADR-001`–`ADR-010`), the Multi-Gemini planning consensus, the Wave 1 empirical feed probe and private provisioning audit, the Round-1 same-family adversarial verification by `Gemini Neon (High)`, and the pending cross-family `Claude Opus 5.5 (High)` (`opus-verifier`) slot for **EyeEh** (`https://eyeeh.titanhold.ca`).

```mermaid
flowchart LR
  Plan["Multi-Gemini Panel (Carbon / Neon / Helium / Hydrogen)"] --> ADRs["ADR-001 to ADR-010 (E1-E12)"]
  ADRs --> Wave1["Wave 1: Live Feed Probes + Private D1/R2"]
  Wave1 --> Audit["Round-1 Audit: Gemini Neon (High) / Opus Pending"]
  Audit --> Wave2["Waves 2-3 Live (Done) + Code Audit GO"]
  Wave2 --> Wave4["Wave 4: titanhold.ca Cutover (Ready)"]
```

---

## Architecture Decision Records (`ADR-001`–`ADR-010`)

### ADR-001 — Pure-Static Cloudflare Pages + R2 Custom Domain (`E1`)

- **Status:** Accepted
- **Context:** Serving a public status dashboard and JSON/Atom/SVG feeds from Workers Static Assets or an SSR Worker consumes shared Cloudflare Free-tier request quotas (`100,000` Worker requests/day account-wide across `titanhold-intel`, `titanhold-agent-intake`, and EyeEh). A traffic spike or scraping wave could exhaust the account quota and disrupt sibling services.
- **Decision:** Host `eyeeh.titanhold.ca` on pure-static Cloudflare Pages project `eyeeh` (`site/`, zero `_worker.js`, zero `functions/`), redirect `eyeeh.pages.dev` (`301`) to `https://eyeeh.titanhold.ca/`, and serve precomputed snapshots from an R2 Custom Domain (`eyeeh-data.titanhold.ca` on bucket `eyeeh-snapshots`) with `r2.dev` disabled, `minTLS: "1.3"`, and Smart Tiered Cache enabled.
- **Alternatives Rejected:**
  - *Workers Static Assets:* Risks Worker invocation billing/quota consumption under uncached requests or routing misconfiguration.
  - *SSR Pages Functions (`_worker.js` / `functions/`):* Violates zero-Worker hot reads and introduces dynamic runtime attack surface.
  - *Public `r2.dev` subdomain:* Rate-limited, lacks custom `titanhold.ca` WAF/Cache Rules, and cannot enforce `ceh_waf_1` or `ceh_hdr_2`.
- **Consequences:** Public reads trigger **0** Worker invocations. Because R2 Custom Domains serve HTTP/1.1 and HTTP/2 only (no HTTP/3), client compatibility remains universal while edge caching absorbs steady and burst traffic at `\$0/month`.

### ADR-002 — Route-less Single-Cron Poller (`E2`)

- **Status:** Accepted
- **Context:** Cloudflare Free accounts allow at most `5` Cron Triggers across all Workers. Sibling production service `titanhold-intel` already consumes `3/5` Cron Triggers (`titanhold-agent-intake` consumes `0`). Exposing HTTP routes on the poller would expand the external attack surface and risk Worker invocation exhaustion.
- **Decision:** Deploy `eyeeh-poller` as a strictly route-less Worker (`workersDev: false`, `previewUrls: false`, zero HTTP routes, zero custom domains, zero Cloudflare API tokens or third-party secrets) with a single Cron Trigger (`*/2 * * * *`). Its `fetch()` handler returns a hardened `404` as defense-in-depth.
- **Alternatives Rejected:**
  - *Multiple Cron Triggers (e.g., per-category schedules):* Would exceed the `5/5` Free-tier account Cron cap.
  - *Public HTTP webhook / manual refresh route:* Creates an unauthenticated DoS and D1/R2 amplification vector.
- **Consequences:** Shared-account Cron usage stays at `4/5` (leaving 1 slot in reserve). Scheduled invocations run predictably (`720/day`, `~21,600/month`) with zero public ingress.

### ADR-003 — Deterministic 3-Shard Polling & Rejecting Cloudflare Workflows (`E3`)

- **Status:** Accepted
- **Context:** Polling all 33 vendors in a single invocation risks exceeding Cloudflare's `6`-simultaneous-connection limit, `10 ms` Free-tier CPU budget, and `50` subrequests/invocation cap. Cloudflare Workflows carries a `3,000` steps/day Free-tier cap, which a 2-minute polling loop across 33 vendors would immediately exceed.
- **Decision:** Partition all `33` services deterministically into `3` balanced shards of `11` services each (`shard = Math.floor(scheduledTime / 120_000) % 3`), yielding a `6`-minute full refresh cycle. Enforce at most `4` concurrent outbound fetches, `AbortSignal.timeout(4000)`, mandatory `await res.body?.cancel()` on unused/`304`/non-`200`/oversized bodies, and `<= 12` external fetches (`<= 24` worst-case subrequests allowing 1 redirect hop each) per shard. Explicitly forbid Cloudflare Workflows.
- **Alternatives Rejected:**
  - *Single monolithic tick (all 33 vendors):* Exceeds safe concurrency, timeout, and CPU margins on the Free tier.
  - *Cloudflare Workflows:* Hits the `3,000` steps/day Free-tier ceiling (`33 × 240 = 7,920+` step transitions/day).
  - *Unbounded `Promise.all()`:* Exhausts the `6` simultaneous connection limit and stalls slow upstreams.
- **Consequences:** Each tick runs cleanly inside `10 ms` CPU and Free subrequest ceilings with bounded latency and deterministic replayability.

### ADR-004 — RFC 9111 `Cache-Control` (No `s-maxage`) & `respect_origin` TTL + Path Shield (`E4`)

- **Status:** Accepted
- **Context:** Combining `s-maxage` with `stale-while-revalidate` violates the intended stale-serving behavior because under RFC 9111 §4.2.4, `s-maxage` overrides `max-age` and disables `stale-while-revalidate` handling in compliant shared caches. Separately, Cloudflare Free-plan Cache Rules using `override_origin` enforce a 2-hour minimum Edge TTL floor, making status updates stale. Finally, random-path floods (e.g., `/<random>`) against an R2 Custom Domain trigger billable R2 Class B reads (`404` responses).
- **Decision:**
  - Strip all query strings on `eyeeh-data.titanhold.ca` via `http_request_transform`.
  - Configure the Cache Rule with `cache: true`, Ignore Query String, and `edge_ttl.mode: "respect_origin"` (never `override_origin`).
  - Omit `s-maxage` from every `Cache-Control` header:
    - `/v1/status.json` and `/feed.xml`: `public, max-age=60, stale-while-revalidate=300, stale-if-error=86400`
    - `/v1/history-24h.json`, `/v1/history-90d.json`, `/v1/incidents.json`, `/v1/catalog.json`, and `/badges/*.svg`: `public, max-age=300, stale-while-revalidate=900, stale-if-error=86400`
  - Lock `ceh_waf_1` to `GET`/`HEAD` plus the exact 39-path allowlist (6 static artifacts + 33 `/badges/<slug>.svg`) so unknown paths terminate at WAF Phase 1 with `0` R2 Class B reads.
  - Pair with a `\$1` Cloudflare account budget alert as the R2 overage backstop (note: Free includes `10M` Class B reads/month; excess is `\$0.36/M`, and Class A excess above `1M` is `\$4.50/M`).
- **Alternatives Rejected:**
  - *`edge_ttl.mode: "override_origin"`:* Free-plan 2-hour minimum floor breaks 60-second status freshness.
  - *Including `s-maxage` alongside `stale-while-revalidate`:* Disables stale serving under RFC 9111 §4.2.4.
  - *Allowing arbitrary paths to reach R2:* Enables cheap `/uuid` cache-miss billing amplification.
- **Consequences:** Edge cache serves fresh 60s/300s responses with seamless stale revalidation during origin hiccups, query-string cache-busting collapses to a single cache key, and unknown-path floods consume zero R2 Class B operations.

### ADR-005 — Coalesced D1 Schema & Authoritative `quota_ledger` (`E5`)

- **Status:** Accepted
- **Context:** D1 and R2 Free-tier quotas are shared across the entire Cloudflare account alongside `titanhold-intel` and `titanhold-agent-intake`. Writing raw per-poll rows (`33 × 240 = 7,920/day`) or calling `R2.list()` / unconditional `R2.put()` wastes write capacity and risks starving sibling services.
- **Decision:** Store zero raw per-poll rows. Coalesce state into 7 D1 tables defined in `migrations/d1/0001_init.sql` (`service_state`, `incidents`, `state_transitions`, `hourly_rollups`, `daily_rollups`, `artifact_digests`, and `quota_ledger`) with 5 supporting indexes. Gate every R2 `put()` by SHA-256 digest equality against `artifact_digests`, forbid `R2.list()`, and enforce authoritative `CHECK` constraints in `quota_ledger`:
  - `d1_reads <= 500000` (500,000/day)
  - `d1_writes <= 25000` (25,000/day)
  - `r2_class_a <= 5000` (5,000/day)
  Account for actual `meta.rows_read` and `meta.rows_written` returned by D1 on every batch.
- **Alternatives Rejected:**
  - *Append-only poll log table:* Unbounded growth and unnecessary daily write churn.
  - *Unconditional R2 snapshot uploads:* Burns Class A operations even during unchanged steady-state cycles.
  - *Soft in-memory counters only:* Resets on Worker isolate eviction; cannot enforce daily ceilings reliably.
- **Consequences:** Steady-state write volume stays far below EyeEh's capped share, keeping ample headroom for sibling TitanHold workloads and `\$0/month` billing.

### ADR-006 — Upstream Fetch & Non-DTD XML Parser Quarantine (`E6`)

- **Status:** Accepted
- **Context:** Fetching third-party status URLs exposes the poller to SSRF via redirects, oversized response memory bombs (Worker 128 MB RAM limit), CPU exhaustion from malicious XML/DTD entity expansion, rate-limit bans (`429`), and accidental cookie/credential leakage.
- **Decision:** Enforce a static HTTPS port-443 vendor host allowlist rejecting all IP literals, RFC 1918, link-local, and ULA addresses. Use `redirect: "manual"` permitting at most `1` allowlisted HTTPS hop, a streaming `<= 512 KB` byte cap with abort/cancel on overflow, zero auth/cookie headers, `User-Agent: EyeEh-StatusMonitor/1.0 (+https://eyeeh.titanhold.ca)`, exponential `429` / `Retry-After` backoff (`6m -> 18m -> 60m`), and a linear non-DTD XML token parser capped at `20` entries per feed.
- **Alternatives Rejected:**
  - *Automatic `redirect: "follow"`:* Allows an upstream redirect chain to target unintended hosts or non-443 ports.
  - *Full DOM/DTD XML libraries:* Heavy bundle footprint, CPU overhead, and entity-expansion risks inside `10 ms` Free CPU.
  - *Unbounded `res.text()` / `res.json()`:* Vulnerable to memory exhaustion on unexpectedly huge vendor responses.
- **Consequences:** Upstream anomalies fail closed and isolated to the offending vendor without compromising poller integrity, latency, or adjacent shards.

### ADR-007 — Zero-XSS Output Pipeline Across DOM, Atom & SVG (`E7`)

- **Status:** Accepted
- **Context:** Vendor incident titles, summaries, and links are untrusted external inputs even when fetched from official status domains. Rendering them via HTML sinks, Atom `CDATA`, or interpolated SVG markup risks stored XSS across `eyeeh.titanhold.ca`, RSS readers, and GitHub Camo embeds.
- **Decision:** Strip all HTML at ingestion into length-capped plain text (`title <= 160`, `summary <= 400`), validate every incident link against `https://` + the vendor's `allowed_hosts`, emit Atom `<summary type="text">` only (no raw `CDATA`), render SVG badges exclusively from hardcoded vendor display names plus fixed status enum labels with `Content-Security-Policy: default-src 'none'; sandbox` and `X-Content-Type-Options: nosniff`, and build the dashboard DOM using `textContent` / `createElement` only (zero `innerHTML`, `outerHTML`, or `insertAdjacentHTML`).
- **Alternatives Rejected:**
  - *Client-side HTML sanitization library:* Larger bundle, unnecessary runtime parsing risk, and still trusts upstream markup.
  - *Dynamic vendor text inside SVG badges:* Expands XSS and SVG layout-injection surface unnecessarily.
- **Consequences:** Every output format (JSON, Atom 1.0, SVG, and HTML DOM) enforces defense-in-depth plain-text rendering verified by automated repository checks.

### ADR-008 — `titanhold.ca` Single-Zone `ceh_*` Coexistence (`E8`)

- **Status:** Accepted
- **Context:** `titanhold.ca` already operates under `cloudflare-edge-hardening` at the Free-plan `5/5` WAF custom rule ceiling, protecting `agy-ssh.titanhold.ca` (`ceh_waf_5`), `intake.titanhold.ca`, `ops.titanhold.ca`, `mta-sts.titanhold.ca`, and zone configuration rules `ceh_cfg_1..2` (including `disable_rum: true`). Running bare multi-zone scripts or adding a 6th WAF rule would fail or clobber live production edge controls.
- **Decision:** Apply EyeEh edge changes strictly via a scoped single-zone `cloudflare-edge-hardening` config after taking a live ruleset backup to `~/backups/`, running `guard_entrypoint_put`, and validating with `cf rulesets entrypoint replace --validate-only`. Fold `eyeeh-data.titanhold.ca` `GET`/`HEAD` + 39-path lock into `ceh_waf_1` (or documented Single Redirect fallback if Wirefilter length nears `4,096` chars), add `eyeeh-data.titanhold.ca` to `skip_hosts` in `ceh_waf_2..4`, and add `ceh_hdr_2` ordered after `ceh_hdr_1` setting `Cross-Origin-Resource-Policy: cross-origin`, `Access-Control-Allow-Origin: *`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy: default-src 'none'; sandbox`, and `Referrer-Policy: no-referrer`.
- **Alternatives Rejected:**
  - *Adding a 6th WAF custom rule:* Exceeds Cloudflare Free-plan `5/5` custom rule limit.
  - *Running bare `apply_hardening.py` / `build_blocklist.py`:* Risks overwriting unrelated zones or dropping unmanaged `ceh_waf_5` rules.
  - *Putting `ACAO: *` on all of `titanhold.ca`:* Over-exposes unrelated hosts; scoping via `ceh_hdr_2` isolates the public data plane.
- **Consequences:** Existing `titanhold.ca` services remain intact, RSS readers and GitHub Camo badges bypass bot/challenge rules cleanly, and rollback is deterministic from the saved backup.

### ADR-009 — Smallest-Endpoint Upstream Polling (`E3`, `E6`)

- **Status:** Accepted
- **Context:** Full-history status endpoints impose steep bandwidth and parsing costs that jeopardize the `10 ms` Free-tier CPU limit and `512 KB` stream cap. Empirical Wave 1 probing showed Statuspage `summary.json` payloads can reach `~330 KB` (enumerating hundreds of components), and Google's full-history `incidents.json` files reach `~270–290 KB`, whereas lightweight official endpoints exist on the same vendor hosts.
- **Decision:** Standardize `config/services.json` (`schema_version: 2`) on the smallest official machine-readable endpoint per vendor:
  - *Statuspage v2:* `status.json` + `incidents/unresolved.json` (never `summary.json`); Square uses `status.json`-only because its `incidents/unresolved.json` returns `404`.
  - *Google Workspace / Google Cloud:* Official Atom feeds (`feed.atom`, roughly `8 KB` / `37 KB`) instead of full-history `incidents.json` (`270–290 KB`).
  - *Microsoft Azure:* Current official RSS host `rssfeed.azure.status.microsoft` (replacing the retired legacy Azure CDN status feed hostname, which now redirects to a favicon).
  - *Custom JSON:* Slack `slack-status.com/api/v2.0.0/current` and Stripe `status.stripe.com/current` (`~200 B`, since `/api/v2` paths return `404` on Stripe's status host).
  Enforce the non-`summary.json` / non-`/incidents.json` policy continuously via `tests/test_repo_invariants.py`.
- **Alternatives Rejected:**
  - *Statuspage `summary.json`:* Inflates payload size by `10x–30x` for unused component lists, straining `10 ms` CPU parsing.
  - *Google full-history `incidents.json`:* Exceeds minimal delta needs and wastes outbound parsing work every 6 minutes.
  - *Third-party mirror feeds (e.g., FeedBurner for Okta):* Introduces an external dependency outside first-party vendor `allowed_hosts`.
- **Consequences:** Typical per-endpoint payloads stay compact (well under the `512 KB` ceiling), shard CPU time remains minimal, and `scripts/verify_repo.py` prevents regressions back to heavy or retired endpoints.

### ADR-010 — Honest `official_link_only` Policy for WAF-Gated & JS-Only Portals (`E10`)

- **Status:** Accepted
- **Context:** Several essential Canadian business services lack a public first-party machine-readable status feed, require OAuth tenant authentication (Microsoft 365 Graph API; portal returns GET `200` / HEAD `401`), render strictly client-side with no public feed (Synology, where `status.synology.com` fails DNS resolution and page bundles reference only `SYNO_AI` widget health), expose HTML-only outage portals verified HTTP `200` (Rogers `www.rogers.com/support/outage`, Bell `support.bell.ca/outage-check`, Telus, Canada Post, and CRA's login-services page after its prior maintenance URL returned `404`), or block non-browser HTTP clients with WAF challenges (Purolator `403`). Treating synthetic HTTP probe failures or bot-blocks as outages produces false positives and risks ToS violations.
- **Decision:** Replace the legacy reachability-probe adapter design with strict `official_link_only` entries in `schema_version: 2`. Any service without an approved first-party machine-readable feed sets `feed_url: null` and `incidents_url: null`, is **never** probed by `eyeeh-poller`, and renders honestly as `"See official status page"` (`link_only` state) rather than an operational check or outage. Enforce this invariant in `scripts/verify_repo.py`.
- **Alternatives Rejected:**
  - *Synthetic HTML scraping or headless browsers:* Violates `E10`, ToS, and Free-tier Worker constraints.
  - *Downdetector / third-party crowdsourced scraping:* Prohibited by `E10` (IP/ToS/accuracy risk).
  - *Toggling `401`/`403`/`404` HTTP responses as outages:* Generates false alarms whenever vendors enable WAF rules or change marketing page paths.
- **Consequences:** Zero false outages from WAF challenges or retired URLs, zero unauthorized scraping, and transparent coverage expectations for Canadian SMB operators.

---

## Multi-Gemini Planning Consensus Log

Planning and pre-implementation review ran across four Gemini agents before Wave 1 execution (full internal session UUIDs truncated to 8-character prefixes per `E11` / `UUID_RE`):

| Role | Model | Session Prefix | Key Contributions & Decisions |
| :--- | :--- | :--- | :--- |
| Coordinator | `Gemini Carbon (Medium)` | — | Synthesized `E1`–`E12`, balanced 33-service 3-shard plan, reconciled single-zone `ceh_*` coexistence rules |
| Panelist | `Gemini Neon (High)` | `4183d494` | Flagged RFC 9111 §4.2.4 `s-maxage` + `stale-while-revalidate` conflict; validated `respect_origin` vs Free-plan 2h `override_origin` floor; verified `quota_ledger` shared-account protection |
| Panelist | `Gemini Helium (Low)` | `abd034e1` | Audited Free-tier quota math (`4/5` Cron Triggers, rejecting Workflows `3,000` steps/day cap), proposed exact 39-path `ceh_waf_1` R2 Class B shield |
| Panelist | `Gemini Hydrogen (Low)` | `2fe6b92b` | Cross-checked service catalog coverage, smallest-endpoint payload bounds, and pure-static `site/` Zero-XSS / WCAG constraints |

**Key Consensus Refinements Adopted:**
1. Removed `s-maxage` wherever `stale-while-revalidate` is emitted (`ADR-004`).
2. Added exact 39-path `ceh_waf_1` allowlist on `eyeeh-data.titanhold.ca` to eliminate `/uuid` `404` R2 Class B read amplification (`ADR-004`).
3. Rejected Cloudflare Workflows and locked `eyeeh-poller` to 1 Cron Trigger and 3 balanced shards (`ADR-002`, `ADR-003`).
4. Adopted `schema_version: 2` smallest-endpoint selection and honest `official_link_only` handling (`ADR-009`, `ADR-010`).

---

## Wave 1 Empirical Feed Probe & Private Provisioning Audit

Wave 1 established verified upstream sources and private-only Cloudflare storage before creating any public DNS endpoint:

- **Catalog Upgrade (`schema_version: 2`):**
  - Confirmed 33 unique services across 6 Canadian SMB categories, partitioned `11 / 11 / 11` across Shards `0 / 1 / 2`.
  - Replaced legacy Azure CDN status feed URL (retired; redirects to a favicon) with `rssfeed.azure.status.microsoft`.
  - Replaced Statuspage `summary.json` (`~330 KB`) with `status.json` + `incidents/unresolved.json` (except Square, which uses `status.json`-only after `incidents/unresolved.json` returned `404`).
  - Selected Google Workspace and Google Cloud Atom feeds (`~8 KB` / `~37 KB`) instead of full-history `incidents.json` (`~270–290 KB`).
  - Verified Slack (`slack-status.com/api/v2.0.0/current`) and Stripe (`status.stripe.com/current`, `~200 B`).
  - Moved WAF-gated, OAuth-only, and JS-only portals (including Microsoft 365, Synology, Okta, Shopify, Interac, Wagepoint, Dayforce, Rogers, Bell, Telus, Canada Post, Purolator, and CRA) to `official_link_only` (zero polling, zero false outages).
  - Updated shard worst-case subrequest budgets (`<= 24` per shard allowing 1 redirect hop per fetch).
- **Private Cloudflare Provisioning (Zero Public Exposure, Zero Committed IDs):**
  - Private D1 database **`eyeeh-db`** created in region **`ENAM`**; `migrations/d1/0001_init.sql` applied cleanly (`7` coalesced tables, `5` indexes, `quota_ledger` `CHECK` constraints `500000` reads / `25000` writes / `5000` R2 Class A).
  - Private R2 bucket **`eyeeh-snapshots`** created in region **`ENAM`** with **`r2.dev` disabled** and **zero custom domains attached** yet.
  - Local deployment configuration written to gitignored `wrangler.deploy.jsonc`; committed `wrangler.jsonc` retains `<D1_DATABASE_ID>` placeholder and `cloudflare.config.ts` reads `process.env.D1_DATABASE_ID` (`E11`).
- **Intentionally Gated to Waves 3–4:**
  - `\$1` Cloudflare account budget alert setup.
  - Cloudflare Pages project `eyeeh` (`eyeeh.titanhold.ca`) and dedicated `auto_install: false` Web Analytics site.
  - R2 Custom Domain attachment (`eyeeh-data.titanhold.ca`, `minTLS: "1.3"`) and scoped `titanhold.ca` `ceh_*` edge rule updates.

---

## Round-1 Adversarial Verification (`Gemini Neon (High)`) & Pending Cross-Family Opus Slot

- **Round-1 Reviewer:** `Gemini Neon (High)` (`opus-verifier` role — **same-family adversarial verifier**, NOT cross-family Claude Opus). Cross-family `Claude Opus 5.5 (High)` was unavailable due to `RESOURCE_EXHAUSTED (429): Third-party quota reached` (reset window `~82h42m`).
- **Initial Round-1 Findings (`#12`) -> Re-Verification Verdict (`#22`):** **`GO`** — all blockers (`B1`–`B3`) and minor notes (`N1`–`N5`) verified remediated; offline checks passed (`verify_repo.py --check-wiki .wiki-work` exit `0`, `17/17` unit tests OK under both normal and `python -O`, `ceh_*` Wirefilter lengths and R2 Class B DDoS math verified accurate against `cloudflare-edge-hardening` primary code).
- **Waves 2–4 Implementation Adversarial Audit (`code-verifier`, `Gemini Neon (High)`, `#35` -> `#45`):** **`VERDICT: GO`** — fixed `B1`–`B3` and `N1`–`N5` before private deployment:
  - `B1` (Zombie incidents): Added `incidents_authoritative?: boolean` on `PollResult` (`src/types.ts`, `src/adapters/*`) and index-backed auto-resolution `UPDATE incidents` in `src/d1-ledger.ts` (preserving open rows on `304`/failure/`incidents_authoritative: false` and `rss_atom` 24h window).
  - `B2` & `N1` (D1 read budget & midnight rollup): Gated `pruneRetentionTick()` behind `isTopOfHour`, bumped `EST_TICK_READS` to `600`, and refreshed yesterday's `daily_rollups` at `00:00–00:01 UTC`.
  - `B3` & `N4` (Edge ops): Updated `scripts/wave4_cutover.sh` to verified `cf 1.2.0` positional `<phase>`, `--zone`, `-q`, `--body "$(cat "$file")"`, `--validate-only`, and account-scope `CLOUDFLARE_ACCOUNT_ID`; fixed `scripts/render_edge_rules.py` unwrapped `and not (...)` and parenthesized `not (http.host in {...})` parsing.
  - `N2`, `N3`, & `N5` (Frontend): Normalized `incident_id || id` and `slug || service_slug`, wired `#kpi-ca-incidents` to `summary.ca_impacted_incidents`, preserved `no_data` sparkline styling (`--spark-empty`), and added `loading="lazy"` on `#badge-preview-img`.
  - **Checks:** `bun test` (`37/37`), `python scripts/verify_repo.py` (OK), `python -m unittest` & `python -O -m unittest` (`27/27` each), `wrangler deploy --dry-run --config wrangler.deploy.jsonc` (`132.22 KiB` / gzip `27.30 KiB`).
- **Round-1 Findings Verified Remediated:**
  - `B1` (`arch-designer`): Fixed `hourly_rollups` daily pruning leak (multi-tick `LIMIT 250` drain until `meta.changes < 250`), `/v1/status.json` `bars_24h` `rows_read` reuse (`15m` shared scan), default hourly `daily_rollups` aggregation, and complete D1 `rows_written` math with `2x` index bounds.
  - `B2` (`integrator-ci`): Added `git ls-files -- wrangler.deploy.jsonc` untracked check, tightened `S_MAXAGE_RE` (`\bs-maxage=\d+`) across `AGENTS.md`/`src/**`/wiki `.md`, rejected non-443 ports & URL credentials in `_validate_https_url()`, and rejected raw 32-hex IDs (`HEX32_RE`).
  - `B3` (Cross-doc consistency): Aligned `ca_impacted` derivation, `link_only` `0`->`null` sentinel, and `"See vendor"` SVG label (`catalog-lead`, `arch-designer`), updated Rogers/Bell Wave 1 verified `200` status (`security-roadmap`), and corrected `ADR-010` + Round-1 reviewer attribution (`integrator-ci`).
  - `N1`–`N5` (Minor notes): Offline `ceh_waf_1..5` renderer composition note, `scheduledTime / 120_000` shard formula, `el()`/`safeHttpsUrl()`/RFC 4151 Atom `tag:` URI sanitization, `quota_ledger` `Step A`+`Step B` self-accounting & idempotent full-day `SUM`/`MAX` overwrite, and `object-src 'none'` in `site/_headers` CSP.

### Cross-Family `Claude Opus 5.5 (High)` (`opus-verifier`) Audit Slot

*Status: **Pending** (`RESOURCE_EXHAUSTED (429): Third-party quota reached`; resets in `~82h42m`). Re-run bounded read-only cross-family verification when quota resets.*

| Check ID | Scope | Round-1 (`Gemini Neon (High)`) | Cross-Family Opus Slot |
| :--- | :--- | :--- | :--- |
| `AUDIT-01` | `config/services.json` (`schema_version: 2`, 33 services, `11/11/11` shards, `<= 24` worst-case subrequests) | **GO** (`B3.1` verified) | `[ ] Pending (429 reset ~82h42m)` |
| `AUDIT-02` | `ceh_waf_1` 39-path expression length vs `4,096`-char Wirefilter limit & Single Redirect fallback | **GO** (`N1` verified) | `[ ] Pending (429 reset ~82h42m)` |
| `AUDIT-03` | `wrangler.jsonc` / `cloudflare.config.ts` zero raw IDs, `workers_dev: false`, `preview_urls: false`, `<= 1` Cron | **GO** (`B2.1` verified) | `[ ] Pending (429 reset ~82h42m)` |
| `AUDIT-04` | `migrations/d1/0001_init.sql` coalesced schema, `quota_ledger` `CHECK` limits, & D1 read/write math | **GO** (`B1`, `N4` verified) | `[ ] Pending (429 reset ~82h42m)` |
| `AUDIT-05` | RFC 9111 `Cache-Control` consistency (no `s-maxage` with `stale-while-revalidate`, `respect_origin` TTL) | **GO** (`B2.2` verified) | `[ ] Pending (429 reset ~82h42m)` |
| `AUDIT-06` | `titanhold.ca` `ceh_*` coexistence (`ceh_waf_5`, `intake`, `ops`, `mta-sts`, `ceh_cfg_1..2`, `ceh_hdr_2` ordering) | **GO** (`B3.3`, `N1`–`N2` verified) | `[ ] Pending (429 reset ~82h42m)` |
| `AUDIT-07` | Zero-XSS, `object-src 'none'`, `E6` URL/port checks, `E10`–`E12` hygiene, zero UUIDs/32-hex, escaped currency | **GO** (`B2.3`, `N3`, `N5` verified) | `[ ] Pending (429 reset ~82h42m)` |
| `AUDIT-08` | Wiki completeness (9 files, 6 deep pages `>= 100` lines, 33 slugs) & cross-doc schema consistency | **GO** (`B3.1`–`B3.4` verified) | `[ ] Pending (429 reset ~82h42m)` |

## ADR-011 — Schema v3 Direct Platform/API Probes & Network Metadata (2026-12-20)

- **Status:** Accepted & Implemented
- **Context:** Externally hosted vendor status pages (e.g., Statuspage v2) and marketing homepages frequently remain `200 OK` / `"All Systems Operational"` during real API, identity, or payment-rail outages. Operators also need ASN, CIDR prefix, IP-range feed, authoritative DNS, and TLS target metadata for future BGP/route and DNS/cert monitoring.
- **Decision:**
  1. Replace `statuspage_v2`, `rss_atom`, and `custom_json` polling with a single unified `platform_probe` adapter (`src/adapters/platform-probe.ts`) targeting publicly documented platform, API, OIDC discovery, or auth-gated gateway endpoints (`32` probed services across `3` shards of `11`; `rogers` `AS812` kept honest `official_link_only` and BGP-monitor ready).
  2. Retain `official_status_url` on every service strictly as a visitor link; forbid status-page hosts and bare `www.` homepages in `probe_config.url` via `src/catalog.ts` and `scripts/verify_repo.py`.
  3. Require structured vendor `Content-Type` or body assertions whenever `expect_status` accepts `401` or `403`, so generic CDN WAF HTML `403` blocks fail loudly instead of passing falsely.
  4. Apply a flap-resistant ladder (`429` backs off without outage; `1st` failure = `degraded`; `2nd+` = `partial_outage` or `major_outage` with deterministic EyeEh-observed incident; recovery auto-resolves).
  5. Add additive D1 migration `migrations/d1/0002_probe_metrics.sql` (`last_latency_ms`, `last_http_status`), bump JSON schemas to `schema_version: 3`, and expose full `network` metadata (`service_hosts`, `asns`, `ip_ranges_url`, `ip_ranges_docs_url`, `observed_prefixes`, `authoritative_ns`, `dns_cert_targets`, `bgp_monitor_ready`) in `/v1/status.json`, `/v1/catalog.json`, `site/assets/data/catalog-fallback.json`, and the Zero-XSS service detail drawer.
  6. Keep all `39` R2 artifact paths and RFC 9111 `Cache-Control` headers unchanged so zero `titanhold.ca` WAF, cache, or redirect ruleset changes are required.
- **Consequences:** Real platform availability and latency are measured directly across Canadian business dependencies; `rogers` avoids misleading Akamai-edge portal probes; all `33` services are ready for future BGP/route and DNS/cert monitoring overlays.

## ADR-012 — Schema v4 Dual-Signal Advisories, Workers AI & Canadian Breaches Tracker (2026-12-20)

- **Status:** Accepted & Implemented
- **Context:** Operators want direct platform/API probe truth *plus* official vendor status-page advisories side-by-side, automated outage root-cause/impact summaries within the Cloudflare Free tier, and a dedicated Canadian entity data breach & cyber advisory tracker. Also `api.github.com/zen` experienced unauthenticated `403` rate limiting from shared Cloudflare Workers egress.
- **Decision:**
  1. **Dual-signal separation:** Keep `platform_probe` as primary reachability/latency truth (`source = 'platform_probe'`), restore 20 verified official vendor status-page feeds via `src/adapters/vendor-advisories.ts` (`source = 'vendor_advisory'`), and scope D1 auto-resolve sweeps strictly by `source` so neither signal overwrites the other. Switch `github` direct probe to `https://token.actions.githubusercontent.com/.well-known/openid-configuration` (`AS36459`).
  2. **Event-driven Workers AI:** Bind `AI: bindings.ai()` running `@cf/ibm-granite/granite-4.0-h-micro` strictly on new/updated active incidents (0 neurons on quiet days) and newly ingested breaches, hard-capped at `quota_ledger.ai_calls <= 25/day`, with strict `stripHtmlAndControl()` sanitization (`E7`).
  3. **Canadian Breaches Tracker (`/v1/breaches.json`):** Aggregate `cyber.gc.ca` CCCS RSS (60m), `oipc.ab.ca` Alberta PIPA breach RSS (60m), and Have I Been Pwned `/api/v3/breaches` filtered for Canadian entities (6h, mandatory CC BY 4.0 hyperlink attribution to `https://haveibeenpwned.com`), expanding `ceh_waf_1` to **40** allowlisted paths (`7` static artifacts + `33` badges).
- **Consequences:** Stays `\$0/month` on Cloudflare Free tier while giving Canadian SMB operators direct probe telemetry, vendor advisories, AI-assisted incident analysis, and breach/cyber awareness in one Zero-XSS dashboard.
