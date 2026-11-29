# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-11-29 02:50 UTC**.*  
*Last DNS snapshot: **2026-11-29T02:41:42+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 109,317 |
| `domains_strict.txt` | 110,380 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **115,493** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 41,627 | 36.0% |
| A_ONLY | 1,940 | 1.7% |
| NXDOMAIN | 17,309 | 15.0% |
| NO_RECORDS | 612 | 0.5% |
| TIMEOUT | 54,005 | 46.8% |

**43,567 domains are mail-reachable today** (37.7%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 7503 | 7902 |  |
| `route1.mx.cloudflare.net` | 2168 | 2415 | yes |
| `route2.mx.cloudflare.net` | 2168 | 2415 | yes |
| `route3.mx.cloudflare.net` | 2166 | 2413 | yes |
| `mail.wabblywabble.com` | 1207 | 1207 |  |
| `mail.wallywatts.com` | 1207 | 1207 |  |
| `aero4.unstablemail.com` | 1039 | 1042 |  |
| `srv4.unstablemail.com` | 1037 | 1040 |  |
| `park-mx.above.com` | 989 | 1170 | yes |
| `smtp.yopmail.com` | 813 | 826 |  |
| `smtp.google.com` | 758 | 812 | yes |
| `emailfake.com` | 744 | 758 |  |
| `aspmx.l.google.com` | 698 | 785 | yes |
| `email.chatgpt.org.uk` | 691 | 704 |  |
| `alt1.aspmx.l.google.com` | 687 | 772 | yes |
| `alt2.aspmx.l.google.com` | 686 | 769 | yes |
| `eforward1.registrar-servers.com` | 678 | 731 | yes |
| `eforward2.registrar-servers.com` | 678 | 731 | yes |
| `eforward3.registrar-servers.com` | 678 | 731 | yes |
| `eforward4.registrar-servers.com` | 678 | 731 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 7503 | 7902 |
| `mail.wabblywabble.com` | 1207 | 1207 |
| `mail.wallywatts.com` | 1207 | 1207 |
| `aero4.unstablemail.com` | 1039 | 1042 |
| `srv4.unstablemail.com` | 1037 | 1040 |
| `smtp.yopmail.com` | 813 | 826 |
| `emailfake.com` | 744 | 758 |
| `email.chatgpt.org.uk` | 691 | 704 |
| `mx4.beavis99.com` | 550 | 550 |
| `mx4.beavis99.net` | 549 | 549 |
| `smtp.215.im` | 351 | 356 |
| `tinyhost.shop` | 331 | 331 |
| `mx1.timeweb.ru` | 328 | 360 |
| `mx2.timeweb.ru` | 328 | 360 |
| `void.blackhole.mx` | 311 | 315 |
| `mx2-hosting.jellyfish.systems` | 299 | 316 |
| `mx3-hosting.jellyfish.systems` | 299 | 316 |
| `mx.10mail.org` | 298 | 298 |
| `mx1-hosting.jellyfish.systems` | 298 | 315 |
| `mx1.titan.email` | 267 | 271 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 7909 | 8314 |
| `162.159.205.17` | 2059 | 2297 |
| `162.159.205.18` | 2059 | 2297 |
| `162.159.205.19` | 2059 | 2297 |
| `162.159.205.23` | 2053 | 2291 |
| `162.159.205.24` | 2053 | 2291 |
| `162.159.205.25` | 2053 | 2291 |
| `162.159.205.11` | 2051 | 2288 |
| `162.159.205.12` | 2051 | 2288 |
| `162.159.205.13` | 2051 | 2288 |
| `201.3.122.6` | 1658 | 1666 |
| `78.47.124.133` | 1235 | 1235 |
| `94.130.108.80` | 1235 | 1235 |
| `142.132.166.12` | 1072 | 1072 |
| `188.166.111.252` | 1072 | 1072 |
| `116.202.9.167` | 1064 | 1064 |
| `46.101.111.206` | 1064 | 1064 |
| `146.190.223.124` | 980 | 983 |
| `146.190.212.90` | 971 | 974 |
| `103.224.212.34` | 910 | 1086 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 374 |
| High-confidence disposable IPs | 936 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**6773 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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
| `007jlbu.com` | `route1.mx.cloudflare.net` |
| `007jlkw.com` | `route1.mx.cloudflare.net` |
| `007jlphp.com` | `route1.mx.cloudflare.net` |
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


*… and 6,743 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
