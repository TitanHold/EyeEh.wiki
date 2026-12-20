# UI and Data Contracts

> [!NOTE]
> **Contract Version:** Data API `v1` · Catalog `schema_version: 2` (`33` services) · **Origin:** `https://eyeeh-data.titanhold.ca` (`0` Worker invocations) · **Dashboard:** `https://eyeeh.titanhold.ca` (Pure-Static Pages, Zero-XSS, WCAG 2.2 AA).
> **Companion Specs:** [Architecture & Quota Design](Architecture-and-Quota-Design) · [Security & Edge Hardening](Security-and-Edge-Hardening) · [Canadian Service Catalog](Canadian-Service-Catalog) · [Implementation Roadmap & Runbook](Implementation-Roadmap-and-Runbook).

---

## 1. Canonical Status Severity Enum & Vendor Mapping

Every service in EyeEh resolves to one of **7** canonical status enum values. Severity rank determines `worst_status` rollups in D1 (`hourly_rollups`, `daily_rollups`) and the global Canadian operational banner.

| Canonical Status | Rollup Rank | Display Label | Badge BG / FG (`WCAG AA`) | Non-Color Cue | Counts as Outage? | Included in Uptime Denominator? |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **`major_outage`** | `5` | `Major outage` | `#b91c1c` / `#ffffff` (`6.47:1`) | Double-bar / octagon icon | **Yes** | Yes (downtime) |
| **`partial_outage`** | `4` | `Partial outage` | `#c2410c` / `#ffffff` (`5.18:1`) | Exclamation triangle | **Yes** | Yes (downtime) |
| **`degraded`** | `3` | `Degraded` | `#eab308` / `#0f172a` (`9.31:1`) | Half-circle / warning dot | Yes (degraded tier) | Yes (degraded) |
| **`unknown`** | `2` | `Feed unavailable` | `#475569` / `#ffffff` (`7.58:1`) | Question ring | **No** (`E10`) | No (excluded from outage %) |
| **`maintenance`** | `1` | `Maintenance` | `#1d4ed8` / `#ffffff` (`6.70:1`) | Wrench / diamond | **No** | Yes (planned) |
| **`operational`** | `0` | `Operational` | `#15803d` / `#ffffff` (`5.02:1`) | Solid check circle | **No** | Yes (uptime) |
| **`link_only`** | `-1` (exempt) | `See vendor` | `#334155` / `#ffffff` (`10.35:1`) | External-link arrow | **No** (`E10`) | **Never** (not probed) |

### 1.1 Vendor-to-Canonical Mapping Table

| Adapter / Vendor | Source Field / Signal | Vendor Value / Condition | Mapped Canonical Status | Notes |
| :--- | :--- | :--- | :--- | :--- |
| **`statuspage_v2`** (`14` services) | `status.json` `status.indicator` | `none` | `operational` | Reconciled with `incidents/unresolved.json` `impact` (`max` of both; `square` uses `status.json` only) |
| **`statuspage_v2`** | `status.indicator` or `impact` | `minor` | `degraded` | Also promotes if multiple unresolved minor incidents affect CA regions |
| **`statuspage_v2`** | `status.indicator` or `impact` | `major` | `partial_outage` | Escalates to `major_outage` if vendor sets `critical` |
| **`statuspage_v2`** | `status.indicator` or `impact` | `critical` | `major_outage` | Highest severity |
| **`statuspage_v2`** | `status.indicator` or `impact` | `maintenance` | `maintenance` | Planned service window |
| **`custom_json` — Slack** | `slack-status.com/api/v2.0.0/current` `status` + `active_incidents[].type` | `status === "ok"` / no active incidents | `operational` | Unrecognized schema maps to `unknown` |
| **`custom_json` — Slack** | `active_incidents[].type` | `"notice"` | `maintenance` (if scheduled) or `degraded` | Evaluated by sanitized title keywords |
| **`custom_json` — Slack** | `active_incidents[].type` | `"incident"` | `degraded` / `partial_outage` | Maps to `partial_outage` when impact covers multiple services |
| **`custom_json` — Slack** | `active_incidents[].type` | `"outage"` | `major_outage` | Highest severity |
| **`custom_json` — Stripe** | `status.stripe.com/current` top-level `largestatus` & `services` map | `"up"` (all components green) | `operational` | Field names verified against live Wave 2 fixture; unknown values -> `unknown` |
| **`custom_json` — Stripe** | Component status / `largestatus` | `"degraded"` / `"yellow"` | `degraded` | Partial component degradation |
| **`custom_json` — Stripe** | Component status / `largestatus` | `"down"` / `"red"` | `major_outage` (global) / `partial_outage` (single service) | Scoped to affected count |
| **`rss_atom`** (`4` services) | XML title + summary keywords (lower-cased plain text, `<= 20` entries) | No active entry, or latest matches `resolved` / `completed` / `mitigated` | `operational` | Precedence: `resolved` > `maintenance` > `major_outage` > `partial_outage` > `degraded` |
| **`rss_atom`** | Active entry matches `maintenance` / `scheduled` | Scheduled event | `maintenance` | Never escalated to outage |
| **`rss_atom`** | Active entry matches `outage` / `unavailable` / `service disruption` / `unable to` | Active disruption | `major_outage` (multi-region/global) or `partial_outage` (single region) | Uses `region_filters` to flag `ca_impacted: true/false` |
| **`rss_atom`** | Active entry matches `degraded` / `elevated` / `latency` / `intermittent` / `delayed` | Active degradation | `degraded` | Plain-text summary capped `<= 400` chars |
| **Any Polled Adapter** | `>= 3` consecutive timeouts/`5xx`/`429`/parse failures **or** `401`/`403`/`404` | Feed unreachable or invalid | `unknown` | Never reported as a vendor outage (`E10`) |
| **`official_link_only`** (`13` services) | Zero probes | Always | `link_only` | Dashboard displays `"See official status page"` |

