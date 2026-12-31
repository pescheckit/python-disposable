# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-31 02:26 UTC**.*  
*Last DNS snapshot: **2026-12-31T02:26:24+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 113,585 |
| `domains_strict.txt` | 114,651 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **122,200** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 62,108 | 50.8% |
| A_ONLY | 6,446 | 5.3% |
| NXDOMAIN | 43,824 | 35.9% |
| NO_RECORDS | 1,081 | 0.9% |
| TIMEOUT | 8,741 | 7.2% |

**68,554 domains are mail-reachable today** (56.1%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 9994 | 10526 |  |
| `email.chatgpt.org.uk` | 4507 | 4520 |  |
| `route1.mx.cloudflare.net` | 3190 | 3525 | yes |
| `route2.mx.cloudflare.net` | 3189 | 3524 | yes |
| `route3.mx.cloudflare.net` | 3188 | 3523 | yes |
| `mail.wabblywabble.com` | 2100 | 2100 |  |
| `mail.wallywatts.com` | 2099 | 2099 |  |
| `park-mx.above.com` | 1531 | 1918 | yes |
| `aero4.unstablemail.com` | 1322 | 1329 |  |
| `srv4.unstablemail.com` | 1320 | 1327 |  |
| `mx4.beavis99.com` | 1290 | 1290 |  |
| `mx4.beavis99.net` | 1289 | 1289 |  |
| `aspmx.l.google.com` | 987 | 1083 | yes |
| `alt1.aspmx.l.google.com` | 969 | 1062 | yes |
| `alt2.aspmx.l.google.com` | 965 | 1056 | yes |
| `eforward1.registrar-servers.com` | 885 | 958 | yes |
| `eforward2.registrar-servers.com` | 885 | 958 | yes |
| `eforward3.registrar-servers.com` | 885 | 958 | yes |
| `eforward4.registrar-servers.com` | 885 | 958 | yes |
| `eforward5.registrar-servers.com` | 885 | 958 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 9994 | 10526 |
| `email.chatgpt.org.uk` | 4507 | 4520 |
| `mail.wabblywabble.com` | 2100 | 2100 |
| `mail.wallywatts.com` | 2099 | 2099 |
| `aero4.unstablemail.com` | 1322 | 1329 |
| `srv4.unstablemail.com` | 1320 | 1327 |
| `mx4.beavis99.com` | 1290 | 1290 |
| `mx4.beavis99.net` | 1289 | 1289 |
| `emailfake.com` | 878 | 893 |
| `smtp.yopmail.com` | 494 | 507 |
| `mx.emlhub.com` | 477 | 477 |
| `mx156.hostedmxserver.com` | 375 | 577 |
| `mx.emltmp.com` | 360 | 360 |
| `mx.spymail.one` | 360 | 360 |
| `tinyhost.shop` | 357 | 357 |
| `mx2-hosting.jellyfish.systems` | 347 | 368 |
| `mx3-hosting.jellyfish.systems` | 347 | 368 |
| `mx1-hosting.jellyfish.systems` | 346 | 367 |
| `mail.h-email.net` | 345 | 414 |
| `mx.emlpro.com` | 343 | 343 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 11053 | 11591 |
| `158.101.127.66` | 4752 | 4753 |
| `162.159.205.11` | 3190 | 3513 |
| `162.159.205.12` | 3190 | 3513 |
| `162.159.205.13` | 3190 | 3513 |
| `162.159.205.17` | 3190 | 3516 |
| `162.159.205.18` | 3190 | 3516 |
| `162.159.205.19` | 3190 | 3516 |
| `162.159.205.23` | 3184 | 3509 |
| `162.159.205.24` | 3184 | 3509 |
| `162.159.205.25` | 3184 | 3509 |
| `78.47.124.133` | 2663 | 2663 |
| `94.130.108.80` | 2663 | 2663 |
| `116.202.9.167` | 2078 | 2078 |
| `46.101.111.206` | 2078 | 2078 |
| `142.132.166.12` | 2076 | 2076 |
| `188.166.111.252` | 2076 | 2076 |
| `201.3.122.6` | 1520 | 1736 |
| `103.224.212.34` | 1516 | 1884 |
| `146.190.212.90` | 1299 | 1305 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 475 |
| High-confidence disposable IPs | 1,231 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**9445 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

| Listed disposable | MX (shared infra) |
|---|---|
| `0-30-24.com` | `alt1.aspmx.l.google.com` |
| `0-mail.com` | `park-mx.above.com` |
| `000476.com` | `park-mx.above.com` |
| `000728.xyz` | `route1.mx.cloudflare.net` |
| `001041.xyz` | `route1.mx.cloudflare.net` |
| `001218.xyz` | `route1.mx.cloudflare.net` |
| `001310.xyz` | `route1.mx.cloudflare.net` |
| `005005.xyz` | `route1.mx.cloudflare.net` |
| `0055betplataforma.com` | `route1.mx.cloudflare.net` |
| `0058.ru` | `alt1.aspmx.l.google.com` |
| `008686.xyz` | `route1.mx.cloudflare.net` |
| `00gmail.com` | `park-mx.above.com` |
| `010608.xyz` | `route1.mx.cloudflare.net` |
| `010hb.com` | `route1.mx.cloudflare.net` |
| `012356.xyz` | `route1.mx.cloudflare.net` |
| `01g.cloud` | `alt1.aspmx.l.google.com` |
| `01p.co.jp` | `01p-co-jp.mail.protection.outlook.com` |
| `020307.xyz` | `route1.mx.cloudflare.net` |
| `020gmail.com` | `route1.mx.cloudflare.net` |
| `041998.xyz` | `mx1.alias.proton.me` |
| `0500betvip.com` | `route1.mx.cloudflare.net` |
| `057gmail.com` | `route1.mx.cloudflare.net` |
| `0604001.xyz` | `route1.mx.cloudflare.net` |
| `079betcc.net` | `park-mx.above.com` |
| `0ak.org` | `mx00.ionos.com` |
| `0hcow.com` | `mxa.mailgun.org` |
| `0hio.net` | `aspmx1.migadu.com` |
| `0nce.net` | `route1.mx.cloudflare.net` |
| `0rg.fr` | `mx1.mail.ovh.net` |
| `0sp.me` | `eforward1.registrar-servers.com` |


*… and 9,415 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
