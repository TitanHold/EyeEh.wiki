# Architecture and Quota Design

> [!NOTE]
> **Cost Target:** `\$0/month` (Cloudflare Free Tier) · **Schema:** `schema_version: 2` (`33` services: `20` polled + `13` `official_link_only`) · **Hot Read Worker Invocations:** `0` · **Poller Budget:** `720` Cron ticks/day (`*/2 * * * *`) · **Invariants:** `E1`–`E12` (see `AGENTS.md`).
> **Companion Specs:** [UI & Data Contracts](UI-and-Data-Contracts) · [Security & Edge Hardening](Security-and-Edge-Hardening) · [Canadian Service Catalog](Canadian-Service-Catalog) · [Implementation Roadmap & Runbook](Implementation-Roadmap-and-Runbook) · [ADRs & Audits](Architecture-Decision-Records-and-Audits).

---

## 1. End-to-End CQRS Topology

EyeEh separates the **hot public read plane** from the **cold background write plane** so every dashboard load, JSON API poll, Atom feed fetch, and README badge embed triggers **zero** Cloudflare Worker invocations.

```mermaid
flowchart TB
    subgraph Clients["Public Clients & Ecosystem Consumers"]
        Browser["Browser Dashboard (60s + 0-15s Jitter)"]
        RSS["Atom Readers (/feed.xml)"]
        Camo["GitHub Camo & External Embeds (/badges/*.svg)"]
        Probe["Random-Path / Method Floods"]
    end

    subgraph EdgeGate["titanhold.ca Edge Gate (Scoped ceh_* Coexistence)"]
        PagesRedirect["eyeeh.pages.dev -> 301 https://eyeeh.titanhold.ca/"]
        WAF1["ceh_waf_1: GET/HEAD + 39-Path Allowlist (Blocks Unknown Paths)"]
        WAFSkip["ceh_waf_2..4: skip_hosts eyeeh-data.titanhold.ca"]
        WAF5["ceh_waf_5: Preserved Unmodified (agy-ssh.titanhold.ca)"]
        QStrip["http_request_transform: Strip Query Strings"]
        CacheRule["Cache Rule: Ignore Query String + respect_origin"]
        Hdr2["ceh_hdr_2 (after ceh_hdr_1): CORP + ACAO + Sandbox CSP"]
        STC["Smart Tiered Cache (Regional Upper-Tier Consolidation)"]
    end

    subgraph HotRead["Zero-Worker Hot Read Plane"]
        Pages["Pure-Static Pages: eyeeh (site/, _headers, 0 Workers)"]
        R2["R2 Custom Domain: eyeeh-data.titanhold.ca (eyeeh-snapshots, ENAM)"]
    end

    subgraph ColdWrite["Cold Background Write Plane (Route-less)"]
        Cron["Account Cron Trigger: */2 * * * * (4/5 Account Cap)"]
        Poller["Worker: eyeeh-poller (workersDev: false, previewUrls: false)"]
        D1["D1 SQLite: eyeeh-db (ENAM, 7 Coalesced Tables, 5 Indexes)"]
    end

    subgraph External["Official Vendor Status Endpoints (HTTPS:443 Allowlist)"]
        SP["14 statuspage_v2 (27 fetches/cycle)"]
        Feed["4 rss_atom (4 fetches/cycle)"]
        CJ["2 custom_json: Slack & Stripe (2 fetches/cycle)"]
        LO["13 official_link_only (0 fetches/cycle)"]
    end

    Browser --> Pages
    PagesRedirect -.-> Pages
    Browser --> WAF1
    RSS --> WAF1
    Camo --> WAF1
    Probe -->|"Blocked at Phase 1 (0 Class B)"| WAF1
    WAF1 --> WAFSkip --> WAF5 --> QStrip --> CacheRule --> Hdr2 --> STC --> R2

    Cron --> Poller
    Poller -->|"max 4 concurrent, 4s timeout, <=512 KB"| SP
    Poller -->|"non-DTD XML, <=20 entries"| Feed
    Poller -->|"strict schema validation"| CJ
    Poller -.->|"Never probed"| LO
    Poller -->|"db.batch() <=50 stmts + quota_ledger"| D1
    Poller -->|"SHA-256 delta-gated put() (no list)"| R2
```

### 1.1 Component Ownership & Invocation Matrix

| Component | Hostname / Binding | Plane | Role | Worker Invocations |
| :--- | :--- | :--- | :--- | :--- |
| Pure-Static Pages (`eyeeh`) | `eyeeh.titanhold.ca` | Hot Read | Serves static `site/` HTML/CSS/JS with `_headers`; `eyeeh.pages.dev` `301`-redirects here | `0` |
| R2 Custom Domain (`eyeeh-snapshots`) | `eyeeh-data.titanhold.ca` | Hot Read | Serves `6` JSON/Atom artifacts + `33` `/badges/<slug>.svg` (`r2.dev` off, `minTLS: "1.3"`, Smart Tiered Cache ON) | `0` |
| Route-less Poller (`eyeeh-poller`) | `*/2 * * * *` (no route) | Cold Write | Polls `1` of `3` shards (`11` services/tick; `20` polled total across `6` min), updates D1, delta-writes R2 | `720/day` (`21,600/month`) |
| Coalesced SQLite (`eyeeh-db`) | Binding `EYEEH_DB` | Cold Write | `7` coalesced tables + `5` indexes (`ENAM`), authoritative `quota_ledger` circuit breaker | `0` (D1 internal) |
| Edge Rules (`titanhold.ca`) | `ceh_waf_1..5`, `ceh_hdr_2`, `ceh_cfg_1..2` | Hot Read | Method + 39-path lock, query stripping, RFC 9111 caching, cross-origin badge headers | `0` |

---

## 2. Pure-Static Cloudflare Pages vs. Workers Static Assets

Cloudflare offers two static hosting models: **Pure-Static Pages** (`site/` with zero `_worker.js` and zero `functions/`) and **Workers Static Assets**. EyeEh mandates **Pure-Static Pages (`eyeeh`)** (`E1`) to eliminate shared-account Worker request exhaustion and billing traps.