---

## 2. Public JSON Artifact Contracts (`eyeeh-data.titanhold.ca`)

Every JSON response carries `Content-Type: application/json; charset=utf-8`, `Cross-Origin-Resource-Policy: cross-origin`, `Access-Control-Allow-Origin: *`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy: default-src 'none'; sandbox`, and `Referrer-Policy: no-referrer` (via `ceh_hdr_2`). **Never** pair `s-maxage` with `stale-while-revalidate` (`E4`).

| Path | `Cache-Control` | Primary Consumer | Purpose |
| :--- | :--- | :--- | :--- |
| `/v1/status.json` | `public, max-age=60, stale-while-revalidate=300, stale-if-error=86400` | Dashboard primary poll | **Self-contained** live view (summary + `33` services + active incidents + 24h mini-rollup) |
| `/v1/history-24h.json` | `public, max-age=300, stale-while-revalidate=900, stale-if-error=86400` | Detailed 24h sparklines | `24` hourly UTC buckets for `20` polled services |
| `/v1/history-90d.json` | `public, max-age=300, stale-while-revalidate=900, stale-if-error=86400` | 90-day uptime bars | `90` daily UTC rollup buckets + availability % |
| `/v1/incidents.json` | `public, max-age=300, stale-while-revalidate=900, stale-if-error=86400` | Incident history drawer / API | Active + resolved incidents (`90d` window, max `200` items) |
| `/v1/catalog.json` | `public, max-age=300, stale-while-revalidate=900, stale-if-error=86400` | Integrators / transparency | Public `schema_version: 2` catalog projection (`33` services) |

### 2.1 `/v1/status.json` — Self-Contained Primary View

**Why self-contained?** `/v1/status.json` refreshes on a **`60s`** TTL while `/v1/incidents.json` and `/v1/history-24h.json` use a **`300s`** TTL. Embedding `summary`, all `33` `services[]`, active `active_incidents[]` (bounded), and compact `uptime_24h` counters inside `/v1/status.json` prevents **cross-object CDN TTL skew** (for example, showing `"1 Partial Outage"` in the banner while an older cached `incidents.json` shows `0` active incidents). The dashboard needs only **one** `GET` per poll cycle!

**JSON Schema (Draft 2020-12):**
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "EyeEhStatusSnapshotV1",
  "type": "object",
  "required": [
    "contract_version", "schema_version", "generated_at", "poll_cycle_seconds",
    "stale_after_seconds", "overall", "summary", "services", "active_incidents"
  ],
  "additionalProperties": false,
  "properties": {
    "contract_version": { "const": "v1" },
    "schema_version": { "const": 2 },
    "generated_at": { "type": "string", "format": "date-time" },
    "poll_cycle_seconds": { "const": 360 },
    "stale_after_seconds": { "const": 900 },
    "overall": {
      "type": "object",
      "required": ["status", "ca_impacted", "headline"],
      "properties": {
        "status": { "enum": ["operational", "degraded", "partial_outage", "major_outage", "maintenance", "unknown"] },
        "ca_impacted": { "type": "boolean" },
        "headline": { "type": "string", "maxLength": 160 }
      }
    },
    "summary": {
      "type": "object",
      "required": [
        "total_services", "polled_services", "link_only_services",
        "operational", "degraded", "partial_outage", "major_outage",
        "maintenance", "unknown", "active_incident_count"
      ],
      "additionalProperties": false,
      "properties": {
        "total_services": { "const": 33 },
        "polled_services": { "type": "integer" },
        "link_only_services": { "type": "integer" },
        "operational": { "type": "integer" },
        "degraded": { "type": "integer" },
        "partial_outage": { "type": "integer" },
        "major_outage": { "type": "integer" },
        "maintenance": { "type": "integer" },
        "unknown": { "type": "integer" },
        "active_incident_count": { "type": "integer" }
      }
    },
    "services": {
      "type": "array",
      "minItems": 33,
      "maxItems": 33,
      "items": {
        "type": "object",
        "required": [
          "slug", "display_name", "category", "adapter", "status",
          "status_detail", "official_status_url", "canadian_focus",
          "region_filters", "ca_impacted", "last_checked_at", "last_changed_at"
        ],
        "properties": {
          "slug": { "type": "string" },
          "display_name": { "type": "string", "maxLength": 80 },
          "category": { "type": "string" },
          "adapter": { "enum": ["statuspage_v2", "rss_atom", "custom_json", "official_link_only"] },
          "status": { "enum": ["operational", "degraded", "partial_outage", "major_outage", "maintenance", "unknown", "link_only"] },
          "status_detail": { "type": "string", "maxLength": 160 },
          "official_status_url": { "type": "string", "pattern": "^https://" },
          "canadian_focus": { "type": "string" },
          "region_filters": { "type": "array", "items": { "type": "string" } },
          "ca_impacted": { "type": "boolean" },
          "region_summary": { "type": "object", "additionalProperties": { "type": "string" } },
          "last_checked_at": { "type": ["string", "null"], "format": "date-time" },
          "last_changed_at": { "type": ["string", "null"], "format": "date-time" },
          "uptime_24h_pct": { "type": ["number", "null"], "minimum": 0, "maximum": 100 },
          "bars_24h": {
            "type": "array",
            "maxItems": 24,
            "items": { "enum": ["operational", "degraded", "partial_outage", "major_outage", "maintenance", "unknown", "empty"] }
          },
          "active_incident_ids": { "type": "array", "items": { "type": "string" } }
        }
      }
    },
    "active_incidents": {
      "type": "array",
      "maxItems": 50,
      "items": { "$ref": "#/$defs/incident" }
    }
  },
  "$defs": {
    "incident": {
      "type": "object",
      "required": ["incident_id", "slug", "display_name", "title", "summary", "impact", "status", "vendor_url", "regions", "ca_impacted", "started_at", "updated_at", "resolved_at"],
      "properties": {
        "incident_id": { "type": "string" },
        "slug": { "type": "string" },
        "display_name": { "type": "string" },
        "title": { "type": "string", "maxLength": 160 },
        "summary": { "type": "string", "maxLength": 400 },
        "impact": { "enum": ["degraded", "partial_outage", "major_outage", "maintenance"] },
        "status": { "type": "string", "maxLength": 40 },
        "vendor_url": { "type": "string", "pattern": "^https://" },
        "regions": { "type": "array", "items": { "type": "string" } },
        "ca_impacted": { "type": "boolean" },
        "started_at": { "type": "string", "format": "date-time" },
        "updated_at": { "type": "string", "format": "date-time" },
        "resolved_at": { "type": ["string", "null"], "format": "date-time" }
      }
    }
  }
}
```

