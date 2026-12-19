# Architecture and Quota Design

## CQRS Topology

EyeEh separates the **hot public read plane** from the **cold background write plane** so public traffic never invokes a Cloudflare Worker.

| Component | Hostname / Binding | Role | Worker Invocations |
| :--- | :--- | :--- | :--- |
| Pure-Static Pages (`eyeeh`) | `eyeeh.titanhold.ca` | Serves `site/` HTML/CSS/JS; `eyeeh.pages.dev` 301-redirects here | `0` |
| R2 Custom Domain (`eyeeh-snapshots`) | `eyeeh-data.titanhold.ca` | Serves 6 JSON/Atom artifacts + 33 SVG badges (`r2.dev` disabled, `minTLS: "1.3"`, Smart Tiered Cache ON) | `0` |
| Route-less Poller (`eyeeh-poller`) | Cron `*/2 * * * *` | Polls 11 services per tick (3 shards = 6-min cycle), updates D1, delta-writes R2 | `720/day` |

### Pure-Static Pages vs Workers Static Assets

- **Pure-Static Pages (`eyeeh`)** is chosen because it guarantees **0 Worker invocations** on HTML/CSS/JS requests, supports `_headers` security headers natively, and isolates `eyeeh.titanhold.ca` from the `100,000/day` account-wide Worker invocation cap.
- **Note:** R2 Custom Domains serve HTTP/1.1 and HTTP/2 only (no HTTP/3).

## 6-Minute Sharded Poll Cycle

```mermaid
sequenceDiagram
  participant Cron as "Cron (*/2 * * * *)"
  participant Poller as "eyeeh-poller"
  participant Feed as "11 Vendor Feeds (Shard k)"
  participant D1 as "D1 (eyeeh-db)"
  participant R2 as "R2 (eyeeh-snapshots)"

  Cron->>Poller: Trigger(scheduledTime)
  Poller->>Poller: shard = floor(scheduledTime / 120000) % 3
  Poller->>Feed: Bounded HTTPS GET (max 4 concurrent, 4s timeout)
  Feed-->>Poller: JSON / RSS / Reachability (<= 512 KB, body?.cancel())
  Poller->>D1: Coalesced upsert (service_state, rollups, incidents, quota_ledger)
  Poller->>R2: SHA-256 delta-gated put() (only changed artifacts)
```

## RFC 9111 `Cache-Control` & Edge TTL

- **Never** include `s-maxage` alongside `stale-while-revalidate` (per RFC 9111 §4.2.4, `s-maxage` disables `stale-while-revalidate` on shared caches).
- `titanhold.ca` Cache Rule for `eyeeh-data.titanhold.ca` uses `cache: true`, **Ignore Query String**, and `edge_ttl.mode: "respect_origin"` (never `override_origin`, which enforces a 2-hour floor on Free plans).
- **Short-TTL Live Artifacts** (`/v1/status.json`, `/feed.xml`):
  `public, max-age=60, stale-while-revalidate=300, stale-if-error=86400`
- **Medium-TTL Artifacts** (`/v1/history-24h.json`, `/v1/history-90d.json`, `/v1/incidents.json`, `/v1/catalog.json`, `/badges/*.svg`):
  `public, max-age=300, stale-while-revalidate=900, stale-if-error=86400`

## Account-Wide Free-Tier Quantitative Budget Matrix

| Resource | Account Free Limit | Existing Usage | EyeEh Budget / Ceiling | Headroom |
| :--- | :--- | :--- | :--- | :--- |
| Cron Triggers | `5` per account | `3` (`titanhold-intel`) | `1` (`eyeeh-poller`) | `4/5` used |
| Worker Invocations | `100,000/day` | Shared | `720/day` (cron only; `0` on reads) | `> 99%` |
| Cloudflare Workflows | `3,000 steps/day` | — | `0` (rejected) | `100%` |
| D1 Writes | `100,000/day` | Shared | `<= 25,000/day` (`quota_ledger` cap) | `>= 75%` |
| D1 Reads | `5,000,000/day` | Shared | `<= 500,000/day` (`quota_ledger` cap) | `>= 90%` |
| R2 Class A (`put`) | `1,000,000/month` | Shared | `<= 5,000/day` (`<= 150k/month`) | `>= 85%` |
| R2 Class B (`get`) | `10,000,000/month` | Shared | `< 1.25M/month` worst-case (with `ceh_waf_1` + Edge Cache) | `>= 87%` |
| Overages Backstop | — | — | `\$1` Cloudflare account budget alert | Active |
