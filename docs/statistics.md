# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-22 02:54 UTC**.*  
*Last DNS snapshot: **2026-12-22T02:45:45+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 112,074 |
| `domains_strict.txt` | 113,140 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **119,631** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 46,316 | 38.7% |
| A_ONLY | 3,220 | 2.7% |
| NXDOMAIN | 24,597 | 20.6% |
| NO_RECORDS | 700 | 0.6% |
| TIMEOUT | 44,798 | 37.4% |

**49,536 domains are mail-reachable today** (41.4%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 7296 | 7829 |  |
| `route1.mx.cloudflare.net` | 2493 | 2800 | yes |
| `route2.mx.cloudflare.net` | 2493 | 2800 | yes |
| `route3.mx.cloudflare.net` | 2493 | 2800 | yes |
| `email.chatgpt.org.uk` | 2182 | 2195 |  |
| `mail.wabblywabble.com` | 1498 | 1498 |  |
| `mail.wallywatts.com` | 1497 | 1497 |  |
| `aero4.unstablemail.com` | 1143 | 1146 |  |
| `srv4.unstablemail.com` | 1141 | 1144 |  |
| `park-mx.above.com` | 1119 | 1424 | yes |
| `aspmx.l.google.com` | 777 | 863 | yes |
| `alt1.aspmx.l.google.com` | 766 | 850 | yes |
| `alt2.aspmx.l.google.com` | 762 | 844 | yes |
| `smtp.google.com` | 739 | 818 | yes |
| `eforward1.registrar-servers.com` | 726 | 794 | yes |
| `eforward2.registrar-servers.com` | 726 | 794 | yes |
| `eforward3.registrar-servers.com` | 726 | 794 | yes |
| `eforward4.registrar-servers.com` | 726 | 794 | yes |
| `eforward5.registrar-servers.com` | 726 | 794 | yes |
| `smtp.yopmail.com` | 719 | 732 |  |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 7296 | 7829 |
| `email.chatgpt.org.uk` | 2182 | 2195 |
| `mail.wabblywabble.com` | 1498 | 1498 |
| `mail.wallywatts.com` | 1497 | 1497 |
| `aero4.unstablemail.com` | 1143 | 1146 |
| `srv4.unstablemail.com` | 1141 | 1144 |
| `smtp.yopmail.com` | 719 | 732 |
| `emailfake.com` | 688 | 703 |
| `mx4.beavis99.com` | 683 | 683 |
| `mx4.beavis99.net` | 682 | 682 |
| `tinyhost.shop` | 333 | 333 |
| `smtp.215.im` | 326 | 330 |
| `mx.emlhub.com` | 312 | 312 |
| `mx2-hosting.jellyfish.systems` | 306 | 325 |
| `mx3-hosting.jellyfish.systems` | 306 | 325 |
| `mx1-hosting.jellyfish.systems` | 305 | 324 |
| `void.blackhole.mx` | 301 | 308 |
| `mx.10mail.org` | 279 | 279 |
| `mx1.titan.email` | 264 | 269 |
| `mx2.titan.email` | 262 | 267 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 7537 | 8076 |
| `162.159.205.11` | 2366 | 2663 |
| `162.159.205.12` | 2366 | 2663 |
| `162.159.205.13` | 2366 | 2663 |
| `162.159.205.23` | 2366 | 2664 |
| `162.159.205.24` | 2366 | 2664 |
| `162.159.205.25` | 2366 | 2664 |
| `162.159.205.17` | 2363 | 2661 |
| `162.159.205.18` | 2363 | 2661 |
| `162.159.205.19` | 2363 | 2661 |
| `158.101.127.66` | 2267 | 2267 |
| `201.3.122.6` | 1625 | 1648 |
| `78.47.124.133` | 1514 | 1514 |
| `94.130.108.80` | 1514 | 1514 |
| `142.132.166.12` | 1356 | 1356 |
| `188.166.111.252` | 1356 | 1356 |
| `116.202.9.167` | 1347 | 1347 |
| `46.101.111.206` | 1347 | 1347 |
| `146.190.212.90` | 1090 | 1093 |
| `146.190.223.124` | 1085 | 1088 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 412 |
| High-confidence disposable IPs | 1,014 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**7392 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 7,362 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