**Canonical `ca_impacted` & `null` Timestamp Derivation Rules (`0001_init.sql` Mapping):**
- Neither `incidents` nor `service_state` stores a `ca_impacted` column in D1; it is derived deterministically at serialization time from `incidents.regions_json` and `config/services.json` `region_filters`:
  - **Incident `ca_impacted`:** `true` if **`service.region_filters` is empty `[]`** (core Canadian or unscoped global SaaS such as Moneris, Clover, QuickBooks, Xero, GitHub, Slack, Stripe), **OR** `regions_json` is empty `[]` (global/unscoped vendor incident), **OR** any entry in `regions_json` matches any token in `service.region_filters` (case-insensitive substring) or `"global"` / `"all regions"`. `false` **only** when `service.region_filters` is non-empty **and** `regions_json` is non-empty with exclusively non-Canadian regions.
  - **Service `ca_impacted`:** `true` iff `status` is in `{degraded, partial_outage, major_outage}` **and** at least one active incident has `ca_impacted === true` (or, for `status.json`-only feeds such as `square`, `status` is impacted without non-CA region scoping). Always `false` when `operational`, `unknown`, or `link_only`.
- **`service_state` Timestamps:** `0001_init.sql` stores `last_checked_at_ms` and `last_changed_at_ms` as `INTEGER NOT NULL`; `official_link_only` rows store sentinel `0`, which serializes strictly as JSON `null` for `last_checked_at` and `last_changed_at`.

**Concrete Example (`/v1/status.json`, truncated `services[]` and `active_incidents[]` for brevity):**
```json
{
  "contract_version": "v1",
  "schema_version": 2,
  "generated_at": "2026-12-19T23:54:04Z",
  "poll_cycle_seconds": 360,
  "stale_after_seconds": 900,
  "overall": {
    "status": "partial_outage",
    "ca_impacted": true,
    "headline": "1 Canadian-impacting partial outage (Cloudflare YYZ), 1 maintenance window."
  },
  "summary": {
    "total_services": 33,
    "polled_services": 20,
    "link_only_services": 13,
    "operational": 17,
    "degraded": 0,
    "partial_outage": 1,
    "major_outage": 0,
    "maintenance": 1,
    "unknown": 1,
    "active_incident_count": 2
  },
  "services": [
    {
      "slug": "cloudflare",
      "display_name": "Cloudflare",
      "category": "Productivity, Cloud & Identity",
      "adapter": "statuspage_v2",
      "status": "partial_outage",
      "status_detail": "Elevated latency at YYZ edge location",
      "official_status_url": "https://www.cloudflarestatus.com/",
      "canadian_focus": "Edge/DNS/Zero Trust; CA colos YYZ, YUL, YVR, YYC, YOW, YWG, YHZ",
      "region_filters": ["YYZ", "YUL", "YVR", "YYC", "YOW", "YWG", "YHZ"],
      "ca_impacted": true,
      "region_summary": { "YYZ": "partial_outage", "YUL": "operational" },
      "last_checked_at": "2026-12-19T23:54:01Z",
      "last_changed_at": "2026-12-19T23:42:02Z",
      "uptime_24h_pct": 99.17,
      "bars_24h": ["operational", "operational", "operational", "partial_outage"],
      "active_incident_ids": ["cloudflare:sp-7m4k9x2p"]
    },
    {
      "slug": "microsoft-365",
      "display_name": "Microsoft 365",
      "category": "Productivity, Cloud & Identity",
      "adapter": "official_link_only",
      "status": "link_only",
      "status_detail": "See official status page",
      "official_status_url": "https://status.cloud.microsoft/",
      "canadian_focus": "Primary SMB email/Teams/Office suite across Canada",
      "region_filters": [],
      "ca_impacted": false,
      "region_summary": {},
      "last_checked_at": null,
      "last_changed_at": null,
      "uptime_24h_pct": null,
      "bars_24h": [],
      "active_incident_ids": []
    }
  ],
  "active_incidents": [
    {
      "incident_id": "cloudflare:sp-7m4k9x2p",
      "slug": "cloudflare",
      "display_name": "Cloudflare",
      "title": "Toronto (YYZ) Partial Re-routing",
      "summary": "Traffic in YYZ is temporarily re-routed through neighboring North American locations while edge maintenance completes.",
      "impact": "partial_outage",
      "status": "monitoring",
      "vendor_url": "https://www.cloudflarestatus.com/incidents/7m4k9x2p",
      "regions": ["YYZ"],
      "ca_impacted": true,
      "started_at": "2026-12-19T23:39:11Z",
      "updated_at": "2026-12-19T23:50:00Z",
      "resolved_at": null
    }
  ]
}
```

