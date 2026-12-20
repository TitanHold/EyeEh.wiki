# Canadian Service Catalog (Schema v3)

EyeEh monitors **33 essential web services** for Canadian business operations across **3 deterministic shards of 11 services** (`*/2 * * * *` cron, `6`-minute full cycle).

Under **Schema v4**, EyeEh achieves **33/33 active coverage** with zero blank/`link_only` cards: `32` services are probed directly against publicly documented platform, API, OIDC discovery, or auth-gated gateway endpoints (`platform_probe`), while `rogers` (`AS812`) is actively monitored via RIPE NCC RIPEstat BGP route-announcement telemetry (`bgp_as_overview`, with `AS6327` and `AS3602` in network metadata). **`23`** services also carry dual-signal official vendor status-page advisory feeds (`source: "vendor_advisory"`), and every service retains its verified `official_status_url` visitor link and structured `network` metadata for BGP/route, DNS, and TLS certificate monitoring.

## Probe Summary

- **Total services:** `33` (`11` per shard: Shard `0`, Shard `1`, Shard `2`)
- **Direct `platform_probe` services:** `32` (`24` open `200` endpoints, `7` structured auth-gated `401`/`403` JSON/XML gateways, `1` federal auth portal `ams-sga.cra-arc.gc.ca`)
- **Actively monitored services:** `33` (`32` direct platform probes + `1` RIPEstat BGP route-announcement probe for `rogers` `AS812`; `AS6327`/`AS3602` in network metadata)
- **Dual-signal advisory feeds:** `23` (`+microsoft-365`, `+shopify`, `+okta`)
- **BGP-monitor-ready services:** `20` / `33` (own `origin`/`backbone` ASN or official machine-readable IP-range feed)
- **Subrequest budget (`E3`):** Max `24` worst-case subrequests per shard (Shard `0`: `10` probes, Shard `1`: `12` probes including AWS `ca-central-1` + `ca-west-1`, Shard `2`: `11` probes)

## Full 33-Service Matrix

