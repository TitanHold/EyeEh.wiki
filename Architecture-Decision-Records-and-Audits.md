# Architecture Decision Records and Audits

## Architecture Decision Records (`ADR-001`–`ADR-008`)

- **ADR-001 — Pure-Static Pages + R2 Custom Domain (`E1`):** Use pure-static Pages (`eyeeh.titanhold.ca`) and R2 Custom Domain (`eyeeh-data.titanhold.ca`) instead of Workers Static Assets. *Consequence:* `0` Worker invocations on public traffic.
- **ADR-002 — Route-less Single-Cron Poller (`E2`):** `eyeeh-poller` has `workersDev: false`, `previewUrls: false`, and 1 Cron (`*/2 * * * *`). *Consequence:* Account Cron count stays `4/5`.
- **ADR-003 — Deterministic 3-Shard Polling (`E3`):** `33` services across `3` shards (`11` per tick, 6-min cycle), max `4` concurrent fetches, `AbortSignal.timeout(4000)`, `body?.cancel()`. Rejects Cloudflare Workflows (`3,000` steps/day cap).
- **ADR-004 — RFC 9111 `Cache-Control` & `ceh_waf_1` 39-Path Shield (`E4`):** Omit `s-maxage` so `stale-while-revalidate` works; use `edge_ttl.mode: "respect_origin"`; block unknown paths at WAF Phase 1 (`0` R2 Class B reads).
- **ADR-005 — Coalesced D1 & `quota_ledger` (`E5`):** No raw per-poll rows; cap EyeEh at `<= 25k` D1 writes/day, `<= 500k` D1 reads/day, `<= 5k` R2 Class A/day.
- **ADR-006 — Upstream Fetch & Parser Quarantine (`E6`):** Static HTTPS-443 allowlist, `redirect: "manual"` max 1 hop, `<= 512 KB` stream cap, non-DTD XML parser.
- **ADR-007 — Zero-XSS Output Pipeline (`E7`):** Ingestion HTML strip, `textContent`/`createElement` only, SVG `CSP: default-src 'none'; sandbox`, Atom `<summary type="text">`.
- **ADR-008 — `titanhold.ca` Edge Coexistence (`E8`):** Scoped single-zone `cloudflare-edge-hardening` preserving `ceh_waf_5` (`agy-ssh`), `intake`, `ops`, `mta-sts`, and `ceh_cfg_1..2`.

## Multi-Gemini Planning Panel Consensus

- **Coordinator:** `Gemini Carbon (Medium)`
- **Panelists:** `Gemini Neon (High)` and `Gemini Helium (Low)`
- **Key Refinements Adopted:**
  - Corrected RFC 9111 `Cache-Control` by omitting `s-maxage` alongside `stale-while-revalidate`.
  - Added the exact 39-path `ceh_waf_1` allowlist on `eyeeh-data.titanhold.ca` to eliminate random-path `404` R2 Class B reads.

## Round-1 Cross-Family `Claude Opus / Sonnet` Pre-Wave-1 Audit Slot

Ready for `Phoebe` cross-verification before Wave 1 execution:
- [ ] Confirm `config/services.json` 33-service list and 11/11/11 shard balance.
- [ ] Confirm `ceh_waf_1` 39-path expression length `< 1,500` chars.
- [ ] Confirm `wrangler.jsonc` / `cloudflare.config.ts` have zero raw IDs and `workers_dev: false`.
- [ ] Confirm `migrations/d1/0001_init.sql` `quota_ledger` CHECK constraints (`25000`, `500000`, `5000`).
- [ ] Confirm zero protected-title occurrences, zero legacy phone numbers, and BOM-free UTF-8 + LF across all files.