### 2.2 `/v1/history-24h.json`

Provides the full `24` UTC hourly rollup buckets for each of the `20` polled services (mirroring `hourly_rollups`). `official_link_only` services are omitted or listed under `link_only_slugs` so consumers never misinterpret missing buckets as downtime.

```json
{
  "contract_version": "v1",
  "generated_at": "2026-12-19T23:45:03Z",
  "bucket_seconds": 3600,
  "window_hours": 24,
  "services": {
    "cloudflare": {
      "buckets": [
        {
          "hour_utc": "2026-12-19T22:00:00Z",
          "checks_total": 10,
          "checks_operational": 10,
          "checks_degraded": 0,
          "checks_outage": 0,
          "checks_maintenance": 0,
          "checks_unknown": 0,
          "worst_status": "operational"
        },
        {
          "hour_utc": "2026-12-19T23:00:00Z",
          "checks_total": 8,
          "checks_operational": 6,
          "checks_degraded": 0,
          "checks_outage": 2,
          "checks_maintenance": 0,
          "checks_unknown": 0,
          "worst_status": "partial_outage"
        }
      ]
    }
  },
  "link_only_slugs": ["microsoft-365", "okta", "synology", "shopify", "interac", "wagepoint", "dayforce", "rogers", "bell", "telus", "canada-post", "purolator", "cra"]
}
```

### 2.3 `/v1/history-90d.json`

Provides up to `90` UTC daily rollup buckets per polled service (mirroring `daily_rollups`) plus precomputed `availability_90d_pct` excluding `checks_unknown` from the denominator: `((checks_operational + checks_maintenance) / max(1, checks_total - checks_unknown)) * 100`.

```json
{
  "contract_version": "v1",
  "generated_at": "2026-12-19T23:00:04Z",
  "window_days": 90,
  "formula": "(checks_operational + checks_maintenance) / (checks_total - checks_unknown)",
  "services": {
    "aws": {
      "availability_90d_pct": 99.98,
      "days": [
        {
          "utc_day": "2026-12-19",
          "checks_total": 238,
          "checks_operational": 238,
          "checks_degraded": 0,
          "checks_outage": 0,
          "checks_maintenance": 0,
          "checks_unknown": 0,
          "worst_status": "operational"
        }
      ]
    }
  }
}
```

### 2.4 `/v1/incidents.json`

Contains all active incidents plus resolved incidents within the past `90` days, ordered by `updated_at` descending and hard-capped at **`200` entries** so payload size stays bounded (`<= 45–60 KB`). Uses the exact `$defs/incident` schema from `/v1/status.json`.

```json
{
  "contract_version": "v1",
  "generated_at": "2026-12-19T23:54:03Z",
  "window_days": 90,
  "max_entries": 200,
  "truncated": false,
  "incidents": [
    {
      "incident_id": "github:sp-9v2q4n1r",
      "slug": "github",
      "display_name": "GitHub",
      "title": "Intermittent Delays in Actions Scheduling",
      "summary": "Some queued workflows experienced brief start delays; scheduling has returned to normal.",
      "impact": "degraded",
      "status": "resolved",
      "vendor_url": "https://www.githubstatus.com/incidents/9v2q4n1r",
      "regions": [],
      "ca_impacted": true,
      "started_at": "2026-12-18T14:12:00Z",
      "updated_at": "2026-12-18T14:48:00Z",
      "resolved_at": "2026-12-18T14:48:00Z"
    }
  ]
}
```

### 2.5 `/v1/catalog.json`

Public read-only projection of `config/services.json` (`schema_version: 2`). Exposes safe public metadata while omitting internal operational flags (such as `wave1_probe_required`).

```json
{
  "contract_version": "v1",
  "schema_version": 2,
  "config_sha256": "<64-hex-sha256-of-canonical-services-json>",
  "poll_cron": "*/2 * * * *",
  "shard_count": 3,
  "non_affiliation_notice": "EyeEh is an independent status aggregator operated by TitanHold. All trademarks belong to their respective owners.",
  "link_only_policy": "official_link_only services are never probed; they render as 'See official status page' and never as an outage.",
  "services": [
    {
      "slug": "microsoft-azure",
      "display_name": "Microsoft Azure",
      "category": "Productivity, Cloud & Identity",
      "shard": 1,
      "adapter": "rss_atom",
      "canadian_focus": "Canada Central (Toronto), Canada East (Quebec City)",
      "official_status_url": "https://azure.status.microsoft/en-us/status",
      "region_filters": ["Canada Central", "Canada East", "Americas"],
      "badge_url": "https://eyeeh-data.titanhold.ca/badges/microsoft-azure.svg"
    }
  ]
}
```

---

## 3. RFC 4287 Atom 1.0 Feed Contract (`/feed.xml`)

