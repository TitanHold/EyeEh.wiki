# EyeEh Wiki

**EyeEh** (`https://eyeeh.titanhold.ca`) is a zero-cost (`\$0/month` on Cloudflare Free tier) public status page monitoring **33 essential web services** for Canadian business operations.

## Architecture Overview

```mermaid
flowchart TB
  Browser["Public Browser / RSS Reader"] -->|"GET / (0 Worker invocations)"| Pages["Cloudflare Pages: eyeeh.titanhold.ca"]
  Browser -->|"GET /v1/*.json, /feed.xml, /badges/*.svg"| WAF["titanhold.ca Edge (ceh_waf_1 39-path allowlist + Cache Rule)"]
  WAF -->|"Cache Hit (Respect Origin)"| EdgeCache["Cloudflare Edge Cache"]
  WAF -->|"Cache Miss"| R2["R2 Custom Domain: eyeeh-data.titanhold.ca (eyeeh-snapshots)"]
  Cron["Cron Trigger: */2 * * * *"] --> Poller["Route-less Worker: eyeeh-poller (Shard 0/1/2)"]
  Poller -->|"Max 4 concurrent HTTPS GETs"| Vendors["32 Direct Platform/API/OIDC Endpoints (schema_version: 3)"]
  Poller -->|"Coalesced state + quota_ledger"| D1["Cloudflare D1: eyeeh-db"]
  Poller -->|"SHA-256 delta-gated put()"| R2
```

## Operating Invariants (`E1`–`E12`)

| ID | Invariant | Summary |
| :--- | :--- | :--- |
| `E1` | Zero-Worker Hot Read Plane | Pure-static Pages (`eyeeh.titanhold.ca`) + R2 Custom Domain (`eyeeh-data.titanhold.ca`), `0` Worker invocations on public traffic |
| `E2` | Route-less Single-Cron Poller | `eyeeh-poller` (`workersDev: false`, `previewUrls: false`), `1` Cron (`*/2 * * * *`), account Cron count `4/5` |
| `E3` | Sharded Polling & Compute Bounds | `33` services across `3` shards (`11` per tick, 6-min cycle), max `4` concurrent fetches, `AbortSignal.timeout(4000)`, `body?.cancel()` |
| `E4` | Edge Cache-Busting & R2 Shield | Query-string strip, `respect_origin` TTL, RFC 9111 `Cache-Control` (no `s-maxage`), `ceh_waf_1` 39-path allowlist, `\$1` budget alert |
| `E5` | Coalesced D1 & Delta-Gated R2 | Coalesced tables + `quota_ledger` (`<= 25k` D1 writes/day, `<= 500k` D1 reads/day, `<= 5k` R2 Class A/day) |
| `E6` | Upstream Fetch & Parser Quarantine | Static HTTPS-443 allowlist, no IP literals, `redirect: "manual"` max 1 hop, `<= 512 KB` stream cap, non-DTD XML parser |
| `E7` | Zero-XSS Output Pipeline | Ingestion HTML strip, `textContent`/`createElement` only, SVG `CSP: default-src 'none'; sandbox`, Atom `<summary type="text">` |
| `E8` | `titanhold.ca` Edge Coexistence | Scoped `cloudflare-edge-hardening` preserving `ceh_waf_5` (`agy-ssh`), `intake`, `ops`, `mta-sts`, `ceh_cfg_1..2` |
| `E9` | RUM & Frontend Poll Hygiene | Dedicated `auto_install: false` Pages Web Analytics + cookieless disclosure; `>= 60s` jittered poll + `document.hidden` pause |
| `E10` | IP, Trademark, ToS & Contact | 33/33 active coverage (`32` direct `platform_probe` + `rogers` `AS812`/`AS6327` RIPEstat BGP route-announcement probe), `23` dual-signal vendor advisory feeds, zero scraping, non-affiliation disclaimer, `+1 (437) 332-1211` (Telegram `TitanHoldCA` / Signal) |
| `E11` | Zero Raw IDs & SHA-256 Git | `cloudflare.config.ts` + `<D1_DATABASE_ID>` placeholder, 64-char SHA-256 Git, pinned Actions, BOM-free UTF-8 + LF |
| `E12` | Protected Title Restriction | Never use the legally protected Canadian title or compound variants anywhere in repo, wiki, code, or metadata |

## Wiki Navigation (7 Pages)

- [Home](Home) — Project vision, architecture overview, and `E1`–`E12` invariants
- [Architecture and Quota Design](Architecture-and-Quota-Design) — CQRS topology, D1/R2 schemas, RFC 9111 caching, Free-tier budget matrix
- [UI and Data Contracts](UI-and-Data-Contracts) — Canonical status enum, JSON/Atom/SVG schemas, WCAG 2.2 AA Zero-XSS dashboard specification
- [Security and Edge Hardening](Security-and-Edge-Hardening) — `titanhold.ca` `ceh_*` coexistence, 39-path WAF shield, threat matrix, Zero-XSS pipeline
- [Canadian Service Catalog](Canadian-Service-Catalog) — All 33 services (`schema_version: 3`), direct probe endpoints, ASNs/prefixes/NS, 3-shard schedule
- [Implementation Roadmap and Runbook](Implementation-Roadmap-and-Runbook) — Waves 1–4 **completed & live** (`https://eyeeh.titanhold.ca` + `https://eyeeh-data.titanhold.ca`, `15/15` `verify_live.py` probes passing, `2026-12-20 UTC`), rollback, and operational notes
- [Architecture Decision Records and Audits](Architecture-Decision-Records-and-Audits) — `ADR-001`–`ADR-011`, Multi-Gemini consensus, Wave 1 audit, Round-1 & Waves 2–4 `Gemini Neon (High)` `GO` audits, and Schema v3 direct probe migration

## Security Disclosure

Report vulnerabilities via [GitHub Private Vulnerability Reporting](https://github.com/TitanHold/EyeEh/security/advisories/new) or `security@titanhold.ca`. Direct messaging: `+1 (437) 332-1211` (Telegram `TitanHoldCA` / Signal).
