# Security and Edge Hardening

## `titanhold.ca` Edge Coexistence (`ceh_*` Preservation)

EyeEh shares the `titanhold.ca` Cloudflare zone with existing hardened services. All zone-level changes MUST be applied via scoped single-zone `cloudflare-edge-hardening` configuration with:
1. Live ruleset backup to `~/backups/` before any mutation.
2. `guard_entrypoint_put` and `cf rulesets entrypoint replace --validate-only`.
3. **Never** add a 6th WAF rule or run bare `apply_hardening.py` / `build_blocklist.py`.
4. Preserve `ceh_waf_5` (`agy-ssh.titanhold.ca`), `intake.titanhold.ca`, `ops.titanhold.ca`, `mta-sts.titanhold.ca`, and `ceh_cfg_1..2`.

### Edge Controls for `eyeeh-data.titanhold.ca`

- **Query-String Cache-Busting Defense (`E4`):** `http_request_transform` strips all query strings on `eyeeh-data.titanhold.ca`, paired with Cache Rule Ignore Query String.
- **Random-Path `404` R2 Class B Shield (`E4`):** `ceh_waf_1` enforces `GET`/`HEAD` and an exact **39-path allowlist** (6 static artifacts + 33 `/badges/<slug>.svg`). Unknown paths are blocked at WAF Phase 1 with `0` R2 Class B reads. The expression is `< 1,500` characters.
- **`skip_hosts` in `ceh_waf_2..4`:** Allows legitimate RSS readers and GitHub Camo image proxies to fetch `/feed.xml` and `/badges/*.svg`.
- **`ceh_hdr_2` (ordered after `ceh_hdr_1`):** Sets `Cross-Origin-Resource-Policy: cross-origin`, `Access-Control-Allow-Origin: *`, `X-Content-Type-Options: nosniff`, `Content-Security-Policy: default-src 'none'; sandbox`, and `Referrer-Policy: no-referrer`.
- **Free-Tier Bot Fight Mode Caveat:** `site/_headers` reserves `'unsafe-inline'` in `script-src` strictly for `titanhold.ca` Bot Fight Mode JS detections.

## Upstream Fetch & Parser Quarantine (`E6`)

- Static HTTPS port-443 vendor allowlist (`allowed_hosts` in `config/services.json`).
- Reject IP literals, RFC 1918, link-local, and ULA addresses.
- `redirect: "manual"` with at most 1 allowlisted HTTPS hop.
- `<= 512 KB` streaming byte cap, zero auth/cookie headers, `User-Agent: EyeEh-StatusMonitor/1.0 (+https://eyeeh.titanhold.ca)`.
- `429` / `Retry-After` exponential backoff (`6m -> 18m -> 60m`).
- Linear non-DTD XML token parser capped at 20 entries per feed.

## Zero-XSS Output Pipeline (`E7`)

- Strip all HTML at ingestion into length-capped plain text (`title <= 160`, `summary <= 400`).
- Validate incident links match `https://` + vendor `allowed_hosts`.
- SVG badges render strictly from hardcoded vendor display names + fixed status enum.
- Atom `<summary type="text">` only (no raw `CDATA`).
- Dashboard UI uses `textContent` / `createElement` exclusively — zero `innerHTML`, `outerHTML`, or `insertAdjacentHTML`.