- **Headers:** `Content-Type: application/atom+xml; charset=utf-8` · `Cache-Control: public, max-age=60, stale-while-revalidate=300, stale-if-error=86400` · `ceh_hdr_2` headers.
- **Zero-XSS Rules (`E7`):**
  - Strictly **`<summary type="text">`** — **never** `type="html"`, **never** `type="xhtml"`, **never** `<![CDATA[...]]>`.
  - Escape XML 1.0 reserved characters (`&` -> `&amp;`, `<` -> `&lt;`, `>` -> `&gt;`, `"` -> `&quot;`, `'` -> `&apos;`).
  - Strip illegal XML 1.0 control characters (`U+0000..U+0008`, `U+000B..U+000C`, `U+000E..U+001F`).
  - Every `<link href="...">` must validate as `https://` matching the vendor's `allowed_hosts` (falls back to `official_status_url` otherwise).
- **Deterministic `<id>` (RFC 4151 Tag URI):** Uses `tag:eyeeh.titanhold.ca,2026:incident:<slug>:<safe_vendor_id>:<state>` (max **`50`** most recent entries), where `<safe_vendor_id>` preserves only RFC 4151-safe characters (`[A-Za-z0-9._~-]{1,48}`) and otherwise substitutes the first `16` lowercase hex characters of `SHA-256(vendor_incident_id)` so spaces, colons, slashes, or Unicode never emit malformed URIs. Including `:<state>` is **intentional** so Atom readers emit a new alert entry on each incident lifecycle transition (`investigating` -> `identified` -> `monitoring` -> `resolved`); omitting `:<state>` would update an existing entry silently in place instead of notifying subscribers.

```xml
<?xml version="1.0" encoding="utf-8"?>
<feed xmlns="http://www.w3.org/2005/Atom" xml:lang="en-CA">
  <id>tag:eyeeh.titanhold.ca,2026:feed</id>
  <title>EyeEh — Canadian Business Service Status</title>
  <subtitle type="text">Official vendor incidents affecting 20 polled cloud, identity, payment, and network services in Canada.</subtitle>
  <updated>2026-12-19T23:54:04Z</updated>
  <link rel="self" type="application/atom+xml" href="https://eyeeh-data.titanhold.ca/feed.xml"/>
  <link rel="alternate" type="text/html" href="https://eyeeh.titanhold.ca/"/>
  <author>
    <name>EyeEh by TitanHold</name>
    <uri>https://eyeeh.titanhold.ca/</uri>
  </author>
  <entry>
    <id>tag:eyeeh.titanhold.ca,2026:incident:cloudflare:sp-7m4k9x2p:monitoring</id>
    <title type="text">[PARTIAL OUTAGE · CA] Cloudflare: Toronto (YYZ) Partial Re-routing</title>
    <updated>2026-12-19T23:50:00Z</updated>
    <published>2026-12-19T23:39:11Z</published>
    <link rel="alternate" type="text/html" href="https://www.cloudflarestatus.com/incidents/7m4k9x2p"/>
    <category term="partial_outage" label="Partial outage"/>
    <summary type="text">Status: monitoring. Regions: YYZ. Traffic in YYZ is temporarily re-routed through neighboring North American locations while edge maintenance completes.</summary>
  </entry>
</feed>
```

---

## 4. Accessible Shields-Compatible SVG Badge Contract (`/badges/<slug>.svg`)

All `33` badge paths (`/badges/<slug>.svg`) emit pure static XML generated strictly from **hardcoded vendor display names** and **fixed canonical status enum labels/colors** (`E7`, `E10`). Zero upstream text, zero timestamps, zero `<script>`, zero `<foreignObject>`, zero external URLs or webfonts, and zero `on*` event attributes.

- **Headers:** `Content-Type: image/svg+xml; charset=utf-8` · `Content-Security-Policy: default-src 'none'; sandbox` · `X-Content-Type-Options: nosniff` · `Cross-Origin-Resource-Policy: cross-origin` · `Access-Control-Allow-Origin: *` · `Cache-Control: public, max-age=300, stale-while-revalidate=900, stale-if-error=86400`.
- **Width Formula:** Deterministic integer approximation using `Verdana 11px` metrics (`labelWidth = Math.ceil(displayName.length * 6.5) + 14`; `valueWidth = Math.ceil(statusLabel.length * 6.4) + 14`; `totalWidth = labelWidth + valueWidth`). Never depends on runtime canvas/font measurement.
- **`official_link_only` Badges:** Render neutral slate `#334155` with label `See vendor` — never red or amber.

```xml
<svg xmlns="http://www.w3.org/2000/svg" width="164" height="20" role="img" aria-labelledby="eyeeh-title-cloudflare">
  <title id="eyeeh-title-cloudflare">Cloudflare status: Operational</title>
  <rect width="79" height="20" rx="3" fill="#1e293b"/>
  <rect x="79" width="85" height="20" rx="3" fill="#15803d"/>
  <rect x="79" width="4" height="20" fill="#15803d"/>
  <g fill="#ffffff" text-anchor="middle" font-family="Verdana,Geneva,DejaVu Sans,sans-serif" font-size="11">
    <text x="39.5" y="14">Cloudflare</text>
    <text x="121.5" y="14">Operational</text>
  </g>
</svg>
```

**Embed Snippets (GitHub Camo Compatible):**
```markdown
[![Cloudflare Status](https://eyeeh-data.titanhold.ca/badges/cloudflare.svg)](https://eyeeh.titanhold.ca/#service-cloudflare)
```
```html
<a href="https://eyeeh.titanhold.ca/#service-cloudflare" rel="noopener noreferrer">
  <img src="https://eyeeh-data.titanhold.ca/badges/cloudflare.svg" alt="Cloudflare status" loading="lazy">
</a>
```

---

