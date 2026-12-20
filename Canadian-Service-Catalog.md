# Canadian Service Catalog (`schema_version: 2`)

EyeEh monitors **33 essential web services** relied on by Canadian small and mid-sized businesses (SMBs) across **6 operational categories**, partitioned deterministically across **3 shards** (`11` services per shard, `6`-minute full polling cycle on `*/2 * * * *`). Every machine-readable entry points strictly to an official vendor-operated status endpoint on HTTPS port 443 (`E6`, `E10`); every service without a clean public feed is classified honestly as `official_link_only` and is **never** probed.

> **Catalog Source of Truth:** [`config/services.json`](https://github.com/TitanHold/EyeEh/blob/main/config/services.json) (`schema_version: 2`, `poll_cron: "*/2 * * * *"`, `shard_count: 3`).
> **39-Path Edge Allowlist (`E4`):** `6` published artifacts (`/v1/status.json`, `/v1/history-24h.json`, `/v1/history-90d.json`, `/v1/incidents.json`, `/v1/catalog.json`, `/feed.xml`) plus `33` vendor SVG badges (`/badges/<slug>.svg`).
> **Wave 1 Live Verification:** `33 / 33` polled `feed_url` and `incidents_url` endpoints returned HTTP `200` with `0` redirects under `User-Agent: EyeEh-StatusMonitor/1.0 (+https://eyeeh.titanhold.ca)` (`133,537 B` total per full 6-minute cycle). All `33` entries now have `wave1_probe_required: false`.

---

## 1. `schema_version: 2` Design Rationale

The initial catalog draft used a legacy reachability-probe adapter for HTML portals alongside heavy full-history vendor JSON payloads (`incidents.json` and `summary.json`). Wave 1 empirical probing drove four structural upgrades in `schema_version: 2`:

1. **Smallest-Endpoint Polling (`E3`):** Replaced Statuspage `summary.json` (which reaches `195,922 B` on Cloudflare and up to ~330 KB on large component graphs) with `status.json` + `incidents/unresolved.json` (`153 B`–`20,319 B`). Replaced Google full-history `incidents.json` (`267,578 B`–`292,106 B`) with localized Atom feeds (`8,231 B`–`36,868 B`). This keeps parsing well inside the Cloudflare Workers Free `10 ms` CPU limit and `<= 512 KB` streaming read cap (`E6`).
2. **Honest `official_link_only` Classification (`E10`):** Retired the legacy reachability-probe adapter completely. Services without a documented, public, unauthenticated machine-readable feed have `feed_url: null` and `incidents_url: null`, are never fetched by `eyeeh-poller`, render as **"See official status page"**, and never generate synthetic outages from WAF challenges or `HEAD` rejections.
3. **Explicit `allowed_hosts` Quarantine (`E6`):** Every entry enumerates exact vendor-controlled hostnames allowed for `official_status_url`, `feed_url`, `incidents_url`, single-hop redirects (`redirect: "manual"`), and emitted incident hyperlinks. IP literals, RFC 1918 private ranges, link-local, and ULA addresses are rejected by both runtime fetch validation and `scripts/verify_repo.py`.
4. **Strict Subrequest & Shard Balance (`E3`):** Services are balanced `11 / 11 / 11` across Shards `0`, `1`, and `2`, keeping outbound HTTP fetches `<= 12` per cron tick (`<= 24` worst-case subrequests assuming 1 allowlisted redirect hop per fetch) and `<= 4` concurrent connections.

### Adapter Distribution

| Adapter | Services | Endpoints / Service | Total Fetches / Cycle | Role |
| :--- | :-: | :-: | :-: | :--- |
| `statuspage_v2` | `14` | `2` (`1` for Square) | `27` | Atlassian Statuspage v2 (`status.json` + `incidents/unresolved.json`; Square `status.json` only) |
| `rss_atom` | `4` | `1` | `4` | Official vendor RSS/Atom XML parsed by bounded linear non-DTD token parser (`<= 20` entries) |
| `custom_json` | `2` | `1` | `2` | Vendor-specific compact JSON (`slack-status.com` v2.0.0, `status.stripe.com/current`) |
| `official_link_only` | `13` | `0` | `0` | Zero-probe official portal link; never reported as an outage |
| **Total** | **`33`** | — | **`33`** | **Full refresh every `6` minutes (`3` ticks of `*/2 * * * *`)** |

---

## 2. Per-Shard 6-Minute Polling Schedule & Subrequest Budget (`E3`)

Every tick of `eyeeh-poller` selects `shard = Math.floor(event.scheduledTime / 120000) % 3` and fetches only that shard's active endpoints (`max 4` concurrent requests, `AbortSignal.timeout(4000)`, `redirect: "manual"`, mandatory `await res.body?.cancel()` on unused/non-`200`/oversized bodies).

```mermaid
flowchart LR
  C["Cron Trigger (*/2 * * * *)"] --> S0["Tick 0 (t+0m): Shard 0 — 11 services / 12 fetches"]
  S0 --> S1["Tick 1 (t+2m): Shard 1 — 11 services / 11 fetches"]
  S1 --> S2["Tick 2 (t+4m): Shard 2 — 11 services / 10 fetches"]
  S2 --> R["Full 33-service cycle complete (t+6m): 33 fetches / 133,537 B"]
  R --> S0
```

| Shard | Cron Offset | Services | Link-Only (`0` req) | Polled Services | External Fetches | Worst-Case Subrequests (`2x` Redirect) | Budget Cap | Verified Payload Total |
| :-: | :--- | :-: | :-: | :-: | :-: | :-: | :-: | :-: |
| **`0`** | `t + 0m` (`:00, :06, ...`) | `11` | `5` | `6` | **`12`** | **`24`** | `<= 24` | `22,416 B` (`~21.9 KiB`) |
| **`1`** | `t + 2m` (`:02, :08, ...`) | `11` | `3` | `8` | **`11`** | **`22`** | `<= 24` | `95,338 B` (`~93.1 KiB`) |
| **`2`** | `t + 4m` (`:04, :10, ...`) | `11` | `5` | `6` | **`10`** | **`20`** | `<= 24` | `15,783 B` (`~15.4 KiB`) |
| **Total** | **`6m` full cycle** | **`33`** | **`13`** | **`20`** | **`33`** | **`66`** | `<= 72` | **`133,537 B` (`~130.4 KiB`)** |

> **Headroom Note:** Shard 0 sits exactly at the `12`-fetch / `24`-subrequest ceiling because `6` Statuspage v2 services each consume `2` fetches (`status.json` + `incidents/unresolved.json`). Adding another polled service requires either moving an existing `statuspage_v2` entry to Shard 2 (which has `2` fetches of spare headroom) or increasing `shard_count`. Under normal `0`-redirect operation, every shard uses only `10`–`12` outbound subrequests against Cloudflare Workers Free's `50`-subrequest-per-invocation limit, leaving ample headroom for D1 and delta-gated R2 calls.

### Shard Membership Summary

- **Shard 0 (`12` fetches):** `github`, `atlassian`, `cisco-duo`, `ring`, `moneris`, `xero` (`statuspage_v2`, 2 each); `microsoft-365`, `shopify`, `wagepoint`, `rogers`, `canada-post` (`official_link_only`).
- **Shard 1 (`11` fetches):** `1password`, `ubiquiti`, `cisco-meraki` (`statuspage_v2`, 2 each); `square` (`statuspage_v2`, 1); `microsoft-azure`, `google-cloud`, `aws` (`rss_atom`, 1 each); `slack` (`custom_json`, 1); `interac`, `bell`, `purolator` (`official_link_only`).
- **Shard 2 (`10` fetches):** `cloudflare`, `zoom`, `clover`, `intuit-quickbooks` (`statuspage_v2`, 2 each); `google-workspace` (`rss_atom`, 1); `stripe` (`custom_json`, 1); `okta`, `synology`, `dayforce`, `telus`, `cra` (`official_link_only`).

---

## 3. Complete 33-Service Catalog Across 6 Canadian SMB Categories

All verified HTTP statuses and byte sizes below were measured read-only against live vendor endpoints with `User-Agent: EyeEh-StatusMonitor/1.0 (+https://eyeeh.titanhold.ca)` and `Accept-Encoding: identity`. Uncompressed payload sizes are shown so they align directly with EyeEh's `512 KB` streaming read cap (`E6`). For `official_link_only` rows, `Link Check` records the one-time Wave 1 HTTP spot-check of `official_status_url` (never polled in production); `+` indicates the HTML response exceeded our `256 KiB` spot-check read cap.

### 3.1 Productivity, Cloud & Identity (`13` services)

| # | Slug | Display Name | Shard | Adapter | Official Status URL | `feed_url` / `incidents_url` | Verified Status & Size | CA Region Filters |
| :-: | :--- | :--- | :-: | :--- | :--- | :--- | :--- | :--- |
| 1 | `microsoft-365` | Microsoft 365 | `0` | `official_link_only` | `https://status.cloud.microsoft/` | `null` / `null` | Link Check: `200` / `2,058 B` (`HEAD`=`401`) | — |
| 2 | `microsoft-azure` | Microsoft Azure | `1` | `rss_atom` | `https://azure.status.microsoft/en-us/status` | `https://rssfeed.azure.status.microsoft/en-us/status/feed/` / `null` | `200` / `577 B` (`text/xml`) | `Canada Central`, `Canada East`, `Americas` |
| 3 | `google-workspace` | Google Workspace | `2` | `rss_atom` | `https://www.google.com/appsstatus/dashboard/` | `https://www.google.com/appsstatus/dashboard/en/feed.atom` / `null` | `200` / `8,231 B` (`application/atom+xml`) | — |
| 4 | `google-cloud` | Google Cloud | `1` | `rss_atom` | `https://status.cloud.google.com/` | `https://status.cloud.google.com/en/feed.atom` / `null` | `200` / `36,868 B` (`application/atom+xml`) | `northamerica-northeast1`, `northamerica-northeast2` |
| 5 | `aws` | Amazon Web Services (AWS) | `1` | `rss_atom` | `https://health.aws.amazon.com/health/status` | `https://status.aws.amazon.com/rss/all.rss` / `null` | `200` / `56,406 B` (`application/rss+xml`) | `ca-central-1`, `ca-west-1` |
| 6 | `cloudflare` | Cloudflare | `2` | `statuspage_v2` | `https://www.cloudflarestatus.com/` | `https://www.cloudflarestatus.com/api/v2/status.json` / `.../incidents/unresolved.json` | `200` / `235 B` + `200` / `5,807 B` | `YYZ`, `YUL`, `YVR`, `YYC`, `YOW`, `YWG`, `YHZ` |
| 7 | `github` | GitHub | `0` | `statuspage_v2` | `https://www.githubstatus.com/` | `https://www.githubstatus.com/api/v2/status.json` / `.../incidents/unresolved.json` | `200` / `215 B` + `200` / `160 B` | — |
| 8 | `slack` | Slack | `1` | `custom_json` | `https://slack-status.com/` | `https://slack-status.com/api/v2.0.0/current` / `null` | `200` / `123 B` (`application/json`) | — |
| 9 | `zoom` | Zoom | `2` | `statuspage_v2` | `https://www.zoomstatus.com/` | `https://www.zoomstatus.com/api/v2/status.json` / `.../incidents/unresolved.json` | `200` / `228 B` + `200` / `173 B` | — |
| 10 | `atlassian` | Atlassian | `0` | `statuspage_v2` | `https://status.atlassian.com/` | `https://status.atlassian.com/api/v2/status.json` / `.../incidents/unresolved.json` | `200` / `218 B` + `200` / `163 B` | — |
| 11 | `1password` | 1Password | `1` | `statuspage_v2` | `https://status.1password.com/` | `https://status.1password.com/api/v2/status.json` / `.../incidents/unresolved.json` | `200` / `232 B` + `200` / `177 B` | `1password.ca`, `Canada` |
| 12 | `okta` | Okta | `2` | `official_link_only` | `https://status.okta.com/` | `null` / `null` | Link Check: `200` / `262,144 B+` | — |
| 13 | `cisco-duo` | Cisco Duo | `0` | `statuspage_v2` | `https://status.duo.com/` | `https://status.duo.com/api/v2/status.json` / `.../incidents/unresolved.json` | `200` / `220 B` + `200` / `165 B` | — |

### 3.2 Network, Storage & Physical Security (`4` services)

| # | Slug | Display Name | Shard | Adapter | Official Status URL | `feed_url` / `incidents_url` | Verified Status & Size | CA Region Filters |
| :-: | :--- | :--- | :-: | :--- | :--- | :--- | :--- | :--- |
| 14 | `ubiquiti` | Ubiquiti (UniFi Cloud) | `1` | `statuspage_v2` | `https://status.ui.com/` | `https://status.ui.com/api/v2/status.json` / `.../incidents/unresolved.json` | `200` / `217 B` + `200` / `162 B` | — |
| 15 | `synology` | Synology | `2` | `official_link_only` | `https://www.synology.com/en-ca/support/synology_service` | `null` / `null` | Link Check: `200` / `153,205 B` (HTML/inline JS) | — |
| 16 | `ring` | Ring | `0` | `statuspage_v2` | `https://status.ring.com/` | `https://status.ring.com/api/v2/status.json` / `.../incidents/unresolved.json` | `200` / `212 B` + `200` / `157 B` | — |
| 17 | `cisco-meraki` | Cisco Meraki | `1` | `statuspage_v2` | `https://status.meraki.net/` | `https://status.meraki.net/api/v2/status.json` / `.../incidents/unresolved.json` | `200` / `212 B` + `200` / `157 B` | — |

### 3.3 Canadian POS, Payments & E-Commerce (`6` services)

| # | Slug | Display Name | Shard | Adapter | Official Status URL | `feed_url` / `incidents_url` | Verified Status & Size | CA Region Filters |
| :-: | :--- | :--- | :-: | :--- | :--- | :--- | :--- | :--- |
| 18 | `clover` | Clover POS | `2` | `statuspage_v2` | `https://status.clover.com/` | `https://status.clover.com/api/v2/status.json` / `.../incidents/unresolved.json` | `200` / `250 B` + `200` / `195 B` | — |
| 19 | `shopify` | Shopify | `0` | `official_link_only` | `https://www.shopifystatus.com/` | `null` / `null` | Link Check: `200` / `89,159 B` | — |
| 20 | `square` | Square POS | `1` | `statuspage_v2` | `https://www.issquareup.com/canada` | `https://www.issquareup.com/api/v2/status.json` / `null` | `200` / `207 B` (`unresolved.json`=`404`) | `Canada` |
| 21 | `stripe` | Stripe | `2` | `custom_json` | `https://status.stripe.com/` | `https://status.stripe.com/current` / `null` | `200` / `209 B` (`/api/v2/*`=`404`) | — |
| 22 | `moneris` | Moneris | `0` | `statuspage_v2` | `https://status.moneris.com/` | `https://status.moneris.com/api/v2/status.json` / `.../incidents/unresolved.json` | `200` / `226 B` + `200` / `20,319 B` | — |
| 23 | `interac` | Interac | `1` | `official_link_only` | `https://www.interac.ca/en/` | `null` / `null` | Link Check: `200` / `262,144 B+` | — |

### 3.4 Canadian Accounting, Payroll & HR (`4` services)

| # | Slug | Display Name | Shard | Adapter | Official Status URL | `feed_url` / `incidents_url` | Verified Status & Size | CA Region Filters |
| :-: | :--- | :--- | :-: | :--- | :--- | :--- | :--- | :--- |
| 24 | `intuit-quickbooks` | Intuit QuickBooks (Canada) | `2` | `statuspage_v2` | `https://status.developer.intuit.com/` | `https://status.developer.intuit.com/api/v2/status.json` / `.../incidents/unresolved.json` | `200` / `255 B` + `200` / `200 B` | — |
| 25 | `xero` | Xero | `0` | `statuspage_v2` | `https://status.xero.com/` | `https://status.xero.com/api/v2/status.json` / `.../incidents/unresolved.json` | `200` / `208 B` + `200` / `153 B` | — |
| 26 | `wagepoint` | Wagepoint | `0` | `official_link_only` | `https://trust.wagepoint.com/` | `null` / `null` | Link Check: `200` / `8,103 B` | — |
| 27 | `dayforce` | Dayforce | `2` | `official_link_only` | `https://www.dayforce.com/` | `null` / `null` | Link Check: `200` / `262,144 B+` | — |

### 3.5 Canadian Telecom & ISP Backbones (`3` services)

| # | Slug | Display Name | Shard | Adapter | Official Status URL | `feed_url` / `incidents_url` | Verified Status & Size | CA Region Filters |
| :-: | :--- | :--- | :-: | :--- | :--- | :--- | :--- | :--- |
| 28 | `rogers` | Rogers | `0` | `official_link_only` | `https://www.rogers.com/support/outage` | `null` / `null` | Link Check: `200` / `135,558 B` (HTML/JS) | — |
| 29 | `bell` | Bell Canada | `1` | `official_link_only` | `https://support.bell.ca/outage-check` | `null` / `null` | Link Check: `200` / `236,618 B` (HTML/JS) | — |
| 30 | `telus` | Telus | `2` | `official_link_only` | `https://www.telus.com/en/support/article/telus-service-status` | `null` / `null` | Link Check: `200` / `262,144 B+` | — |

### 3.6 Canadian Shipping, Logistics & Gov Portals (`3` services)

| # | Slug | Display Name | Shard | Adapter | Official Status URL | `feed_url` / `incidents_url` | Verified Status & Size | CA Region Filters |
| :-: | :--- | :--- | :-: | :--- | :--- | :--- | :--- | :--- |
| 31 | `canada-post` | Canada Post | `0` | `official_link_only` | `https://www.canadapost-postescanada.ca/cpc/en/our-company/news-and-media/service-alerts.page` | `null` / `null` | Link Check: `200` / `242,289 B` | — |
| 32 | `purolator` | Purolator | `1` | `official_link_only` | `https://www.purolator.com/en/support/service-alerts` | `null` / `null` | Link Check: `403` (WAF challenge, `5,367 B`) | — |
| 33 | `cra` | CRA My Business Account | `2` | `official_link_only` | `https://www.canada.ca/en/revenue-agency/services/e-services/cra-login-services.html` | `null` / `null` | Link Check: `200` / `35,014 B` | — |

---

## 4. Canadian Region-Pinning Rules

Global hyperscalers and edge networks frequently suffer localized outages in Europe or APAC that do not affect Canadian SMBs. EyeEh stores exact `region_filters` arrays in `config/services.json` so the ingestion pipeline and UI can highlight incidents impacting Canadian infrastructure while avoiding global alert fatigue:

| Service | `region_filters` Tokens | Canadian Meaning & Matching Guidance |
| :--- | :--- | :--- |
| **`microsoft-azure`** | `Canada Central`, `Canada East`, `Americas` | Toronto (`Canada Central`), Quebec City (`Canada East`), plus broad `Americas` control-plane advisories. |
| **`google-cloud`** | `northamerica-northeast1`, `northamerica-northeast2` | Montreal (`northamerica-northeast1`) and Toronto (`northamerica-northeast2`). |
| **`aws`** | `ca-central-1`, `ca-west-1` | Montreal (`ca-central-1`) and Calgary (`ca-west-1`). Match case-insensitively inside RSS `<title>` / `<description>`. |
| **`cloudflare`** | `YYZ`, `YUL`, `YVR`, `YYC`, `YOW`, `YWG`, `YHZ` | Seven Canadian edge PoP IATA codes: Toronto, Montreal, Vancouver, Calgary, Ottawa, Winnipeg, Halifax. |
| **`1password`** | `1password.ca`, `Canada` | Canadian data-residency shard (`1password.ca`) and Canadian region notices. |
| **`square`** | `Canada` | Canadian regional processing notices (`official_status_url` targets `/canada`). |

When an incident from a region-filtered vendor matches zero `region_filters` tokens, it is still preserved in history with derived `ca_impacted: false` (computed from `incidents.regions_json` and `config/services.json` `region_filters`) so global context remains inspectable without triggering a false Canadian-regional severity escalation. Unfiltered services (`region_filters: []`) derive `ca_impacted: true`, treating global vendor status directly as impacting Canadian SMBs.

---

## 5. Honest `official_link_only` Anti-False-Positive Policy (`E10`)

Naive status dashboards turn corporate WAFs, rate limits, and bot challenges into bogus outage alarms. EyeEh explicitly refuses to probe `official_link_only` portals for three operational reasons:

1. **WAF `401` / `403` Responses Are Not Outages:** Purolator (`www.purolator.com/en/support/service-alerts`) returns HTTP `403` with a Cloudflare browser-challenge page (`"Just a moment..."`, `Content-Length: 5,367 B`) to non-browser clients even when parcel tracking is healthy. Microsoft 365 (`status.cloud.microsoft`) returns HTTP `200` to `GET` but `401` to `HEAD`. Reporting those responses as outages would mislead SMB operators.
2. **Deep Portal `404` Drift Is Not an Outage:** Vendor CMS migrations routinely break deep maintenance URLs (as happened with CRA's former maintenance page) while the actual login and business services remain online.
3. **Tenant-Scoped & Postal-Code Portals Lack Public Truth:** Microsoft 365 tenant health requires OAuth-authenticated Microsoft Graph `ServiceCommunications` access; Rogers and Bell outage lookup pages require interactive address or postal-code input; Dayforce notifies customer tenants privately. A bare HTTP `200` on an HTML shell tells an operator nothing about regional service health.

Every `official_link_only` entry therefore:
- Has `feed_url: null`, `incidents_url: null`, and `0` cron fetch cost.
- Renders in the dashboard with `"See official status page"` and in its SVG badge strictly with the `link_only` label `"See vendor"` (neutral `#334155`).
- Is excluded from outage counts, incident banners, and synthetic uptime percentages.

---

## 6. Wave 1 Empirical Probe Findings

All observations below were recorded via bounded, read-only HTTPS requests (`redirect: "manual"`, `User-Agent: EyeEh-StatusMonitor/1.0 (+https://eyeeh.titanhold.ca)`) with zero anti-bot evasion.

### 6.1 Payload Size Savings (Smallest-Endpoint Verification)

| Service | Chosen Endpoint | Chosen Size | Rejected Heavy Endpoint | Rejected Size | Reduction |
| :--- | :--- | :-: | :--- | :-: | :-: |
| **Cloudflare** | `status.json` + `incidents/unresolved.json` | `6,042 B` (`235` + `5,807`) | `/api/v2/summary.json` | `195,922 B` | **`96.9%` (`32.4x` smaller)** |
| **Google Workspace** | `/appsstatus/dashboard/en/feed.atom` | `8,231 B` | `/appsstatus/dashboard/incidents.json` | `267,578 B` | **`96.9%` (`32.5x` smaller)** |
| **Google Cloud** | `/en/feed.atom` | `36,868 B` | `/incidents.json` | `292,106 B` | **`87.4%` (`7.9x` smaller)** |
| **GitHub** | `status.json` + `incidents/unresolved.json` | `375 B` (`215` + `160`) | `/api/v2/summary.json` | `4,310 B` | **`91.3%` (`11.5x` smaller)** |
| **Atlassian** | `status.json` + `incidents/unresolved.json` | `381 B` (`218` + `163`) | `/api/v2/summary.json` | `277 B` (minimal) | Consistent adapter schema |
| **Stripe** | `/current` | `209 B` | `/api/v2/status.json` | `404` HTML | Only valid public JSON |

Across the entire 33-service catalog, **one full 6-minute cycle downloads `133,537 B` (`~130.4 KiB`)**—less than half of Google Cloud's single `incidents.json` file (`292,106 B`). All Statuspage v2 endpoints stayed under `21 KB` even during active incidents (`moneris` `incidents/unresolved.json` was the largest at `20,319 B`).

### 6.2 Retired Hosts, Redirects & Non-Standard Endpoints

- **Microsoft Azure RSS Migration:** The legacy Azure CDN status feed URL (retired; now redirects to a favicon) was replaced by `https://rssfeed.azure.status.microsoft/en-us/status/feed/`, which returns HTTP `200`, `text/xml; charset=utf-8`, `577 B`, `0` redirects.
- **Slack Canonical Host:** The legacy `status.slack.com/api/v2.0.0/current` endpoint returns HTTP `301` redirecting to `https://slack-status.com/api/v2.0.0/current`. EyeEh polls `slack-status.com` directly (`200`, `123 B`, `0` redirects) while retaining `status.slack.com` in `allowed_hosts` for historical link safety.
- **Square Partial Statuspage API:** `https://www.issquareup.com/api/v2/status.json` returns HTTP `200` (`207 B`), but `https://www.issquareup.com/api/v2/incidents/unresolved.json` returns HTTP `404` (`text/html`). Configured as `status.json`-only (`incidents_url: null`).
- **Stripe Custom Endpoint:** `https://status.stripe.com/current` returns HTTP `200` (`209 B`, `application/json`), while `/api/v2/status.json` returns HTTP `404` (`text/html`). Handled by `custom_json`.
- **Okta Third-Party Feed Exclusion:** `status.okta.com` returns HTML (`200`, `>= 262,144 B`); its syndicated Atom feed is hosted on FeedBurner (third-party domain outside `okta.com`), so Okta stays `official_link_only` under `E6`/`E10`.

### 6.3 Synology DNS & JS Bundle Inspection

- `status.synology.com` fails DNS resolution (`gaierror: [Errno 11001] getaddrinfo failed`, NXDOMAIN).
- `https://www.synology.com/en-ca/support/synology_service` returns HTTP `200` (`153,205 B`, `text/html; charset=utf-8`).
- Inspecting its two referenced Vite status bundles confirmed they are **not** a public service-status API:
  - `https://www.synology.com/build/assets/js/status.frkom92u.js` (`134 B`) wraps `status.hl7b984k.js` checking `status === "active"`.
  - `https://www.synology.com/build/assets/js/status.hl7b984k.js` (`176 B`) calls `new URL("/api/getStatus", window.SYNO_AI.apiUrl)` with `{ credentials: "include" }` — this is the authenticated **Synology AI widget** health check, not cloud service status.
  - Direct requests to `https://www.synology.com/api/getStatus` return `301` -> `/en-global/getStatus` (`404`), and `/en-ca/api/getStatus` returns `404`.
- The actual Synology service matrix is embedded inline inside a server-rendered `<script>` block (`const sections = [...]` covering `eu_frankfurt`, `na_seattle`, and `apac_taiwan`). Per `E3` and `E10`, EyeEh does not scrape inline HTML scripts; Synology remains **`official_link_only`** with `wave1_probe_required: false`.

### 6.4 Canadian Telecom, Logistics & Federal Portal Probes

- **Rogers (`rogers`):** Updated from the homepage to **`https://www.rogers.com/support/outage`**, verified HTTP `200` (`135,558 B`, `0` redirects, `<title>Network Outages for Rogers and Rogers together with Shaw - Rogers</title>`). Note: `/support/outages` returns `301` -> `/support/outage`, and `/consumer/support/outage` returns `301` -> `/`. Remains `official_link_only` (`wave1_probe_required: false`).
- **Bell Canada (`bell`):** Updated from the homepage to **`https://support.bell.ca/outage-check`** (with `allowed_hosts: ["support.bell.ca", "www.bell.ca"]`), verified HTTP `200` (`236,618 B`, `0` redirects, `<title>Check for service outages in your area</title>`). Note: `www.bell.ca/outagecheck` returns `301` -> `https://support.bell.ca/Outage-Check` (also `200`). Remains `official_link_only` (`wave1_probe_required: false`).
- **Telus (`telus`):** `https://www.telus.com/en/support/article/telus-service-status` verified HTTP `200` (`>= 262,144 B`, HTML article only).
- **Canada Post (`canada-post`):** `https://www.canadapost-postescanada.ca/cpc/en/our-company/news-and-media/service-alerts.page` verified HTTP `200` (`242,289 B`, HTML alerts only).
- **Purolator (`purolator`):** `https://www.purolator.com/en/support/service-alerts` returns HTTP `403` Cloudflare browser challenge (`5,367 B`); never probed.
- **CRA My Business Account (`cra`):** `https://www.canada.ca/en/revenue-agency/services/e-services/cra-login-services.html` verified HTTP `200` (`35,014 B`; prior maintenance URL returned `404`).

---

## 7. Attribution, Trademark & Non-Affiliation Policy (`E10`)

- **Official Sources Only:** EyeEh reads exclusively from documented, public, unauthenticated vendor status feeds. Zero Downdetector scraping, zero crowdsourced rumour aggregation, and zero third-party commercial status brokers.
- **No Redistributed Vendor Logos:** All dashboard rows, incident details, and `/badges/<slug>.svg` badges render plain vendor names (`display_name`) in system fonts without embedding third-party logos, wordmarks, or favicons.
- **Non-Affiliation Disclaimer:** EyeEh is an independent community-interest reliability monitor operated by TitanHold (`eyeeh.titanhold.ca`) and is **not** affiliated with, endorsed by, or sponsored by any vendor listed above. All product and company names are trademarks of their respective owners, used strictly for nominative identification.
- **Public Contact & Takedown / Feed-Change Requests:** Vendors requesting a feed URL update, attribution adjustment, or catalog removal may contact **`security@titanhold.ca`** or **`+1 (437) 332-1211`** (Telegram **`TitanHoldCA`** / Signal).
- **Operational Privacy:** `eyeeh-poller` sends zero cookies, zero authentication tokens, and zero personal data upstream, identifying itself honestly via `User-Agent: EyeEh-StatusMonitor/1.0 (+https://eyeeh.titanhold.ca)`.
