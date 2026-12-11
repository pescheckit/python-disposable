# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-11 02:22 UTC**.*  
*Last DNS snapshot: **2026-12-11T02:22:37+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 109,581 |
| `domains_strict.txt` | 110,645 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **116,272** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 60,343 | 51.9% |
| A_ONLY | 6,445 | 5.5% |
| NXDOMAIN | 44,612 | 38.4% |
| NO_RECORDS | 1,314 | 1.1% |
| TIMEOUT | 3,558 | 3.1% |

**66,788 domains are mail-reachable today** (57.4%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 10478 | 10892 |  |
| `route1.mx.cloudflare.net` | 2951 | 3208 | yes |
| `route2.mx.cloudflare.net` | 2951 | 3208 | yes |
| `route3.mx.cloudflare.net` | 2950 | 3207 | yes |
| `mail.wabblywabble.com` | 2128 | 2128 |  |
| `mail.wallywatts.com` | 2127 | 2127 |  |
| `park-mx.above.com` | 1511 | 1733 | yes |
| `aero4.unstablemail.com` | 1383 | 1384 |  |
| `srv4.unstablemail.com` | 1381 | 1382 |  |
| `mx4.beavis99.com` | 1308 | 1308 |  |
| `mx4.beavis99.net` | 1307 | 1307 |  |
| `emailfake.com` | 1029 | 1044 |  |
| `aspmx.l.google.com` | 1001 | 1088 | yes |
| `smtp.yopmail.com` | 983 | 995 |  |
| `alt1.aspmx.l.google.com` | 982 | 1067 | yes |
| `alt2.aspmx.l.google.com` | 977 | 1060 | yes |
| `eforward1.registrar-servers.com` | 911 | 966 | yes |
| `eforward2.registrar-servers.com` | 911 | 966 | yes |
| `eforward3.registrar-servers.com` | 911 | 966 | yes |
| `eforward4.registrar-servers.com` | 911 | 966 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 10478 | 10892 |
| `mail.wabblywabble.com` | 2128 | 2128 |
| `mail.wallywatts.com` | 2127 | 2127 |
| `aero4.unstablemail.com` | 1383 | 1384 |
| `srv4.unstablemail.com` | 1381 | 1382 |
| `mx4.beavis99.com` | 1308 | 1308 |
| `mx4.beavis99.net` | 1307 | 1307 |
| `emailfake.com` | 1029 | 1044 |
| `smtp.yopmail.com` | 983 | 995 |
| `email.chatgpt.org.uk` | 890 | 903 |
| `tinyhost.shop` | 523 | 523 |
| `mx.emlhub.com` | 487 | 487 |
| `mx156.hostedmxserver.com` | 403 | 591 |
| `smtp.215.im` | 389 | 394 |
| `mx.spymail.one` | 386 | 386 |
| `mx2.timeweb.ru` | 375 | 407 |
| `mx.emltmp.com` | 374 | 374 |
| `mx1.timeweb.ru` | 374 | 406 |
| `mail.h-email.net` | 371 | 422 |
| `mx.emlpro.com` | 357 | 357 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 11796 | 12215 |
| `78.47.124.133` | 3225 | 3225 |
| `94.130.108.80` | 3225 | 3225 |
| `162.159.205.17` | 2970 | 3218 |
| `162.159.205.18` | 2970 | 3218 |
| `162.159.205.19` | 2970 | 3218 |
| `162.159.205.23` | 2970 | 3218 |
| `162.159.205.24` | 2970 | 3218 |
| `162.159.205.25` | 2970 | 3218 |
| `162.159.205.11` | 2965 | 3212 |
| `162.159.205.12` | 2965 | 3212 |
| `162.159.205.13` | 2965 | 3212 |
| `116.202.9.167` | 2113 | 2113 |
| `46.101.111.206` | 2113 | 2113 |
| `142.132.166.12` | 2096 | 2096 |
| `188.166.111.252` | 2096 | 2096 |
| `201.3.122.6` | 1732 | 1744 |
| `103.224.212.34` | 1493 | 1705 |
| `146.190.212.90` | 1376 | 1376 |
| `146.190.223.124` | 1367 | 1367 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 483 |
| High-confidence disposable IPs | 1,211 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**9349 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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
| `0066bet32.info` | `park-mx.above.com` |
| `0066betapp.info` | `park-mx.above.com` |
| `008686.xyz` | `route1.mx.cloudflare.net` |
| `00gmail.com` | `park-mx.above.com` |
| `010608.xyz` | `route1.mx.cloudflare.net` |
| `010hb.com` | `route1.mx.cloudflare.net` |
| `012356.xyz` | `route1.mx.cloudflare.net` |
| `01g.cloud` | `alt1.aspmx.l.google.com` |
| `01p.co.jp` | `01p-co-jp.mail.protection.outlook.com` |
| `020307.xyz` | `route1.mx.cloudflare.net` |
| `02bet.info` | `park-mx.above.com` |
| `041998.xyz` | `mx1.alias.proton.me` |
| `0500betvip.com` | `route1.mx.cloudflare.net` |
| `057gmail.com` | `route1.mx.cloudflare.net` |
| `0ak.org` | `mx00.ionos.com` |
| `0hcow.com` | `mxa.mailgun.org` |
| `0hio.net` | `aspmx1.migadu.com` |
| `0nce.net` | `route1.mx.cloudflare.net` |
| `0rg.fr` | `mx1.mail.ovh.net` |
| `0sp.me` | `eforward1.registrar-servers.com` |


*… and 9,319 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