## 5. `eyeeh.titanhold.ca` Pure-Static Dashboard UX/UI & WCAG 2.2 AA Specification

### 5.1 Page Layout Hierarchy & Semantic Landmarks

```text
+-----------------------------------------------------------------------------+
| [Skip to main content]                                                      |
| <header>  EyeEh   Canadian Business Service Status     [Feed/Badges] [Refresh]|
|   [Global Canadian Operational Banner - aria-live="polite"]                 |
|   Last snapshot: 2026-12-19 23:54 UTC (2m ago) · Next check in ~54s         |
|   [CONDITIONAL: Stale-Data Warning Banner (>15m since generated_at)]        |
+-----------------------------------------------------------------------------+
| <main id="main">                                                            |
|   <section aria-label="Filters">                                            |
|     [Search input] [Category select] [Status pills] [CA regions only toggle]|
|   </section>                                                                |
|   <section aria-labelledby="active-incidents-h"> (hidden if 0 active)       |
|     Active Incident Cards (severity badge, CA chip, [Details] drawer btn)   |
|   </section>                                                                |
|   <section aria-labelledby="services-h"> (6 Category Cards / Grid)          |
|     Each row: Status icon+label | Name & CA focus | 24h bar | [Badge] [Link]|
|   </section>                                                                |
|   <section aria-labelledby="disclosures-h">                                 |
|     Non-Affiliation · Cookieless Analytics · Public JSON/Atom · Contact     |
|   </section>                                                                |
+-----------------------------------------------------------------------------+
| <dialog id="incident-drawer">  (Keyboard trap, Esc closes, focus restored)  |
| <dialog id="share-dialog">     (Copy Badge MD/HTML/SVG, Atom /feed.xml)     |
+-----------------------------------------------------------------------------+
| <footer>  EyeEh · MIT License © 2026 Andrew Paolucci · security@titanhold.ca|
+-----------------------------------------------------------------------------+
```

### 5.2 Core UX Components

- **Global Canadian Operational Banner (`role="status"`, `aria-live="polite"`):**
  - Priority order: (1) Canadian-impacting `major_outage` -> (2) Canadian-impacting `partial_outage` -> (3) non-CA `major_outage`/`partial_outage` (labeled explicitly as global/non-CA) -> (4) `degraded` -> (5) `maintenance` -> (6) all `20` polled services `operational` (with note: `13` services link to official vendor pages).
  - Never turns red solely because `unknown` or `link_only` services exist.
- **Stale-Data `> 15m` Warning Banner (`role="alert"`):**
  - Triggered whenever `Date.now() - Date.parse(snapshot.generated_at) > 900_000` (`15` min = `2.5×` the `6m` poll cycle).
  - Displays exact age (e.g., `"Snapshot is 22 minutes old — poller may be delayed or rate-limited; statuses reflect last verified data"`).
  - Never fabricates fake vendor outages; handles negative client clock skew cleanly (suppresses stale alert if `delta < 0`).
- **Category, Status & Canadian-Region Filter Controls:**
  - Category `<select>` (`All 6 categories`, plus each exact category name from `config/services.json`).
  - Status toggle pills (`All`, `Issues`, `Maintenance`, `Operational`, `Unknown`, `See vendor`) with `aria-pressed="true|false"` and live match count.
  - `"Canadian regions only"` toggle (`filter.caOnly`): shows services where `region_filters.length > 0` or `ca_impacted === true`.
  - Case-insensitive client-side search across `display_name`, `slug`, `canadian_focus`, and `region_filters`. Zero server requests!
  - Optional **hash** state (`#category=payments&status=issues`) — never query strings, keeping edge cache hits at `100%`.
  - Empty-results state shows a clear `"No services match your filters"` message with a single `"Reset filters"` button.
- **Keyboard-Accessible Incident Detail Drawer (`<dialog id="incident-drawer">`):**
  - Native HTML `<dialog>` opened via `showModal()` (built-in top-layer backdrop + keyboard focus containment + `Escape` dismissal).
  - Restores focus to the originating trigger button on `close`.
  - Displays sanitized plain-text `title`, `summary`, `impact`, `status`, affected `regions[]`, UTC + local-formatted timestamps, and one validated external vendor link (`rel="noopener noreferrer"`).
- **Copy-Badge & RSS Subscription Dialog (`<dialog id="share-dialog">`):**
  - Triggered globally (`Feed & Badges`) or per service row (`Badge` button).
  - Provides read-only `<input>` / `<textarea>` snippets for: (a) Markdown badge, (b) HTML `<img>` badge, (c) raw `/badges/<slug>.svg` URL, (d) `/feed.xml` Atom feed, (e) `/v1/status.json`.
  - `Copy` buttons call `navigator.clipboard.writeText(...)` with fallback `input.select()` if clipboard permission is unavailable, announcing `"Copied to clipboard"` via an `aria-live="polite"` region.

### 5.3 Light / Dark `prefers-color-scheme` CSS Tokens (WCAG 2.2 AA Verified)

Extends `site/assets/css/eyeeh.css` with zero external fonts and verified `>= 4.5:1` contrast ratios across all `32` foreground/background pairings (minimum measured ratio: `5.02:1` badge operational; `5.29:1` dark accent link on card):

