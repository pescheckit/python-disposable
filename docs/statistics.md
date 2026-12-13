# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-13 02:39 UTC**.*  
*Last DNS snapshot: **2026-12-13T02:30:44+00:00**.*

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
| MX_OK | 56,867 | 48.9% |
| A_ONLY | 5,507 | 4.7% |
| NXDOMAIN | 39,179 | 33.7% |
| NO_RECORDS | 1,194 | 1.0% |
| TIMEOUT | 13,525 | 11.6% |

**62,374 domains are mail-reachable today** (53.6%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 10051 | 10465 |  |
| `route1.mx.cloudflare.net` | 2818 | 3075 | yes |
| `route2.mx.cloudflare.net` | 2818 | 3075 | yes |
| `route3.mx.cloudflare.net` | 2817 | 3074 | yes |
| `mail.wabblywabble.com` | 1921 | 1921 |  |
| `mail.wallywatts.com` | 1920 | 1920 |  |
| `park-mx.above.com` | 1424 | 1646 | yes |
| `aero4.unstablemail.com` | 1308 | 1309 |  |
| `srv4.unstablemail.com` | 1306 | 1307 |  |
| `mx4.beavis99.com` | 1164 | 1164 |  |
| `mx4.beavis99.net` | 1163 | 1163 |  |
| `emailfake.com` | 974 | 989 |  |
| `smtp.yopmail.com` | 971 | 983 |  |
| `aspmx.l.google.com` | 936 | 1023 | yes |
| `alt1.aspmx.l.google.com` | 917 | 1002 | yes |
| `alt2.aspmx.l.google.com` | 912 | 995 | yes |
| `eforward1.registrar-servers.com` | 868 | 923 | yes |
| `eforward2.registrar-servers.com` | 868 | 923 | yes |
| `eforward3.registrar-servers.com` | 868 | 923 | yes |
| `eforward4.registrar-servers.com` | 868 | 923 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 10051 | 10465 |
| `mail.wabblywabble.com` | 1921 | 1921 |
| `mail.wallywatts.com` | 1920 | 1920 |
| `aero4.unstablemail.com` | 1308 | 1309 |
| `srv4.unstablemail.com` | 1306 | 1307 |
| `mx4.beavis99.com` | 1164 | 1164 |
| `mx4.beavis99.net` | 1163 | 1163 |
| `emailfake.com` | 974 | 989 |
| `smtp.yopmail.com` | 971 | 983 |
| `email.chatgpt.org.uk` | 850 | 863 |
| `tinyhost.shop` | 483 | 483 |
| `mx.emlhub.com` | 443 | 443 |
| `smtp.215.im` | 388 | 393 |
| `mx2.timeweb.ru` | 369 | 401 |
| `mx1.timeweb.ru` | 368 | 400 |
| `mx156.hostedmxserver.com` | 358 | 546 |
| `mail.h-email.net` | 355 | 406 |
| `mx.10mail.org` | 344 | 344 |
| `mx.spymail.one` | 344 | 344 |
| `void.blackhole.mx` | 340 | 341 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 11240 | 11659 |
| `78.47.124.133` | 2905 | 2905 |
| `94.130.108.80` | 2905 | 2905 |
| `162.159.205.23` | 2814 | 3062 |
| `162.159.205.24` | 2814 | 3062 |
| `162.159.205.25` | 2814 | 3062 |
| `162.159.205.11` | 2813 | 3060 |
| `162.159.205.12` | 2813 | 3060 |
| `162.159.205.13` | 2813 | 3060 |
| `162.159.205.17` | 2813 | 3061 |
| `162.159.205.18` | 2813 | 3061 |
| `162.159.205.19` | 2813 | 3061 |
| `116.202.9.167` | 1874 | 1874 |
| `46.101.111.206` | 1874 | 1874 |
| `142.132.166.12` | 1851 | 1851 |
| `188.166.111.252` | 1851 | 1851 |
| `201.3.122.6` | 1718 | 1730 |
| `103.224.212.34` | 1398 | 1610 |
| `146.190.212.90` | 1287 | 1287 |
| `146.190.223.124` | 1281 | 1281 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 468 |
| High-confidence disposable IPs | 1,182 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**8881 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 8,851 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
