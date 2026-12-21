# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-21 02:18 UTC**.*  
*Last DNS snapshot: **2026-12-21T02:10:36+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 111,991 |
| `domains_strict.txt` | 113,057 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **119,493** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 53,768 | 45.0% |
| A_ONLY | 4,932 | 4.1% |
| NXDOMAIN | 34,494 | 28.9% |
| NO_RECORDS | 924 | 0.8% |
| TIMEOUT | 25,375 | 21.2% |

**58,700 domains are mail-reachable today** (49.1%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8490 | 9024 |  |
| `route1.mx.cloudflare.net` | 2831 | 3132 | yes |
| `route2.mx.cloudflare.net` | 2831 | 3132 | yes |
| `route3.mx.cloudflare.net` | 2831 | 3132 | yes |
| `email.chatgpt.org.uk` | 2495 | 2508 |  |
| `mail.wabblywabble.com` | 1862 | 1862 |  |
| `mail.wallywatts.com` | 1861 | 1861 |  |
| `park-mx.above.com` | 1334 | 1630 | yes |
| `aero4.unstablemail.com` | 1255 | 1255 |  |
| `srv4.unstablemail.com` | 1253 | 1253 |  |
| `mx4.beavis99.com` | 979 | 979 |  |
| `mx4.beavis99.net` | 978 | 978 |  |
| `aspmx.l.google.com` | 890 | 978 | yes |
| `alt1.aspmx.l.google.com` | 879 | 965 | yes |
| `alt2.aspmx.l.google.com` | 872 | 956 | yes |
| `eforward1.registrar-servers.com` | 827 | 887 | yes |
| `eforward2.registrar-servers.com` | 827 | 887 | yes |
| `eforward3.registrar-servers.com` | 827 | 887 | yes |
| `eforward4.registrar-servers.com` | 827 | 887 | yes |
| `eforward5.registrar-servers.com` | 827 | 887 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8490 | 9024 |
| `email.chatgpt.org.uk` | 2495 | 2508 |
| `mail.wabblywabble.com` | 1862 | 1862 |
| `mail.wallywatts.com` | 1861 | 1861 |
| `aero4.unstablemail.com` | 1255 | 1255 |
| `srv4.unstablemail.com` | 1253 | 1253 |
| `mx4.beavis99.com` | 979 | 979 |
| `mx4.beavis99.net` | 978 | 978 |
| `emailfake.com` | 798 | 813 |
| `smtp.yopmail.com` | 744 | 756 |
| `tinyhost.shop` | 405 | 405 |
| `mx.emlhub.com` | 403 | 403 |
| `smtp.215.im` | 332 | 336 |
| `mx2-hosting.jellyfish.systems` | 329 | 348 |
| `mx3-hosting.jellyfish.systems` | 329 | 348 |
| `mx1-hosting.jellyfish.systems` | 328 | 347 |
| `mx156.hostedmxserver.com` | 323 | 521 |
| `void.blackhole.mx` | 317 | 324 |
| `mail.h-email.net` | 301 | 362 |
| `mx1.hostinger.com` | 288 | 313 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 9116 | 9656 |
| `162.159.205.17` | 2772 | 3064 |
| `162.159.205.18` | 2772 | 3064 |
| `162.159.205.19` | 2772 | 3064 |
| `162.159.205.11` | 2770 | 3061 |
| `162.159.205.12` | 2770 | 3061 |
| `162.159.205.13` | 2770 | 3061 |
| `162.159.205.23` | 2770 | 3062 |
| `162.159.205.24` | 2770 | 3062 |
| `162.159.205.25` | 2770 | 3062 |
| `158.101.127.66` | 2707 | 2707 |
| `78.47.124.133` | 2226 | 2226 |
| `94.130.108.80` | 2226 | 2226 |
| `116.202.9.167` | 1782 | 1782 |
| `46.101.111.206` | 1782 | 1782 |
| `142.132.166.12` | 1777 | 1777 |
| `188.166.111.252` | 1777 | 1777 |
| `201.3.122.6` | 1654 | 1681 |
| `103.224.212.34` | 1257 | 1539 |
| `146.190.212.90` | 1222 | 1222 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 445 |
| High-confidence disposable IPs | 1,133 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**8476 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 8,446 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