| Dimension | Pure-Static Pages (`eyeeh`, **Selected**) | Workers Static Assets (**Rejected**) |
| :--- | :--- | :--- |
| **Default Static Billing** | Free, unlimited static asset requests | Free and unlimited *only* when `run_worker_first` is `false` and Workers Cache is disabled |
| **`run_worker_first` Trap** | Not applicable — no Worker script exists | Enabling `run_worker_first: true` for headers/redirects invokes the Worker on *every* HTML/CSS/JS request, exhausting the `100,000/day` Free cap under a modest spike |
| **Workers Cache (`cache.enabled: true`) Billing Trap** | Not applicable — standard CDN caching only | Enabling Workers Cache causes **all** requests — including normally free static asset cache hits — to count at the standard Workers request rate |
| **Security Headers** | Native `site/_headers` applied at edge | Requires `_headers` or Worker middleware (tempts `run_worker_first`) |
| **Blast-Radius Isolation** | Completely decoupled from `titanhold-intel` and `titanhold-agent-intake` Worker quotas | Shares the `100,000/day` account-wide Worker request budget |
| **`.pages.dev` Canonicalization** | Account Bulk Redirect (`pages_dev_redirects` entry `#10`: `eyeeh.pages.dev/` -> `https://eyeeh.titanhold.ca/` `301`) | Requires disabling `workers_dev` and separate custom domain routing |
| **Web Analytics (RUM)** | Dedicated `auto_install: false` Pages Web Analytics site via `build_config`-only PATCH while keeping `ceh_cfg_1` `disable_rum: true` | Manual beacon injection with no native Pages `build_config` binding |

---

## 3. R2 Custom Domain & HTTP Protocol Profile (`eyeeh-data.titanhold.ca`)

The public snapshot plane mounts bucket `eyeeh-snapshots` (`ENAM`) exclusively behind the custom domain `eyeeh-data.titanhold.ca` (`E1`):

| Setting | Required Value | Rationale |
| :--- | :--- | :--- |
| **`r2.dev` Public Dev URL** | **Disabled** | Eliminates an unshielded bypass hostname that skips `ceh_waf_1`, query stripping, and `ceh_hdr_2` |
| **Minimum TLS Version** | `minTLS: "1.3"` | Matches `titanhold.ca` zone transport security posture |
| **HTTP Protocol / ALPN** | **HTTP/1.1 & HTTP/2 only** (`alpn="h2"`) | R2 Custom Domains do **not** serve HTTP/3 (unlike Cloudflare Pages on `titanhold.ca`); document clients accordingly |
| **Smart Tiered Cache** | **ON** | Consolidates cache misses across `300+` edge PoPs through a small set of regional upper-tier hubs, bounding R2 Class B reads |
| **Object Listing (`R2.list()`)** | **Zero** (`E5`) | Eliminates Class A list charges; change detection uses D1 `artifact_digests` (`39` rows) |
| **CORS / CORP Headers** | `ceh_hdr_2` (ordered after `ceh_hdr_1`) | Sets `Cross-Origin-Resource-Policy: cross-origin`, `Access-Control-Allow-Origin: *`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy: default-src 'none'; sandbox`, `Referrer-Policy: no-referrer` |
| **Allowlisted Paths** | Exact `39` paths | `6` static artifacts (`/v1/status.json`, `/v1/history-24h.json`, `/v1/history-90d.json`, `/v1/incidents.json`, `/v1/catalog.json`, `/feed.xml`) + `33` `/badges/<slug>.svg` |

> [!IMPORTANT]
> Because `eyeeh-data.titanhold.ca` is a separate origin from `eyeeh.titanhold.ca`, browser dashboard fetches use **simple `GET` requests only** (zero custom `Cache-Control`, `If-None-Match`, or `Authorization` headers) so browsers never trigger `OPTIONS` CORS preflights that `ceh_waf_1` (`GET`/`HEAD` only) would reject.

---

## 4. Route-less Single-Cron Poller (`eyeeh-poller`) & Account Limits

`eyeeh-poller` enforces `E2` and `E3` via `cloudflare.config.ts` and `wrangler.jsonc` (`database_id: "<D1_DATABASE_ID>"` placeholder; gitignored deploy config generated locally):

- **Zero Public Surface:** `workersDev: false`, `previewUrls: false`, zero HTTP routes, zero custom domains, zero Cloudflare API tokens, and zero third-party secrets.
- **Defense-in-Depth `fetch()` Handler:** Returns `404 Not Found` with `X-Content-Type-Options: nosniff`, `Content-Security-Policy: default-src 'none'; sandbox`, and `Cache-Control: no-store`.
- **Single Cron Trigger:** `*/2 * * * *` -> `720` scheduled invocations/day (`240` complete `6`-minute cycles/day). Shard index is deterministic and stateless:
  ```ts
  const shard = Math.floor(controller.scheduledTime / 120_000) % shardCount; // 0, 1, or 2
  ```

### 4.1 Account Cron Budget & Zero-Workflow Decision

| Worker / System | Cron Triggers Used | Share of Account Cap (`5`) | Workflows Used |
| :--- | :--- | :--- | :--- |
| `titanhold-intel` (existing account allocation per `E2`) | `3` | `3/5` | Shared (existing budget) |
| `titanhold-agent-intake` | `0` | `0/5` | `0` |
| `eyeeh-poller` (`*/2 * * * *`) | `1` | `1/5` | **`0` (prohibited)** |
| **Total Account Utilization** | **`4`** | **`4/5` (`1` slot headroom)** | Within `3,000 steps/day` |

**Why Cloudflare Workflows Are Rejected (`E3`):** On the Workers Free tier, Cloudflare Workflows cap at **`3,000 steps/day`** account-wide. At `720` cron ticks/day, even a minimal `5`-step Workflow (`fetch` -> `parse` -> `d1` -> `render` -> `r2`) consumes `3,600 steps/day` (`120%` of the entire account cap), starving `titanhold-intel`'s Workflows. Plain `scheduled()` execution inside `eyeeh-poller` uses **`0` Workflow steps**.

### 4.2 Deterministic 3-Shard Partition & Subrequest Budget

From `config/services.json` (`schema_version: 2`, `33` unique services across `6` categories):

| Shard | Total Services | Polled Services | `official_link_only` | Adapter Breakdown | External Fetches / Tick | Worst-Case Subrequests (`2x`, 1 Redirect Hop) | Free Cap (`50`) Headroom |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Shard `0`** | `11` | `6` | `5` | `6` dual-URL `statuspage_v2`, `5` `official_link_only` | **`12`** | **`24`** | `52%` |
| **Shard `1`** | `11` | `8` | `3` | `3` `rss_atom`, `1` `custom_json`, `3` dual-URL `statuspage_v2`, `1` `status.json`-only `statuspage_v2` (`square`), `3` `official_link_only` | **`11`** | **`22`** | `56%` |
| **Shard `2`** | `11` | `6` | `5` | `1` `rss_atom`, `4` dual-URL `statuspage_v2`, `1` `custom_json`, `5` `official_link_only` | **`10`** | **`20`** | `60%` |
| **Cycle Total (`6m`)** | **`33`** | **`20`** | **`13`** | `14` `statuspage_v2` · `4` `rss_atom` · `2` `custom_json` · `13` `official_link_only` | **`33`** | **`66`** | Per-invocation bounded |

**Per-Tick Compute & Connection Bounds (`E3`):**
- Max **`4` concurrent** outbound fetches (of Cloudflare Workers' `6` simultaneous outbound connection limit), leaving `2` slots free.
- **`AbortSignal.timeout(4000)`** per outbound request so one stalled vendor never consumes the `30s` scheduled wall-clock window.
- **`<= 512 KB`** streaming response body cap (`E6`); discard/cancel readers immediately once exceeded.
- Mandatory **`await res.body?.cancel()`** on every unused, `304`, non-`200`, or oversized response body to release sockets promptly.
- **`10 ms` CPU limit** headroom: JSON/XML parsing operates strictly on compact endpoints (`status.json` + `incidents/unresolved.json` under `~21 KB` each instead of `summary.json` up to `330 KB`; Google Atom feeds `~8–37 KB` instead of `270–290 KB` `incidents.json`; Stripe `/current` `~200 B`), keeping typical tick CPU time `< 3–5 ms`.

---

## 5. 6-Minute Sharded Poll Cycle

```mermaid
sequenceDiagram
    autonumber
    participant Cron as "Cron (*/2 * * * *)"
    participant Poller as "eyeeh-poller"
    participant D1 as "D1 (eyeeh-db)"
    participant Feeds as "Shard k Feeds (max 4 concurrent)"
    participant Parse as "Quarantine Parser & Sanitizer"
    participant R2 as "R2 (eyeeh-snapshots)"

    Cron->>Poller: scheduled(scheduledTime)
    Poller->>Poller: shard = floor(scheduledTime / 120000) % 3
    Poller->>D1: Read quota_ledger(today), shard service_state(11), artifact_digests(39)
    alt Daily quota_ledger at circuit-breaker ceiling (>=95%)
        Poller->>Poller: Log degraded_quota_freeze & exit (0 writes, stale R2 continues serving)
    else Budget available
        loop Batches of <= 4 concurrent (polled services with backoff_until_ms <= now)
            Poller->>Feeds: GET (If-None-Match / If-Modified-Since, redirect: manual, 4s timeout)
            alt HTTP 304 Not Modified
                Feeds-->>Poller: 304 (await res.body?.cancel())
            else HTTP 429 Too Many Requests
                Feeds-->>Poller: 429 + Retry-After (await res.body?.cancel())
                Poller->>Poller: Schedule backoff 6m -> 18m -> 60m
            else HTTP 200 OK (<= 512 KB stream)
                Feeds-->>Poller: JSON / Atom / RSS payload
                Poller->>Parse: Strip HTML, cap lengths, validate https:// allowed_hosts
            else Network error / 5xx / >512 KB / bad redirect
                Feeds-->>Poller: Error (cancel body if present)
                Poller->>Poller: Increment consecutive_failures, backoff, keep prior valid status until threshold
            end
        end
        Poller->>D1: db.batch() <= 50 stmts (service_state, rollups, incidents, transitions)
        Poller->>Poller: Compute candidate SHA-256 digests vs artifact_digests
        loop Only changed / cadence-due artifacts
            Poller->>R2: put(key, body, { httpMetadata: contentType + RFC 9111 cacheControl })
            Poller->>D1: Update artifact_digests row
        end
        Poller->>D1: Reconcile actual meta.rows_read & meta.rows_written into quota_ledger
    end