```css
:root {
  color-scheme: light dark;
  --bg: #f8fafc;
  --fg: #0f172a;           /* 17.06:1 on --bg */
  --muted: #475569;        /* 7.58:1 on --card-bg */
  --card-bg: #ffffff;
  --border: #e2e8f0;
  --accent: #b91c1c;       /* 6.18:1 on --bg, 6.47:1 on --card-bg */
  --focus-ring: #1d4ed8;   /* 2px solid outline, 2px offset */

  --ok-bg: #dcfce7;        --ok-fg: #14532d;       /* 8.30:1 */
  --deg-bg: #fef3c7;       --deg-fg: #78350f;      /* 8.15:1 */
  --part-bg: #ffedd5;      --part-fg: #9a3412;     /* 6.38:1 */
  --maj-bg: #fee2e2;       --maj-fg: #991b1b;      /* 6.80:1 */
  --maint-bg: #dbeafe;     --maint-fg: #1e40af;    /* 7.15:1 */
  --unk-bg: #f1f5f9;       --unk-fg: #334155;      /* 9.45:1 */
  --link-bg: #e2e8f0;      --link-fg: #334155;     /* 8.40:1 */
}

@media (prefers-color-scheme: dark) {
  :root {
    --bg: #0f172a;
    --fg: #f1f5f9;         /* 16.30:1 on --bg */
    --muted: #94a3b8;      /* 5.71:1 on --card-bg */
    --card-bg: #1e293b;
    --border: #334155;
    --accent: #f87171;     /* 6.45:1 on --bg, 5.29:1 on --card-bg */
    --focus-ring: #60a5fa;

    --ok-bg: #052e16;      --ok-fg: #bbf7d0;       /* 12.30:1 */
    --deg-bg: #451a03;     --deg-fg: #fde68a;      /* 12.03:1 */
    --part-bg: #431407;    --part-fg: #fed7aa;     /* 11.56:1 */
    --maj-bg: #450a0a;     --maj-fg: #fecaca;      /* 11.16:1 */
    --maint-bg: #172554;   --maint-fg: #bfdbfe;    /* 10.34:1 */
    --unk-bg: #334155;     --unk-fg: #cbd5e1;      /* 6.97:1 */
    --link-bg: #334155;    --link-fg: #e2e8f0;     /* 8.40:1 */
  }
}

@media (prefers-reduced-motion: reduce) {
  * { animation-duration: 0.01ms !important; transition-duration: 0.01ms !important; }
}

:focus-visible { outline: 2px solid var(--focus-ring); outline-offset: 2px; }
button, select, input, a { min-height: 24px; min-width: 24px; } /* WCAG 2.2 SC 2.5.8 */
```

### 5.4 Zero-XSS DOM Component Contract (`site/assets/js/eyeeh.js`)

In Wave 1, `site/index.html` ships pure HTML/CSS with **zero `<script>` tags**. In Wave 3, `site/index.html` adds exactly **one** external script reference (`<script src="/assets/js/eyeeh.js" defer></script>`) — never inline JS and never inline event handlers — and `verify_repo.py` updates its static check solely to allow that single external file.

- **Allowed DOM APIs:** `document.createElement`, `document.createElementNS` (only for static hardcoded icon paths), `textContent`, `replaceChildren`, `setAttribute` (strictly excluding `on*` and `style` injection).
- **Forbidden Sinks (`E7`):** Zero `innerHTML`, `outerHTML`, `insertAdjacentHTML`, `document.write`, `eval`, `new Function`, `setTimeout(string)`, or `javascript:`/`data:` URLs.

```js
// Minimal Zero-XSS DOM & URL helpers (contract for Wave 3 eyeeh.js)
function el(tag, attrs = {}, children = []) {
  const node = document.createElement(tag);
  for (const [key, val] of Object.entries(attrs)) {
    const k = key.toLowerCase();
    if (val == null || k.startsWith("on") || k === "style" || k === "srcdoc") continue;
    if (k === "href" || k === "src" || k === "action" || k === "formaction" || k === "xlink:href") {
      const s = String(val);
      if (k === "href" && /^#[A-Za-z0-9._-]+$/.test(s)) {
        node.setAttribute(key, s);
        continue;
      }
      const checked = safeHttpsUrl(s);
      if (!checked) continue;
      node.setAttribute(key, checked);
      continue;
    }
    node.setAttribute(key, String(val));
  }
  for (const child of children) {
    if (child == null) continue;
    node.append(typeof child === "string" ? document.createTextNode(child) : child);
  }
  return node;
}

function safeHttpsUrl(raw, allowedHosts) {
  try {
    const parsed = new URL(String(raw));
    if (parsed.protocol !== "https:") return null;
    if (parsed.username || parsed.password) return null;
    if (parsed.port !== "" && parsed.port !== "443") return null;
    if (allowedHosts) {
      const list = Array.isArray(allowedHosts) ? allowedHosts : [allowedHosts];
      const host = parsed.hostname.toLowerCase();
      if (!list.some((h) => h.toLowerCase() === host)) return null;
    }
    return parsed.href;
  } catch {
    return null;
  }
}
```

### 5.5 Jittered Client Polling State Machine (`E9`)

- **Simple `GET` Only:** `fetch("https://eyeeh-data.titanhold.ca/v1/status.json", { method: "GET", credentials: "omit", mode: "cors" })` — zero custom headers, zero `OPTIONS` preflights.
- **Polling Interval:** `60_000 + Math.floor(Math.random() * 15_001)` ms (`60–75s` jitter prevents thundering herds at minute boundaries).
- **Tab Visibility Pause:** Pauses scheduled timer when `document.hidden === true`; resumes on `visibilitychange` (fetches immediately if `elapsed >= 60_000 ms`, otherwise waits remaining jittered window).
- **Error Backoff:** Preserves last-known-good DOM and retries at `30s -> 60s -> 120s -> 300s` (+ `0–15s` jitter). Manual refresh button enforces a `10s` client cooldown.

