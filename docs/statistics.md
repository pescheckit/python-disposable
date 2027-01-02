# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2027-01-02 02:22 UTC**.*  
*Last DNS snapshot: **2027-01-02T02:17:39+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 113,593 |
| `domains_strict.txt` | 114,659 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **122,253** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 62,092 | 50.8% |
| A_ONLY | 6,453 | 5.3% |
| NXDOMAIN | 43,891 | 35.9% |
| NO_RECORDS | 1,080 | 0.9% |
| TIMEOUT | 8,737 | 7.1% |

**68,545 domains are mail-reachable today** (56.1%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 10000 | 10532 |  |
| `email.chatgpt.org.uk` | 4505 | 4518 |  |
| `route1.mx.cloudflare.net` | 3188 | 3523 | yes |
| `route2.mx.cloudflare.net` | 3187 | 3522 | yes |
| `route3.mx.cloudflare.net` | 3186 | 3521 | yes |
| `mail.wabblywabble.com` | 2103 | 2103 |  |
| `mail.wallywatts.com` | 2102 | 2102 |  |
| `park-mx.above.com` | 1532 | 1925 | yes |
| `aero4.unstablemail.com` | 1310 | 1321 |  |
| `srv4.unstablemail.com` | 1309 | 1320 |  |
| `mx4.beavis99.com` | 1291 | 1292 |  |
| `mx4.beavis99.net` | 1290 | 1291 |  |
| `aspmx.l.google.com` | 988 | 1084 | yes |
| `alt1.aspmx.l.google.com` | 970 | 1063 | yes |
| `alt2.aspmx.l.google.com` | 966 | 1057 | yes |
| `emailfake.com` | 885 | 900 |  |
| `eforward1.registrar-servers.com` | 882 | 956 | yes |
| `eforward2.registrar-servers.com` | 882 | 956 | yes |
| `eforward3.registrar-servers.com` | 882 | 956 | yes |
| `eforward4.registrar-servers.com` | 882 | 956 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 10000 | 10532 |
| `email.chatgpt.org.uk` | 4505 | 4518 |
| `mail.wabblywabble.com` | 2103 | 2103 |
| `mail.wallywatts.com` | 2102 | 2102 |
| `aero4.unstablemail.com` | 1310 | 1321 |
| `srv4.unstablemail.com` | 1309 | 1320 |
| `mx4.beavis99.com` | 1291 | 1292 |
| `mx4.beavis99.net` | 1290 | 1291 |
| `emailfake.com` | 885 | 900 |
| `smtp.yopmail.com` | 489 | 502 |
| `mx.emlhub.com` | 477 | 477 |
| `mx156.hostedmxserver.com` | 381 | 584 |
| `mx.emltmp.com` | 359 | 359 |
| `mx.spymail.one` | 357 | 357 |
| `tinyhost.shop` | 353 | 353 |
| `mail.h-email.net` | 350 | 414 |
| `mx2-hosting.jellyfish.systems` | 346 | 367 |
| `mx3-hosting.jellyfish.systems` | 346 | 367 |
| `mx.emlpro.com` | 345 | 345 |
| `mx1-hosting.jellyfish.systems` | 345 | 366 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 11062 | 11600 |
| `158.101.127.66` | 4752 | 4753 |
| `162.159.205.11` | 3200 | 3523 |
| `162.159.205.12` | 3200 | 3523 |
| `162.159.205.13` | 3200 | 3523 |
| `162.159.205.17` | 3196 | 3522 |
| `162.159.205.18` | 3196 | 3522 |
| `162.159.205.19` | 3196 | 3522 |
| `162.159.205.23` | 3195 | 3520 |
| `162.159.205.24` | 3195 | 3520 |
| `162.159.205.25` | 3195 | 3520 |
| `78.47.124.133` | 2668 | 2668 |
| `94.130.108.80` | 2668 | 2668 |
| `116.202.9.167` | 2076 | 2076 |
| `46.101.111.206` | 2076 | 2076 |
| `142.132.166.12` | 2074 | 2074 |
| `188.166.111.252` | 2074 | 2074 |
| `201.3.122.6` | 1524 | 1738 |
| `103.224.212.34` | 1518 | 1892 |
| `146.190.212.90` | 1295 | 1306 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 478 |
| High-confidence disposable IPs | 1,231 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**9460 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 9,430 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