```

---

## 6. Per-Adapter Ingestion State Machines & Backoff Policy

### 6.1 Upstream Fetch Lifecycle & Backoff State Machine

```mermaid
stateDiagram-v2
    [*] --> CheckBackoff
    CheckBackoff --> LinkOnlyPass: "adapter == official_link_only"
    CheckBackoff --> SkippedBackoff: "backoff_until_ms > now"
    CheckBackoff --> ConditionalFetch: "Due for poll"
    ConditionalFetch --> FollowOneRedirect: "301/302/307/308 & hop==0 & https:443 allowlisted"
    ConditionalFetch --> ErrorBackoff: "Redirect disallowed / hop>1 / timeout / 5xx / >512KB"
    FollowOneRedirect --> ConditionalFetch: "Retry once (hop=1)"
    ConditionalFetch --> NotModified304: "HTTP 304"
    ConditionalFetch --> RateLimited429: "HTTP 429"
    ConditionalFetch --> ParseAndSanitize: "HTTP 200"
    ParseAndSanitize --> HealthyState: "Schema & XML OK"
    ParseAndSanitize --> ErrorBackoff: "Malformed JSON / DTD / XML error"
    RateLimited429 --> BackoffWait: "max(Retry-After, 6m -> 18m -> 60m)"
    ErrorBackoff --> BackoffWait: "6m -> 18m -> 60m (unknown after >=3 consecutive)"
    LinkOnlyPass --> [*]
    SkippedBackoff --> [*]
    NotModified304 --> [*]
    HealthyState --> [*]
    BackoffWait --> [*]