```mermaid
stateDiagram-v2
    [*] --> Fetching
    Fetching --> IdleWait: "HTTP 200 & schema valid (reset backoff; render + check >15m stale)"
    Fetching --> ErrorBackoff: "Network error / non-200 / bad JSON (keep last good DOM)"
    IdleWait --> PausedHidden: "document.hidden == true"
    IdleWait --> Fetching: "Timer fires (60s + 0..15s jitter) or manual refresh (>=10s cooldown)"
    ErrorBackoff --> PausedHidden: "document.hidden == true"
    ErrorBackoff --> Fetching: "Backoff fires (30s -> 60s -> 120s -> 300s + jitter)"
    PausedHidden --> Fetching: "Tab visible & elapsed >= 60s"
    PausedHidden --> IdleWait: "Tab visible & elapsed < 60s"
```

### 5.6 Accessibility, Privacy & Legal Disclosures Checklist

- **WCAG 2.2 AA:** Semantic landmarks (`header`, `main`, `footer`, `section`, `dialog`), skip link, `>= 4.5:1` text contrast in both color schemes, non-color icon + text label on every status indicator, `:focus-visible` `2px` ring, `>= 24×24px` interactive target size (SC 2.5.8), `prefers-reduced-motion` support, and keyboard-trapped native `<dialog>` drawers.
- **Non-Affiliation (`E10`):** Explicit notice stating EyeEh is an independent aggregator operated by TitanHold, all trademarks belong to their respective owners, no vendor logos are redistributed, and `official_link_only` vendors are never probed.
- **Privacy (`E9`):** Cookieless Cloudflare Web Analytics (`auto_install: false` site, zero tracking cookies, zero personal data collected); external status links use `rel="noopener noreferrer"` and `Referrer-Policy: no-referrer`.
- **Contact (`E10`):** Security and operational inquiries via `security@titanhold.ca` or `+1 (437) 332-1211` (Telegram `TitanHoldCA` / Signal).

## Schema v3 Delta (Direct Platform Probes & Network Metadata)

Starting in `schema_version: 3`, every service object in `/v1/status.json`, `/v1/catalog.json`, and `site/assets/data/catalog-fallback.json` includes:

- `adapter`: `"platform_probe"` or `"official_link_only"` (replaces `statuspage_v2`, `rss_atom`, and `custom_json`)
- `probe_endpoint`: HTTPS URL of the direct platform/API/OIDC/gateway probe (`null` for `official_link_only`)
- `probe_type`: `"oidc_discovery" | "api_health" | "api_auth_gateway" | "service_ping" | "auth_portal" | null`
- `probe_docs_url`: Official vendor documentation URL for the probed endpoint (`null` if none)
- `latency_ms` / `http_status` (on `/v1/status.json` only): Last observed round-trip latency in ms and HTTP status code from `service_state.last_latency_ms` and `service_state.last_http_status`
- `network`: `{ service_hosts[], asns[{ asn, holder, role }], ip_ranges_url, ip_ranges_docs_url, observed_prefixes[], authoritative_ns[], dns_cert_targets[], bgp_monitor_ready }`
- Internal fields stripped from all public artifacts: `shard`, `allowed_hosts`, `probe_config`, `notes`.

All `39` R2 object keys and RFC 9111 `Cache-Control` headers remain unchanged. The Zero-XSS dashboard displays probe host/HTTP/latency + ASN chips on cards, allows searching by ASN (`AS812` / `812`), prefix, or hostname, and renders a dedicated **Network, BGP & DNS Metadata** section inside the native `<dialog>` service detail drawer.

## Schema v4 Delta (Dual-Signal Advisories, Workers AI & Breaches)

- `schema_version: 4` adds `"/v1/breaches.json"` (`40` allowlisted paths total on `eyeeh-data.titanhold.ca`).
- Incidents in `/v1/status.json` and `/v1/incidents.json` include `source: "platform_probe" | "vendor_advisory"` and `ai_analysis` (`{ summary, likely_layer, canadian_smb_impact, mitigations, model, analyzed_at, source_hash } | null`).
- Services expose `has_vendor_advisory_feed: boolean` and `active_advisories_count: number` (internal `advisory_config` is strictly stripped).
- `/v1/breaches.json` emits `{ schema_version: 4, generated_at, attribution_notice, sources[], counts, breaches[] }` with mandatory CC BY 4.0 attribution hyperlink to `https://haveibeenpwned.com`.

### Dedicated `/breaches/` Page & 8-Source Expansion (2026-12-20)

- Moved breaches & cyber advisories to dedicated pure-static page `https://eyeeh.titanhold.ca/breaches/` (`site/breaches/index.html` + `site/assets/js/breaches.js?v=5`), linked from shared header nav on both `/` and `/breaches/`.
- Expanded `/v1/breaches.json` to **10 structured data-leak, ransomware, breach & cyber advisory feeds** (`cccs_alerts`, `oipc_ab`, `hibp_ca`, `ransomfeed_ca`, `ransomware_live`, `ransomlook_leaks`, `xposedornot_ca`, `databreaches`, `therecord`, `cisa_kev`; dropped Workers-blocked `bleepingcomputer`) with `verification` (`confirmed_breach` | `data_leak` | `ransomware_claim` | `regulator_notice` | `cyber_advisory` | `exploited_cve`), `is_canadian`, and cross-source `corroborated_by` deduplication (D1 migration `0005_leak_ransom_feeds.sql`).
- Syncs up to `4` due feeds/tick at `:00`–`:05` UTC (oldest-synced first) to remain well inside the Workers Free subrequest limit.