| Shard | Slug | Service | Adapter / Probe Type | Direct Probe Endpoint | Expected | ASNs | Observed Prefix(es) | BGP Ready | Official Status Link |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `0` | `microsoft-365` | Microsoft 365 | `platform_probe` / `oidc_discovery` | `https://login.microsoftonline.com/common/v2.0/.well-known/openid-configuration` | HTTP 200, json, body check | `AS8075` (origin) | `20.184.0.0/13` | Yes | [Status](https://status.cloud.microsoft/) |
| `1` | `microsoft-azure` | Microsoft Azure | `platform_probe` / `api_health` | `https://management.azure.com/metadata/endpoints?api-version=2020-01-01` | HTTP 200, json, body check | `AS8075` (origin) | `4.144.0.0/12` | Yes | [Status](https://azure.status.microsoft/en-us/status) |
| `2` | `google-workspace` | Google Workspace | `platform_probe` / `oidc_discovery` | `https://accounts.google.com/.well-known/openid-configuration` | HTTP 200, json, body check | `AS15169` (origin) | `74.125.197.0/24` | Yes | [Status](https://www.google.com/appsstatus/dashboard/) |
| `1` | `google-cloud` | Google Cloud | `platform_probe` / `api_health` | `https://www.googleapis.com/discovery/v1/apis?name=compute&preferred=true` | HTTP 200, json, body check | `AS15169` (origin) | `172.217.115.0/24` | Yes | [Status](https://status.cloud.google.com/) |
| `1` | `aws` | Amazon Web Services (AWS) | `platform_probe` / `api_health` | `https://dynamodb.ca-central-1.amazonaws.com/`<br>`https://dynamodb.ca-west-1.amazonaws.com/` | HTTP 200, body check | `AS16509` (origin) | `35.71.119.0/24` | Yes | [Status](https://health.aws.amazon.com/health/status) |
| `2` | `cloudflare` | Cloudflare | `platform_probe` / `api_health` | `https://api.cloudflare.com/client/v4/ips` | HTTP 200, json, body check | `AS13335` (origin) | `104.19.192.0/20` | Yes | [Status](https://www.cloudflarestatus.com/) |
| `0` | `github` | GitHub | `platform_probe` / `service_ping` | `https://api.github.com/zen` | HTTP 200, text/plain | `AS36459` (origin) | `140.82.114.0/24` | Yes | [Status](https://www.githubstatus.com/) |
| `1` | `slack` | Slack | `platform_probe` / `api_health` | `https://slack.com/api/api.test` | HTTP 200, json, body check | `AS16509` (edge) | `13.227.246.0/24` | No | [Status](https://slack-status.com/) |
| `2` | `zoom` | Zoom | `platform_probe` / `oidc_discovery` | `https://zoom.us/.well-known/openid-configuration` | HTTP 200, json, body check | `AS209242` (edge), `AS30103` (origin) | `170.114.52.0/24` | Yes | [Status](https://www.zoomstatus.com/) |
| `0` | `atlassian` | Atlassian | `platform_probe` / `oidc_discovery` | `https://auth.atlassian.com/.well-known/openid-configuration` | HTTP 200, json, body check | `AS16509` (edge) | `13.227.180.0/24` | Yes | [Status](https://status.atlassian.com/) |
| `1` | `1password` | 1Password | `platform_probe` / `api_auth_gateway` | `https://my.1password.ca/api/v1/account` | HTTP 401, text/plain, body check | `AS16509` (origin) | `3.96.0.0/15` | No | [Status](https://status.1password.com/) |
| `2` | `okta` | Okta | `platform_probe` / `oidc_discovery` | `https://okta.okta.com/.well-known/openid-configuration` | HTTP 200, json, body check | `AS16509` (edge), `AS19745` (origin) | `13.248.160.0/20` | Yes | [Status](https://status.okta.com/) |
| `0` | `cisco-duo` | Cisco Duo | `platform_probe` / `api_health` | `https://api.duosecurity.com/auth/v2/ping` | HTTP 200, json, body check | `AS16509` (origin) | `54.241.160.0/19` | No | [Status](https://status.duo.com/) |
| `1` | `ubiquiti` | Ubiquiti (UniFi Cloud) | `platform_probe` / `api_auth_gateway` | `https://api.ui.com/v1/hosts` | HTTP 401, json, body check | `AS16509` (origin) | `44.224.0.0/11` | No | [Status](https://status.ui.com/) |
| `2` | `synology` | Synology | `platform_probe` / `service_ping` | `https://global.quickconnect.to/Serv.php` | HTTP 200, body check | `AS16509` (origin) | `184.32.0.0/14` | No | [Status](https://www.synology.com/en-ca/support/synology_service) |
| `0` | `ring` | Ring | `platform_probe` / `api_auth_gateway` | `https://oauth.ring.com/oauth/token` | HTTP 401/400, json, body check | `AS13335` (edge) | `104.19.240.0/20` | No | [Status](https://status.ring.com/) |
| `1` | `cisco-meraki` | Cisco Meraki | `platform_probe` / `api_auth_gateway` | `https://api.meraki.ca/api/v1/organizations` | HTTP 401, json, body check | `AS395831` (origin) | `209.206.51.0/24` | Yes | [Status](https://status.meraki.net/) |
| `2` | `clover` | Clover POS | `platform_probe` / `api_auth_gateway` | `https://api.clover.com/v3/merchants` | HTTP 401, json, body check | `AS396982` (byoip_origin) | `166.73.4.0/23` | No | [Status](https://status.clover.com/) |
| `0` | `shopify` | Shopify | `platform_probe` / `oidc_discovery` | `https://accounts.shopify.com/.well-known/openid-configuration` | HTTP 200, json, body check | `AS396982` (edge), `AS62679` (origin) | `34.128.128.0/17` | Yes | [Status](https://www.shopifystatus.com/) |
| `1` | `square` | Square POS | `platform_probe` / `oidc_discovery` | `https://connect.squareup.com/.well-known/openid-configuration` | HTTP 200, json, body check | `AS13335` (edge), `AS15211` (origin) | `172.66.0.0/22` | Yes | [Status](https://www.issquareup.com/canada) |
| `2` | `stripe` | Stripe | `platform_probe` / `api_health` | `https://api.stripe.com/healthcheck` | HTTP 200, body check | `AS16509` (byoip_origin) | `198.202.176.0/24` | Yes | [Status](https://status.stripe.com/) |
| `0` | `moneris` | Moneris | `platform_probe` / `api_auth_gateway` | `https://gateway.moneris.com/chkt/request/request.php` | HTTP 200, json, body check | `AS62881` (origin) | `23.249.200.0/23` | Yes | [Status](https://status.moneris.com/) |
| `1` | `interac` | Interac | `platform_probe` / `oidc_discovery` | `https://gateway.hub-verify.interac-id.ca/.well-known/openid-configuration` | HTTP 200, json, body check | `AS16509` (origin) | `16.52.0.0/16` | No | [Status](https://www.interac.ca/en/) |
| `2` | `intuit-quickbooks` | Intuit QuickBooks (Canada) | `platform_probe` / `oidc_discovery` | `https://developer.api.intuit.com/.well-known/openid_configuration` | HTTP 200, json, body check | `AS16509` (edge) | `32.188.0.0/14` | No | [Status](https://status.developer.intuit.com/) |
| `0` | `xero` | Xero | `platform_probe` / `oidc_discovery` | `https://identity.xero.com/.well-known/openid-configuration` | HTTP 200, json, body check | `AS20940` (edge) | `23.222.17.0/24` | No | [Status](https://status.xero.com/) |
| `0` | `wagepoint` | Wagepoint | `platform_probe` / `api_health` | `https://api.wagepoint.com/swagger.json` | HTTP 200, json, body check | `AS8075` (origin) | `150.171.0.0/16` | No | [Status](https://trust.wagepoint.com/) |
| `2` | `dayforce` | Dayforce | `platform_probe` / `oidc_discovery` | `https://dfid.dayforcehcm.com/.well-known/openid-configuration` | HTTP 200, json, body check | `AS21787` (origin) | `170.153.144.0/24` | Yes | [Status](https://www.dayforce.com/) |
| `0` | `rogers` | Rogers | `platform_probe` / `bgp_as_overview` | `https://stat.ripe.net/data/as-overview/data.json?resource=AS812&sourceapp=eyeeh-titanhold` | `200` | `AS812` (backbone), `AS6327` (backbone), `AS3602` (backbone), `AS21342` (dns) | `69.88.60.0/24`, `173.34.94.0/23`, `199.235.61.0/24` | Yes | [Status](https://www.rogers.com/support/outage) |
| `1` | `bell` | Bell Canada | `platform_probe` / `oidc_discovery` | `https://auth.bell.ca/.well-known/openid-configuration` | HTTP 200, json, body check | `AS577` (origin), `AS855` (backbone) | `184.150.84.0/23`, `47.55.249.0/24`, `204.101.0.0/16` | Yes | [Status](https://support.bell.ca/outage-check) |
| `2` | `telus` | Telus | `platform_probe` / `oidc_discovery` | `https://auth.telus.com/.well-known/openid-configuration` | HTTP 200, json, body check | `AS13335` (edge), `AS852` (backbone) | `104.18.40.0/24`, `207.194.224.0/22`, `142.35.129.0/24` | Yes | [Status](https://www.telus.com/en/support/article/telus-service-status) |
| `0` | `canada-post` | Canada Post | `platform_probe` / `api_auth_gateway` | `https://soa-gw.canadapost.ca/rs/ship/service` | HTTP 401, xml, body check | `AS16509` (edge) | `65.8.64.0/21` | No | [Status](https://www.canadapost-postescanada.ca/cpc/en/our-company/news-and-media/service-alerts.page) |
| `1` | `purolator` | Purolator | `platform_probe` / `api_auth_gateway` | `https://api.purolator.com/` | HTTP 403, json, body check | `AS16509` (edge) | `3.164.92.0/22` | No | [Status](https://www.purolator.com/en/support/service-alerts) |
| `2` | `cra` | CRA My Business Account | `platform_probe` / `auth_portal` | `https://ams-sga.cra-arc.gc.ca/` | HTTP 200, text/html, body check | `AS2675` (origin) | `198.103.206.0/24` | Yes | [Status](https://www.canada.ca/en/revenue-agency/services/e-services/cra-login-services.html) |

## Authoritative DNS & TLS Cert Targets

| Slug | Authoritative Nameservers | DNS / TLS Cert Target Hosts | Published IP Ranges |
| :--- | :--- | :--- | :--- |
| `microsoft-365` | `ns1-38.azure-dns.com`, `ns2-38.azure-dns.net`, `ns3-38.azure-dns.org`, `ns4-38.azure-dns.info` | `login.microsoftonline.com` | [Docs](https://learn.microsoft.com/en-us/microsoft-365/enterprise/urls-and-ip-address-ranges) |
| `microsoft-azure` | `ns1-39.azure-dns.com`, `ns2-39.azure-dns.net`, `ns3-39.azure-dns.org`, `ns4-39.azure-dns.info` | `management.azure.com` | [Docs](https://www.microsoft.com/en-us/download/details.aspx?id=56519) |
| `google-workspace` | `ns1.google.com`, `ns2.google.com`, `ns3.google.com`, `ns4.google.com` | `accounts.google.com` | [Feed](https://www.gstatic.com/ipranges/goog.json) / [Docs](https://support.google.com/a/answer/10026322) |
| `google-cloud` | `ns1.google.com`, `ns2.google.com`, `ns3.google.com`, `ns4.google.com` | `www.googleapis.com` | [Feed](https://www.gstatic.com/ipranges/cloud.json) / [Docs](https://cloud.google.com/vpc/docs/configure-private-google-access#ip-addr-defaults) |
| `aws` | `ns-27.awsdns-03.com`, `ns-967.awsdns-56.net`, `ns-1321.awsdns-37.org`, `ns-1670.awsdns-16.co.uk` | `dynamodb.ca-central-1.amazonaws.com`, `dynamodb.ca-west-1.amazonaws.com` | [Feed](https://ip-ranges.amazonaws.com/ip-ranges.json) / [Docs](https://docs.aws.amazon.com/vpc/latest/userguide/aws-ip-ranges.html) |
| `cloudflare` | `ns3.cloudflare.com`, `ns4.cloudflare.com`, `ns5.cloudflare.com`, `ns6.cloudflare.com` | `api.cloudflare.com` | [Feed](https://www.cloudflare.com/ips-v4) / [Docs](https://www.cloudflare.com/ips/) |
| `github` | `dns1.p08.nsone.net`, `dns2.p08.nsone.net`, `dns3.p08.nsone.net`, `dns4.p08.nsone.net` | `api.github.com` | [Feed](https://api.github.com/meta) / [Docs](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/about-githubs-ip-addresses) |
| `slack` | `ns-166.awsdns-20.com`, `ns-606.awsdns-11.net`, `ns-1493.awsdns-58.org`, `ns-1901.awsdns-45.co.uk` | `slack.com` | [Docs](https://slack.com/help/articles/360035635174-Manage-connection-issues-with-Slack) |
| `zoom` | `ns-387.awsdns-48.com`, `ns-888.awsdns-47.net`, `ns-1137.awsdns-14.org`, `ns-1772.awsdns-29.co.uk` | `zoom.us` | [Feed](https://assets.zoom.us/docs/ipranges/ZoomMeetings.txt) / [Docs](https://support.zoom.com/hc/en/article?id=zm_kb&sysparm_article=KB0060548) |
| `atlassian` | `ns-112.awsdns-14.com`, `ns-595.awsdns-10.net`, `ns-1388.awsdns-45.org`, `ns-2018.awsdns-60.co.uk` | `auth.atlassian.com` | [Feed](https://ip-ranges.atlassian.com/) / [Docs](https://support.atlassian.com/organization-administration/docs/ip-addresses-and-domains-for-atlassian-cloud-products/) |
| `1password` | `ns-401.awsdns-50.com`, `ns-652.awsdns-17.net`, `ns-1458.awsdns-54.org`, `ns-1926.awsdns-48.co.uk` | `my.1password.ca` | [Docs](https://support.1password.com/ports-domains/) |
| `okta` | `ns-285.awsdns-35.com`, `ns-684.awsdns-21.net`, `ns-1459.awsdns-54.org`, `ns-1563.awsdns-03.co.uk` | `okta.okta.com` | [Feed](https://s3.amazonaws.com/okta-ip-ranges/ip_ranges.json) / [Docs](https://help.okta.com/en-us/content/topics/security/ip-address-allow-listing.htm) |
| `cisco-duo` | `ns-272.awsdns-34.com`, `ns-896.awsdns-48.net`, `ns-1271.awsdns-30.org`, `ns-1600.awsdns-08.co.uk` | `api.duosecurity.com` | [Docs](https://help.duo.com/s/article/1337) |
| `ubiquiti` | `ns-277.awsdns-34.com`, `ns-656.awsdns-18.net`, `ns-1469.awsdns-55.org`, `ns-1849.awsdns-39.co.uk` | `api.ui.com` | [Docs](https://help.ui.com/hc/en-us/articles/218506997) |
| `synology` | `ns-55.awsdns-06.com`, `ns-597.awsdns-10.net`, `ns-1412.awsdns-48.org`, `ns-1987.awsdns-56.co.uk` | `global.quickconnect.to` | [Docs](https://kb.synology.com/en-ca/DSM/tutorial/What_network_ports_are_used_by_Synology_services) |
| `ring` | `ns-385.awsdns-48.com`, `ns-844.awsdns-41.net`, `ns-1163.awsdns-17.org`, `ns-1599.awsdns-07.co.uk` | `oauth.ring.com` | — |
| `cisco-meraki` | `ns-89.awsdns-11.com`, `ns-745.awsdns-29.net`, `ns-1077.awsdns-06.org`, `ns-1866.awsdns-41.co.uk` | `api.meraki.ca` | [Docs](https://documentation.meraki.com/General_Administration/Other_Topics/Upstream_Firewall_Rules_for_Cloud_Connectivity) |
| `clover` | `dns1.p07.nsone.net`, `dns2.p07.nsone.net`, `ns1.p201.dns.oraclecloud.net`, `ns2.p201.dns.oraclecloud.net` | `api.clover.com` | [Docs](https://docs.clover.com/dev/docs/allowlisting-clover-domains) |
| `shopify` | `gold.foundationdns.com`, `gold.foundationdns.net`, `gold.foundationdns.org` | `accounts.shopify.com` | [Docs](https://help.shopify.com/en/manual/domains/add-a-domain/connecting-domains/connect-domain-manual) |
| `square` | `ns-311.awsdns-38.com`, `ns-810.awsdns-37.net`, `ns-1248.awsdns-28.org`, `ns-1816.awsdns-35.co.uk` | `connect.squareup.com` | [Docs](https://developer.squareup.com/docs/build-basics/general-considerations/allowlist) |
| `stripe` | `ns-423.awsdns-52.com`, `ns-705.awsdns-24.net`, `ns-1087.awsdns-07.org`, `ns-1882.awsdns-43.co.uk` | `api.stripe.com` | [Feed](https://stripe.com/files/ips/ips_api.json) / [Docs](https://docs.stripe.com/ips) |
| `moneris` | `a1-28.akam.net`, `a11-65.akam.net`, `a12-65.akam.net`, `a16-65.akam.net` | `gateway.moneris.com` | [Docs](https://developer.moneris.com/) |
| `interac` | `ns1-08.azure-dns.com`, `ns2-08.azure-dns.net`, `ns3-08.azure-dns.org`, `ns4-08.azure-dns.info` | `gateway.hub-verify.interac-id.ca` | — |
| `intuit-quickbooks` | `a1-182.akam.net`, `a11-64.akam.net`, `a18-64.akam.net`, `a24-67.akam.net` | `developer.api.intuit.com` | [Docs](https://developer.intuit.com/) |
| `xero` | `ns-90.awsdns-11.com`, `ns-983.awsdns-58.net`, `ns-1391.awsdns-45.org`, `ns-1911.awsdns-46.co.uk` | `identity.xero.com` | [Docs](https://developer.xero.com/) |
| `wagepoint` | `maria.ns.cloudflare.com`, `plato.ns.cloudflare.com` | `api.wagepoint.com` | — |
| `dayforce` | `ns1-06.azure-dns.com`, `ns2-06.azure-dns.net`, `ns3-06.azure-dns.org`, `ns4-06.azure-dns.info` | `dfid.dayforcehcm.com` | — |
| `rogers` | `ns-a1.rogers.com`, `ns-a3.rogers.com`, `ns-a6.rogers.com`, `ns-a8.rogers.com` | `ciam.rogers.com`, `www.rogers.com` | [Docs](https://www.peeringdb.com/asn/812) |
| `bell` | `mtl02vnszs07.srvr.bell.ca`, `mtl02vnszs08.srvr.bell.ca`, `tor63vnszp07.srvr.bell.ca`, `tor63vnszp08.srvr.bell.ca` | `auth.bell.ca` | [Docs](https://www.peeringdb.com/asn/577) |
| `telus` | `dns40.telus.ca`, `dns40.telus.com` | `auth.telus.com` | [Docs](https://www.peeringdb.com/asn/852) |
| `canada-post` | `ns-453.awsdns-56.com`, `ns-546.awsdns-04.net`, `ns-1230.awsdns-25.org`, `ns-1674.awsdns-17.co.uk` | `soa-gw.canadapost.ca` | — |
| `purolator` | `ns-99.awsdns-12.com`, `ns-667.awsdns-19.net`, `ns-1213.awsdns-23.org`, `ns-1934.awsdns-49.co.uk` | `api.purolator.com` | — |
| `cra` | `ns1.d-zone.ca`, `ns2.d-zone.ca`, `ns10.ent.global.gc.ca`, `ns11.ent.global.gc.ca` | `ams-sga.cra-arc.gc.ca` | [Docs](https://www.peeringdb.com/asn/2675) |

## Anti-WAF False-Positive Rules

Any `platform_probe` endpoint whose `expect_status` includes `401` or `403` **must** declare `expect_content_type` or `expect_body_contains` (enforced by both `src/catalog.ts` and `scripts/verify_repo.py`). Generic CDN/WAF HTML `403` challenge pages fail the assertion loudly instead of reporting healthy.

## Status-Page & Homepage Exclusion Rules

`scripts/verify_repo.py` forbids `probe_config.url` or `secondary_url` from:
- Matching `official_status_url`
- Targeting `status.*`, `statuspage.io`, `status.io`, `cloudflarestatus.com`, `githubstatus.com`, `slack-status.com`, `zoomstatus.com`, `shopifystatus.com`, `issquareup.com`, `statusgator`, `instatus`, or `betterstack`
- Targeting a bare `www.` marketing homepage (`/`)

## Flap-Resistant Outage & Incident Ladder

- `HTTP 429` rate limit: preserves prior status, sets exponential backoff (`6m -> 18m -> 60m`), never opens an outage (`E10`).
- Healthy response with latency `> degraded_latency_ms` (`2500 ms`): sets `degraded` without opening an incident.
- `1st` consecutive failure: sets `degraded`, `incidents_authoritative: false` (no incident opened on a single blip).
- `2nd+` consecutive failure: sets `partial_outage` (if dual-region target still has a healthy region, e.g., AWS `ca-central-1` down while `ca-west-1` passes) or `major_outage` (all targets down), and upserts a deterministic EyeEh-observed incident (`<slug>:probe-<epoch_minute>`).
- Recovery (`operational`): resets `consecutive_failures = 0` and auto-resolves the open EyeEh-observed incident in D1.

## Related Pages

- [Architecture & Quota Design](Architecture-and-Quota-Design)
- [UI & Data Contracts](UI-and-Data-Contracts)
- [Security & Edge Hardening](Security-and-Edge-Hardening)
- [Implementation Roadmap & Runbook](Implementation-Roadmap-and-Runbook)
- [Architecture Decision Records & Audits](Architecture-Decision-Records-and-Audits)