```

### 6.2 Adapter Contract Matrix (`schema_version: 2`)

| Adapter | Count | Services | Endpoints Fetched | Parsing & State Rules | Conditional GET |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **`statuspage_v2`** | `14` | `github`, `atlassian`, `cisco-duo`, `ring`, `moneris`, `xero`, `1password`, `ubiquiti`, `cisco-meraki`, `square`, `cloudflare`, `zoom`, `clover`, `intuit-quickbooks` | `status.json` + `incidents/unresolved.json` (`2` fetches); **`square` uses `status.json` only** (`incidents/unresolved.json` returns `404`) | Reconciles `status.indicator` with max unresolved incident `impact`. Never fetches `summary.json` (up to `330 KB`). If `status.json` returns `200`/`304` and `incidents/unresolved.json` fails, retains prior active incidents for one cycle before logging warning. | `ETag` / `Last-Modified` tracked separately per URL (`feed_url` hash stored in `service_state`). |
| **`rss_atom`** | `4` | `microsoft-azure`, `google-cloud`, `aws`, `google-workspace` | Single official Atom/RSS URL (`1` fetch) | **Linear non-DTD XML token parser** (`src/xml-tokens.ts`): rejects `<!DOCTYPE` and `<!ENTITY` immediately (zero XXE/entity-expansion risk), zero nested catastrophic regexes, hard cap **`<= 20` entries** per feed, `<= 512 KB` streaming body. Applies `region_filters` (`Canada Central`, `Canada East`, `Americas`; `northamerica-northeast1/2`; `ca-central-1`, `ca-west-1`) to separate Canadian vs. non-Canadian events. | `If-None-Match` + `If-Modified-Since`; `304` cancels body with zero XML parsing. |
| **`custom_json`** | `2` | `slack` (`slack-status.com/api/v2.0.0/current`), `stripe` (`status.stripe.com/current`) | Single official JSON URL (`1` fetch) | Strict per-vendor schema validator checking expected types and fixed enums before extracting title/summary/timestamp; strips HTML, caps `title <= 160` and `summary <= 400`, validates incident URLs against `allowed_hosts`. | `If-None-Match` + `If-Modified-Since` when emitted by vendor. |
| **`official_link_only`** | `13` | `microsoft-365`, `okta`, `synology`, `shopify`, `interac`, `wagepoint`, `dayforce`, `rogers`, `bell`, `telus`, `canada-post`, `purolator`, `cra` | **None (`0` fetches)** | Zero-probe passthrough (`E10`): never opens an outbound socket, emits canonical status `link_only`, never enters `unknown` or outage counts, and never triggers vendor WAF blocks or synthetic outages. | N/A |

### 6.3 Outbound Quarantine & Exponential Backoff Rules (`E6`)

- **Fixed Request Profile:** `User-Agent: EyeEh-StatusMonitor/1.0 (+https://eyeeh.titanhold.ca)`, `Accept: application/json, application/atom+xml, application/rss+xml, application/xml;q=0.9`, zero cookies, zero `Authorization` headers.
- **Redirect Guard:** `redirect: "manual"`. Only `301`, `302`, `303`, `307`, `308` with `hop === 0` are considered; the `Location` target must parse as `https:`, port `443` (default), non-IP literal (no RFC 1918, loopback, link-local, or ULA), and hostname strictly inside the service's `allowed_hosts`. Second redirects abort as an error.
- **Backoff Ladder (`429`, `5xx`, timeout, malformed payload, or disallowed redirect):**
  - `consecutive_failures = 1`: `6 min` (`360,000 ms`) — skips `1` full cycle
  - `consecutive_failures = 2`: `18 min` (`1,080,000 ms`) — skips `3` full cycles
  - `consecutive_failures >= 3`: `60 min` (`3,600,000 ms`) — skips `10` full cycles; transitions service status to **`unknown`** (never `major_outage`) so operators know feed polling failed without crying wolf on vendor uptime.
- **`Retry-After` Parsing:** Accepts both integer delta-seconds (`0..86400`) and RFC 9110 HTTP-date; clamps effective sleep to `min(86_400_000, max(retryAfterMs, backoffMs))`.
- **Non-Outage `401`/`403`/`404`:** Treated as a feed configuration / bot-policy fault (`unknown` after threshold, logged for review), **never** escalated into `partial_outage` or `major_outage` (`E10`).

---

## 7. D1 SQLite Coalesced Storage & Authoritative `quota_ledger`

`migrations/d1/0001_init.sql` creates **7 coalesced tables** and **5 secondary indexes** with zero raw per-poll history rows (`E5`):

| Table | Primary Key | Secondary Indexes | Bounded Steady-State Row Count | Retention |
| :--- | :--- | :--- | :--- | :--- |
| `service_state` | `(slug)` | None (`0`) | `33` rows (`20` polled + `13` `link_only`) | Live overwrite |
| `incidents` | `(incident_id)` | `idx_incidents_slug_updated`, `idx_incidents_active` (`2`) | `~50–500` rows | Resolved `> 90` days pruned |
| `state_transitions` | `(id AUTOINCREMENT)` | `idx_transitions_slug_time` (`1`) | `~300–1,500` rows | `> 90` days pruned |
| `hourly_rollups` | `(slug, hour_bucket_ms)` | `idx_hourly_bucket` (`1`) | `20 × 24 × 30` = `14,400` rows max (`30d`) | `> 30` days pruned |
| `daily_rollups` | `(slug, utc_day)` | `idx_daily_day` (`1`) | `20 × 95` = `1,900` rows max (`95d`) | `> 95` days pruned |
| `artifact_digests` | `(artifact_key)` | None (`0`) | `39` rows | Live overwrite |
| `quota_ledger` | `(utc_day)` | None (`0`) | `<= 90` rows | `> 90` days pruned |

### 7.1 Coalesced `db.batch()` Query Patterns (`<= 50` Statements per Batch)

Every shard tick executes at most `1` write batch of **`<= 50` parameterized statements** (typical Shard `1` peak: `8` `service_state` + `8` `hourly_rollups` + `<= 10` `incidents` + `<= 8` `state_transitions` = `<= 34` statements; overflow splits into chunks of `<= 50`). **`daily_rollups` runs on a once-per-hour idempotent overwrite schedule (default)** rather than inline on every `6m` tick, cutting steady-state writes by `~4,320/day`.

```sql
-- 1) service_state coalesced upsert (no secondary index -> 1 row written per upsert)
INSERT INTO service_state (
  slug, shard, status, status_detail, region_summary_json,
  etag, last_modified, content_sha256,
  last_checked_at_ms, last_changed_at_ms,
  consecutive_failures, backoff_until_ms
) VALUES (?1, ?2, ?3, ?4, ?5, ?6, ?7, ?8, ?9, ?10, ?11, ?12)
ON CONFLICT(slug) DO UPDATE SET
  status = excluded.status,
  status_detail = excluded.status_detail,
  region_summary_json = excluded.region_summary_json,
  etag = excluded.etag,
  last_modified = excluded.last_modified,
  content_sha256 = excluded.content_sha256,
  last_checked_at_ms = excluded.last_checked_at_ms,
  last_changed_at_ms = CASE
    WHEN service_state.status <> excluded.status THEN excluded.last_changed_at_ms
    ELSE service_state.last_changed_at_ms
  END,
  consecutive_failures = excluded.consecutive_failures,
  backoff_until_ms = excluded.backoff_until_ms;

-- 2) hourly_rollups atomic counter increment + worst-status precedence
--    Precedence: operational(0) < maintenance(1) < unknown(2) < degraded(3) < partial_outage(4) < major_outage(5)
INSERT INTO hourly_rollups (
  slug, hour_bucket_ms, checks_total,
  checks_operational, checks_degraded, checks_outage,
  checks_maintenance, checks_unknown, worst_status
) VALUES (?1, ?2, 1, ?3, ?4, ?5, ?6, ?7, ?8)
ON CONFLICT(slug, hour_bucket_ms) DO UPDATE SET
  checks_total = checks_total + 1,
  checks_operational = checks_operational + excluded.checks_operational,
  checks_degraded = checks_degraded + excluded.checks_degraded,
  checks_outage = checks_outage + excluded.checks_outage,
  checks_maintenance = checks_maintenance + excluded.checks_maintenance,
  checks_unknown = checks_unknown + excluded.checks_unknown,
  worst_status = CASE
    WHEN (CASE excluded.worst_status
            WHEN 'major_outage' THEN 5 WHEN 'partial_outage' THEN 4
            WHEN 'degraded' THEN 3 WHEN 'unknown' THEN 2
            WHEN 'maintenance' THEN 1 ELSE 0 END)
       > (CASE hourly_rollups.worst_status
            WHEN 'major_outage' THEN 5 WHEN 'partial_outage' THEN 4
            WHEN 'degraded' THEN 3 WHEN 'unknown' THEN 2
            WHEN 'maintenance' THEN 1 ELSE 0 END)
    THEN excluded.worst_status
    ELSE hourly_rollups.worst_status
  END;

-- 3) daily_rollups hourly idempotent overwrite (DEFAULT — runs once per UTC hour on Shard 0 at :02)
--    Recomputes full-day totals from hourly_rollups and overwrites (= excluded.*), NEVER adds,
--    so cron retries or duplicate runs can NEVER double-count.
INSERT INTO daily_rollups (
  slug, utc_day, checks_total,
  checks_operational, checks_degraded, checks_outage,
  checks_maintenance, checks_unknown, worst_status
)
SELECT
  slug,
  ?1 AS utc_day,
  SUM(checks_total),
  SUM(checks_operational),
  SUM(checks_degraded),
  SUM(checks_outage),
  SUM(checks_maintenance),
  SUM(checks_unknown),
  CASE MAX(CASE worst_status
      WHEN 'major_outage' THEN 5 WHEN 'partial_outage' THEN 4
      WHEN 'degraded' THEN 3 WHEN 'unknown' THEN 2
      WHEN 'maintenance' THEN 1 ELSE 0 END)
    WHEN 5 THEN 'major_outage' WHEN 4 THEN 'partial_outage'
    WHEN 3 THEN 'degraded' WHEN 2 THEN 'unknown'
    WHEN 1 THEN 'maintenance' ELSE 'operational'
  END
FROM hourly_rollups
WHERE hour_bucket_ms >= ?2 AND hour_bucket_ms < ?3 -- [utcDayStartMs, utcDayEndMs)
GROUP BY slug
ON CONFLICT(slug, utc_day) DO UPDATE SET
  checks_total = excluded.checks_total,
  checks_operational = excluded.checks_operational,
  checks_degraded = excluded.checks_degraded,
  checks_outage = excluded.checks_outage,
  checks_maintenance = excluded.checks_maintenance,
  checks_unknown = excluded.checks_unknown,
  worst_status = excluded.worst_status;

-- 4) incidents idempotent upsert (never INSERT OR REPLACE; avoids implicit delete+reinsert overhead)
INSERT INTO incidents (
  incident_id, slug, vendor_incident_id, title, summary,
  impact, status, vendor_url, regions_json,
  started_at_ms, updated_at_ms, resolved_at_ms
) VALUES (?1, ?2, ?3, ?4, ?5, ?6, ?7, ?8, ?9, ?10, ?11, ?12)
ON CONFLICT(incident_id) DO UPDATE SET
  title = excluded.title,
  summary = excluded.summary,
  impact = excluded.impact,
  status = excluded.status,
  vendor_url = excluded.vendor_url,
  regions_json = excluded.regions_json,
  updated_at_ms = excluded.updated_at_ms,
  resolved_at_ms = excluded.resolved_at_ms
WHERE incidents.updated_at_ms < excluded.updated_at_ms
   OR incidents.status <> excluded.status
   OR incidents.resolved_at_ms IS NOT excluded.resolved_at_ms;

-- 5) state_transitions inserted strictly when from_status <> to_status
INSERT INTO state_transitions (slug, from_status, to_status, observed_at_ms, incident_id)
SELECT ?1, ?2, ?3, ?4, ?5
WHERE ?2 <> ?3;
```

### 7.2 90-Day Retention Pruning (Multi-Tick Drain, Zero Leak)

`hourly_rollups` accumulates `20 × 24 = 480` rows/day, so a single `DELETE ... LIMIT 250` once per day would leak `+230` rows/day forever (`+83,950` rows/year). Starting on the first tick after `00:00 UTC` (when `quota_ledger.d1_writes <= 20,000`), run one bounded `LIMIT 250` batch per tick **across consecutive ticks until `meta.changes < 250`** for each table. In steady state, `480` expired `hourly_rollups` rows drain completely in **`2` consecutive ticks** (`250` + `230` = `480`, `~960` writes/day incl. `idx_hourly_bucket`), while any multi-day post-freeze backlog drains safely without tripping the `25,000` daily write ceiling:

```sql
DELETE FROM hourly_rollups
WHERE rowid IN (
  SELECT rowid FROM hourly_rollups WHERE hour_bucket_ms < ?1 LIMIT 250 -- cutoff: now - 30d
);

DELETE FROM daily_rollups
WHERE rowid IN (
  SELECT rowid FROM daily_rollups WHERE utc_day < ?2 LIMIT 250 -- cutoff: today - 95d (YYYY-MM-DD)
);

DELETE FROM state_transitions
WHERE id IN (
  SELECT id FROM state_transitions WHERE observed_at_ms < ?3 LIMIT 250 -- cutoff: now - 90d
);

DELETE FROM incidents
WHERE incident_id IN (
  SELECT incident_id FROM incidents
  WHERE resolved_at_ms IS NOT NULL AND resolved_at_ms < ?3
  LIMIT 250 -- cutoff: now - 90d
);

DELETE FROM quota_ledger WHERE utc_day < ?4; -- cutoff: today - 90d
```

### 7.3 Authoritative `quota_ledger` Pre-Check & Post-Call Accounting SQL

`0001_init.sql` enforces hard SQLite `CHECK` constraints matching `E5`: `d1_reads <= 500000`, `d1_writes <= 25000`, and `r2_class_a <= 5000`. Every tick runs a **fail-closed pre-reservation** before outbound/R2 mutations and a **post-call reconciliation** using Cloudflare D1's real `result.meta.rows_read` and `result.meta.rows_written`:

```sql
-- Step A: Pre-check & reserve worst-case tick headroom (fail closed if meta.changes === 0)
INSERT INTO quota_ledger (utc_day, d1_reads, d1_writes, r2_class_a, cron_runs, updated_at_ms)
VALUES (?1, ?2, ?3, ?4, 1, ?5)
ON CONFLICT(utc_day) DO UPDATE SET
  d1_reads   = d1_reads   + ?2,
  d1_writes  = d1_writes  + ?3,
  r2_class_a = r2_class_a + ?4,
  cron_runs  = cron_runs  + 1,
  updated_at_ms = ?5
WHERE d1_reads   + ?2 <= 500000
  AND d1_writes  + ?3 <= 25000
  AND r2_class_a + ?4 <= 5000;

-- Step B: Post-call reconciliation (refund unused reserve or add exact delta from meta.rows_read/rows_written)
--   actualRowsRead    MUST include Step A's pre-check read (+1) + all tick queries
--   actualRowsWritten MUST include Step A's own rows_written (+1) + Step B's own write (+1) = 1,440/day self-accounted
--   deltaReads  = actualRowsRead    - reservedReads   (clamped so column >= 0 and <= 500000)
--   deltaWrites = actualRowsWritten - reservedWrites  (clamped so column >= 0 and <= 25000)
--   deltaR2A    = actualR2Puts      - reservedR2Puts  (clamped so column >= 0 and <= 5000)
UPDATE quota_ledger
SET d1_reads   = MIN(500000, MAX(0, d1_reads   + ?2)),
    d1_writes  = MIN(25000,  MAX(0, d1_writes  + ?3)),
    r2_class_a = MIN(5000,   MAX(0, r2_class_a + ?4)),
    updated_at_ms = ?5
WHERE utc_day = ?1;
```

> [!WARNING]
> **Mandatory TypeScript Guard:** Conditional `INSERT ... ON CONFLICT(utc_day) DO UPDATE ... WHERE ...` **does not throw** when the `WHERE` guard rejects an over-quota reservation — it silently modifies `0` rows. `src/d1-ledger.ts` **must** check `Number(res.meta?.rows_written ?? res.meta?.changes ?? 0) > 0`; if `0`, immediately abort D1/R2 mutations for that tick and log `{"event":"quota_breaker_tripped"}`. Never pass unbounded `actual` increments directly without clamping inside SQL so a single overage measurement logs a fault instead of silently skipping reconciliation via `CHECK` failure.

| Utilization Band | `d1_writes` (`25,000`) | `d1_reads` (`500,000`) | `r2_class_a` (`5,000`) | Poller Action |
| :--- | :--- | :--- | :--- | :--- |
| **Normal** (`< 80%`) | `< 20,000` | `< 400,000` | `< 4,000` | Full polling, rollups, delta R2 publishes, daily pruning |
| **Throttle** (`80%–95%`) | `20,000–23,750` | `400,000–475,000` | `4,000–4,750` | Pause retention pruning and `history-90d.json` rebuilds; publish only `status.json`, `incidents.json`, and status-changed badges |
| **Freeze** (`>= 95%` or rejected) | `>= 23,750` | `>= 475,000` | `>= 4,750` | Abort writes cleanly; existing R2 snapshots keep serving via `stale-if-error=86400`; dashboard displays `> 15m` stale banner |

---

## 8. SHA-256 Delta-Gated R2 Publish Cadence Matrix

All `39` objects in `eyeeh-snapshots` are tracked in D1 `artifact_digests` (`39` rows read in one query per tick; **zero `R2.list()` calls**). `put()` executes **only** when the candidate payload's SHA-256 differs from `artifact_digests.content_sha256` *and* its minimum cadence gate allows (except immediate escalation on status transitions).

| R2 Object Key | Count | Publish Trigger & Cadence | `Content-Type` | RFC 9111 `Cache-Control` | Target Size | Steady Puts/Day | Storm Puts/Day |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `/v1/status.json` | `1` | Semantic delta **or** every `6m` cycle (`240/day` heartbeat for `< 15m` freshness) | `application/json; charset=utf-8` | `public, max-age=60, stale-while-revalidate=300, stale-if-error=86400` | `~12–28 KB` | `240` | `240`–`480` |
| `/v1/incidents.json` | `1` | SHA-256 delta only (recomputed each `6m` cycle or on transition) | `application/json; charset=utf-8` | `public, max-age=300, stale-while-revalidate=900, stale-if-error=86400` | `~1–45 KB` | `~5` | `240` |
| `/feed.xml` | `1` | SHA-256 delta only (recomputed on incident change) | `application/atom+xml; charset=utf-8` | `public, max-age=60, stale-while-revalidate=300, stale-if-error=86400` | `~1–35 KB` | `~5` | `240` |
| `/v1/history-24h.json` | `1` | Every `15m` (`96/day`) **or** on status transition delta | `application/json; charset=utf-8` | `public, max-age=300, stale-while-revalidate=900, stale-if-error=86400` | `~18–35 KB` | `96` | `96`–`150` |
| `/v1/history-90d.json` | `1` | Every `60m` (`24/day`) **or** UTC day rollover (`00:00 UTC`) | `application/json; charset=utf-8` | `public, max-age=300, stale-while-revalidate=900, stale-if-error=86400` | `~45–90 KB` | `24` | `24` |
| `/v1/catalog.json` | `1` | Strictly on `schema_version` / config SHA-256 change | `application/json; charset=utf-8` | `public, max-age=300, stale-while-revalidate=900, stale-if-error=86400` | `~14 KB` | `~0` | `0` |
| `/badges/<slug>.svg` | `33` | **Strictly on canonical status enum transition** (no timestamp inside SVG!) | `image/svg+xml; charset=utf-8` | `public, max-age=300, stale-while-revalidate=900, stale-if-error=86400` | `~0.9 KB` each | `~2` | `~200` |
| **Total** | **`39`** | Zero `R2.list()` · Digest check via D1 | — | Zero `s-maxage` anywhere | `< 0.3 MB` total | **`~372/day`** | **`~1,040–1,334/day`** |

**Publish Ordering Within a Tick:** Write `/v1/incidents.json`, `/feed.xml`, and changed `/badges/<slug>.svg` **before** `/v1/status.json`. Because `/v1/status.json` is also self-contained (embedding active incidents and summary stats; see [UI & Data Contracts](UI-and-Data-Contracts)), readers never observe dangling incident references during CDN TTL skew.

---

## 9. RFC 9111 `Cache-Control` & Edge TTL Design (`E4`)

Three edge directives work together to achieve fast freshness, resilient stale serving, and bounded R2 Class B reads:

1. **Query-String Stripping (`http_request_transform`):** Strips all query parameters on `eyeeh-data.titanhold.ca` before cache lookup so `?bust=1`, `?_=timestamp`, and cache-busting floods collapse onto the exact `39` canonical cache keys.
2. **Cache Rule (`http_request_cache_settings`):** Enables `cache: true`, **Ignore Query String**, and **`edge_ttl.mode: "respect_origin"`**.
   - **Why `respect_origin` and never `override_origin`:** On Cloudflare Free plans, `override_origin` enforces a **2-hour minimum Edge TTL floor** for cache-status overrides. A 2-hour floor would delay outage visibility by `120` minutes on a status monitor. `respect_origin` honors origin `max-age=60` and `max-age=300` exactly.
3. **Zero `s-maxage` Alongside `stale-while-revalidate` (RFC 9111 §4.2.4):**
   - Per **RFC 9111**, `s-maxage` applies specifically to shared caches and **implies `proxy-revalidate` semantics**: once `s-maxage` expires, a shared cache (Cloudflare's edge) **must not** serve a stale response without first completing synchronous origin revalidation.
   - Pairing `s-maxage` with `stale-while-revalidate` therefore causes Cloudflare's edge to **suppress asynchronous `stale-while-revalidate` (`UPDATING`)** and fall back to blocking `EXPIRED` misses on R2.
   - EyeEh omits `s-maxage` completely and pairs `max-age` directly with `stale-while-revalidate` and `stale-if-error`:
     - **Short-TTL live tier** (`/v1/status.json`, `/feed.xml`): `public, max-age=60, stale-while-revalidate=300, stale-if-error=86400`
     - **Medium-TTL tier** (`/v1/history-24h.json`, `/v1/history-90d.json`, `/v1/incidents.json`, `/v1/catalog.json`, `/badges/*.svg`): `public, max-age=300, stale-while-revalidate=900, stale-if-error=86400`

---

## 10. Quantitative Free-Tier Budget Math (Three Scenarios)

### 10.1 Account-Wide Free-Tier Ceilings & EyeEh Guardrails

| Resource | Cloudflare Free Limit | Existing Usage | EyeEh Ceiling (`E2`–`E5`) | Overage Price (If Exceeded) |
| :--- | :--- | :--- | :--- | :--- |
| Cron Triggers | `5` / account | `3` (`titanhold-intel`) | `1` (`4/5` total) | N/A (hard cap) |
| Worker Invocations | `100,000/day` | Shared | `720/day` (`0` on reads) | N/A (Free cap) |
| Cloudflare Workflows | `3,000 steps/day` | Shared | `0` (rejected) | N/A (Free cap) |
| D1 Rows Written | `100,000/day` | Shared | `<= 25,000/day` (`quota_ledger`) | N/A (Free cap) |
| D1 Rows Read | `5,000,000/day` | Shared | `<= 500,000/day` (`quota_ledger`) | N/A (Free cap) |
| R2 Storage | `10 GB-month` | Shared | `< 0.001 GB` (`< 1 MB`) | `\$0.015/GB-month` |
| R2 Class A (`put`/`list`) | `1,000,000/month` | Shared | `<= 5,000/day` (`<= 150k/month`) | `\$4.50/million` |
| R2 Class B (`get`/`head`) | `10,000,000/month` | Shared | `< 1.25M/month` (realistic STC) | `\$0.36/million` |
| R2 Egress | **Unlimited (`\$0`)** | Shared | `\$0` | `\$0` |
| Billing Backstop | — | — | **`\$1` Cloudflare account budget alert** | Early warning |

### 10.2 Scenario Comparison Table (Daily / 30-Day Monthly Basis)

Assumptions: `20` polled services (`4,800` polls/day across `720` ticks; `13` `official_link_only` services = `0` polls). **`daily_rollups` uses hourly closed-day idempotent overwrite aggregation by default** (`500` writes/day vs. `4,820` inline). Secondary index and `AUTOINCREMENT` write overhead are counted explicitly: `service_state` (`1` row/upsert), `hourly_rollups` (`1` row + `480` new-hour `idx_hourly_bucket` inserts/day), `incidents` (`3` writes incl. `2` secondary indexes), `state_transitions` (`3` writes incl. `idx_transitions_slug_time` + `sqlite_sequence`), `quota_ledger` (`Step A + Step B` = `1,440`/day self-accounted), and daily retention pruning (`~1,000` writes/day for `480` `hourly_rollups` rows + index + minor tables). **`bars_24h` and `uptime_24h_pct` in `/v1/status.json` reuse the shared `15m` (`96/day`) `480`-row `hourly_rollups` scan** (updating only the active hour in memory on intermediate `6m` ticks).

| Metric | Scenario A: Steady State (`50k` visits/mo, `~85%` `304`/unchanged) | Scenario B: Multi-Vendor Outage (`500k` visits/mo, `10+` flapping `24h`) | Scenario C: `100M`-Request DDoS (`30d`: `50M` random paths, `30M` `?bust=`, `20M` valid) |
| :--- | :--- | :--- | :--- |
| **Worker Invocations (Public Reads)** | **`0`** | **`0`** | **`0`** |
| **Worker Invocations (Cron)** | `720/day` (`21,600/mo`) | `720/day` (`21,600/mo`) | `720/day` (`21,600/mo`) |
| **Outbound Vendor Fetches** | `7,920/day` (`33 × 240` cycles) | `~5,000–7,920/day` (some `429` backoff) | `7,920/day` (isolated from DDoS) |
| **D1 `rows_written` / Day** | **`~13,437`** (`18,217` conservative `2x` idx bound): `service_state` `4,800` + `hourly` `5,280` + `daily` `500` + `ledger` `1,440` + `digests` `372` + `incidents` `30` + `transitions` `15` + `pruning` `1,000` | **`~16,454`** (`21,234` conservative `2x` idx bound): adds `digests` `+962` (`1,334` total) + `incidents` `1,500` + `transitions` `600`; circuit breaker caps at `25,000` | **`~13,437`** (`18,217` conservative `2x` idx bound; reads never touch D1) |
| **D1 `rows_read` / Day** | **`~152,200`** (`40.3k` tick reads + `10.1k` PK upsert reads + `46.1k` shared `15m` 24h scans + `11.5k` hourly day-rollup scans + `43.2k` 90d scans + `1.0k` prune) | **`~198,000–245,000`** (adds larger active incidents `+32.4k`, extra capped 24h rebuilds `+11.5k`, upsert reads; well below `400k` throttle) | **`~152,200`** (reads never touch D1) |
| **R2 Class A (`put`) / Month** | `~11,160/mo` (`~372/day` = `1.1%` of `1M`) | `~31,200–40,020/mo` (`~1,040–1,334/day` = `3.1%–4.0%` of `1M`; capped `<= 5,000/day`) | `~11,160/mo` (reads never trigger `put()`) |
| **R2 Class B (`get`) / Month** | `~100,000–350,000/mo` (`1.0%–3.5%` of `10M`) | `~450,000–900,000/mo` (`4.5%–9.0%` of `10M`) | **`<= 1,218,240/mo` (`< 1.25M`, `12.2%` of `10M`)** under `3` regional Smart Tiered Cache hubs |
| **R2 Storage & Egress** | `< 1 MB` · `\$0` egress | `< 1 MB` · `\$0` egress | `< 1 MB` · `\$0` egress |
| **Estimated Monthly Cost** | **`\$0.00/month`** | **`\$0.00/month`** | **`\$0.00/month`** |

> [!TIP]
> **Why Sharing the `15m` `hourly_rollups` Scan Matters:** Naively re-scanning all `480` `hourly_rollups` rows on every `6m` `/v1/status.json` publish would add `+115,200` reads/day in steady state (`~267k/day`) and `+230,400` during a `480`-publish storm (`~428k–475k/day`), tripping the `400k` throttle and `475k` freeze bands. Reusing the `15m` `history-24h.json` scan (capped at `<= 120` scans/day even during storms) keeps Scenario B comfortably below `250k/day` (`50%` of EyeEh's `500k` cap).

### 10.3 Scenario C (`100M`-Request DDoS) Proof Math

1. **`50,000,000` random-path / non-`GET`/`HEAD` requests** (`/<random>`, `POST /v1/status.json`):
   - Blocked by **`ceh_waf_1`** at WAF Phase 1 -> **`0` R2 Class B reads**, **`0` Worker invocations**.
2. **`30,000,000` valid-path query-string floods** (`/v1/status.json?bust=999999`):
   - Query strings stripped by `http_request_transform` and ignored by Cache Rule -> collapse onto the same `39` canonical cache keys (`0` cache fragmentation).
3. **`20,000,000` valid-path clean requests + `30,000,000` collapsed `?bust=` requests (`50M` total valid hits):**
   - Absorbed at Cloudflare edge PoPs; only expired TTL windows reaching Smart Tiered Cache upper-tier hubs generate R2 Class B `get` operations.
   - Over `30` days (`43,200` `60s`-TTL windows; `8,640` `300s`-TTL windows) across `3` North American upper-tier Smart Tiered Cache hubs:
     - Short-TTL (`2` objects: `/v1/status.json`, `/feed.xml`): `2 × 43,200 × 3 = 259,200` Class B max
     - Medium-TTL (`37` objects: `4` JSON + `33` SVG badges): `37 × 8,640 × 3 = 959,040` Class B max
     - **Combined theoretical ceiling (`3` hubs, every object hot 24/7): `1,218,240` (`< 1.25M` of `10M` Free Tier = `\$0.00`)**.
   - **Global Botnet Sensitivity Note:** If distributed attack traffic simultaneously kept *all 39 objects* warm across `6` global upper-tier hubs continuously for `30` straight days, Class B would reach `~2,436,480/month` (`24.4%` of `10M` -> still **`\$0.00`**).
   - **Unprotected Baseline Comparison:** Without `ceh_waf_1` + Smart Tiered Cache, `100M` misses against R2 would exceed the `10M` Free tier by `90M` reads (`90 × \$0.36 = \$32.40/month`). With `ceh_waf_1` + Smart Tiered Cache + the **`\$1` Cloudflare account budget alert** (`\$1 ≈ 2.78M` overage Class B reads above `10M`), blast radius is strictly bounded.

---

## 11. Observability, Alerting & Degraded-Mode Behavior

- **Structured Worker Logs:** `cloudflare.config.ts` and `wrangler.jsonc` enable `observability: { enabled: true, headSamplingRate: 1 }` and `traces: { enabled: true, headSamplingRate: 0.05 }`. Poller emits single-line JSON logs containing `event`, `shard`, `scheduledTime`, `polled`, `not_modified`, `backoffs`, `d1_rows_read`, `d1_rows_written`, `r2_puts`, and `quota_state` — **zero PII, zero tokens, zero raw upstream response bodies**.
- **Failure Isolation:**
  - Single vendor outage/timeout -> only that vendor backs off (`6m -> 18m -> 60m`); remaining `10` services in the shard finish normally.
  - D1 `quota_ledger` ceiling hit -> poller halts writes cleanly; `eyeeh-data.titanhold.ca` serves the last valid snapshots indefinitely via `stale-if-error=86400`; dashboard renders the `> 15m` stale-data banner.
  - Shared-account safety -> `titanhold-intel` and `titanhold-agent-intake` retain `>= 75%` D1 write headroom (`75,000+/day`), `>= 90%` D1 read headroom (`4,500,000+/day`), and `> 99%` Worker invocation headroom.
- **Public Contact & Security:** Security advisories via `security@titanhold.ca` or `+1 (437) 332-1211` (Telegram `TitanHoldCA` / Signal).
