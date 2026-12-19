# Canadian Service Catalog

EyeEh monitors **33 essential web services** across **6 categories**, evenly distributed across **3 deterministic shards** (`11` services per shard, `6`-minute full cycle).

## Shard Schedule & Region Filters

| # | Slug | Display Name | Category | Shard | Adapter | Canadian Region Filters | Wave 1 Probe |
| :-: | :--- | :--- | :--- | :-: | :--- | :--- | :-: |
| 1 | `microsoft-365` | Microsoft 365 | Productivity, Cloud & Identity | 0 | `official_link_and_reachability` | — | No |
| 2 | `microsoft-azure` | Microsoft Azure | Productivity, Cloud & Identity | 1 | `rss_atom` | `Canada Central`, `Canada East`, `Americas` | No |
| 3 | `google-workspace` | Google Workspace | Productivity, Cloud & Identity | 2 | `google_incidents_json` | — | Yes |
| 4 | `google-cloud` | Google Cloud | Productivity, Cloud & Identity | 0 | `google_incidents_json` | `northamerica-northeast1`, `northamerica-northeast2` | Yes |
| 5 | `aws` | Amazon Web Services (AWS) | Productivity, Cloud & Identity | 1 | `rss_atom` | `ca-central-1`, `ca-west-1` | Yes |
| 6 | `cloudflare` | Cloudflare | Productivity, Cloud & Identity | 2 | `statuspage_v2` | `YYZ`, `YUL`, `YVR`, `YYC`, `YOW`, `YWG`, `YHZ` | Yes |
| 7 | `github` | GitHub | Productivity, Cloud & Identity | 0 | `statuspage_v2` | — | Yes |
| 8 | `slack` | Slack | Productivity, Cloud & Identity | 1 | `custom_json` | — | No |
| 9 | `zoom` | Zoom | Productivity, Cloud & Identity | 2 | `statuspage_v2` | — | Yes |
| 10 | `atlassian` | Atlassian | Productivity, Cloud & Identity | 0 | `statuspage_v2` | — | Yes |
| 11 | `1password` | 1Password | Productivity, Cloud & Identity | 1 | `statuspage_v2` | `1password.ca`, `Canada` | Yes |
| 12 | `okta` | Okta | Productivity, Cloud & Identity | 2 | `official_link_and_reachability` | — | Yes |
| 13 | `cisco-duo` | Cisco Duo | Productivity, Cloud & Identity | 0 | `statuspage_v2` | — | Yes |
| 14 | `ubiquiti` | Ubiquiti (UniFi Cloud) | Network, Storage & Physical Security | 1 | `statuspage_v2` | — | No |
| 15 | `synology` | Synology | Network, Storage & Physical Security | 2 | `statuspage_v2` | — | Yes |
| 16 | `ring` | Ring | Network, Storage & Physical Security | 0 | `statuspage_v2` | — | Yes |
| 17 | `cisco-meraki` | Cisco Meraki | Network, Storage & Physical Security | 1 | `statuspage_v2` | — | Yes |
| 18 | `clover` | Clover POS | Canadian POS, Payments & E-Commerce | 2 | `statuspage_v2` | — | No |
| 19 | `shopify` | Shopify | Canadian POS, Payments & E-Commerce | 0 | `official_link_and_reachability` | — | No |
| 20 | `square` | Square POS | Canadian POS, Payments & E-Commerce | 1 | `statuspage_v2` | `Canada` | No |
| 21 | `stripe` | Stripe | Canadian POS, Payments & E-Commerce | 2 | `statuspage_v2` | — | Yes |
| 22 | `moneris` | Moneris | Canadian POS, Payments & E-Commerce | 0 | `statuspage_v2` | — | Yes |
| 23 | `interac` | Interac | Canadian POS, Payments & E-Commerce | 1 | `official_link_and_reachability` | — | No |
| 24 | `intuit-quickbooks` | Intuit QuickBooks (Canada) | Canadian Accounting, Payroll & HR | 2 | `statuspage_v2` | — | No |
| 25 | `xero` | Xero | Canadian Accounting, Payroll & HR | 0 | `statuspage_v2` | — | No |
| 26 | `wagepoint` | Wagepoint | Canadian Accounting, Payroll & HR | 1 | `official_link_and_reachability` | — | No |
| 27 | `dayforce` | Dayforce | Canadian Accounting, Payroll & HR | 2 | `official_link_and_reachability` | — | No |
| 28 | `rogers` | Rogers | Canadian Telecom & ISP Backbones | 0 | `official_link_and_reachability` | — | No |
| 29 | `bell` | Bell Canada | Canadian Telecom & ISP Backbones | 1 | `official_link_and_reachability` | — | No |
| 30 | `telus` | Telus | Canadian Telecom & ISP Backbones | 2 | `official_link_and_reachability` | — | No |
| 31 | `canada-post` | Canada Post | Canadian Shipping, Logistics & Gov Portals | 0 | `official_link_and_reachability` | — | No |
| 32 | `purolator` | Purolator | Canadian Shipping, Logistics & Gov Portals | 1 | `official_link_and_reachability` | — | No |
| 33 | `cra` | CRA My Business Account | Canadian Shipping, Logistics & Gov Portals | 2 | `official_link_and_reachability` | — | No |

## Attribution & Non-Scraping Policy (`E10`)

- Only official vendor status feeds or honest `official_link_and_reachability` checks are used.
- Zero Downdetector or third-party aggregator scraping.
- No redistributed vendor logos.
