# Implementation Roadmap and Runbook

## Execution Waves (`TitanHold-Cloudflare-agy`)

### Wave 1: Live Feed Probing & Infrastructure Provisioning
- Probe the `15` `wave1_probe_required: true` endpoints in `config/services.json` to confirm HTTP `200`, TLS, and schema shape.
- Provision Cloudflare D1 (`eyeeh-db`), R2 (`eyeeh-snapshots` with Custom Domain `eyeeh-data.titanhold.ca`, `r2.dev` disabled, `minTLS: "1.3"`, Smart Tiered Cache ON), and Pure-Static Pages (`eyeeh`, custom domain `eyeeh.titanhold.ca`).
- Apply `migrations/d1/0001_init.sql` to `eyeeh-db`.
- Generate `wrangler.deploy.jsonc` (gitignored) or pass `D1_DATABASE_ID` via environment variable; never commit raw IDs.
- Configure `\$1` Cloudflare account budget alert as R2 overage backstop.

### Wave 2: Route-less Sharded Poller & Unit Tests
- Implement `src/index.ts` adapters (`statuspage_v2`, `google_incidents_json`, `rss_atom`, `custom_json`, `official_link_and_reachability`), `quota_ledger` circuit breakers, and SHA-256 delta-gated R2 `put()`.
- Run `NODE_OPTIONS="--max-old-space-size=1536"` for TypeScript/Wrangler checks and `python3 -m unittest discover -s tests -v`.

### Wave 3: Pure-Static Dashboard UI & Artifacts
- Build accessible, zero-XSS (`textContent` / `createElement` only) dashboard in `site/` with `>= 60s` jittered polling and `document.hidden` pause.
- Publish `/v1/*.json`, `/feed.xml` (Atom), and `/badges/<slug>.svg` to `eyeeh-snapshots`.

### Wave 4: `titanhold.ca` Edge Hardening & Rollout
- Back up live `titanhold.ca` rulesets to `~/backups/`.
- Apply scoped single-zone `cloudflare-edge-hardening` (`http_request_transform` query strip, Cache Rule `respect_origin`, `ceh_waf_1` 39-path lock, `ceh_waf_2..4` `skip_hosts`, `ceh_hdr_2`) using `guard_entrypoint_put` and `cf rulesets entrypoint replace --validate-only`.
- Verify live probes: `https://eyeeh.titanhold.ca/`, `https://eyeeh-data.titanhold.ca/v1/status.json`, and `403` on unknown paths.

## Rollback Procedure

1. Restore `titanhold.ca` rulesets from `~/backups/` if any edge regression occurs.
2. Disable `eyeeh-poller` cron trigger if D1/R2 quotas approach thresholds.
