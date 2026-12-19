# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-19 02:19 UTC**.*  
*Last DNS snapshot: **2026-12-19T02:19:20+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 111,622 |
| `domains_strict.txt` | 112,688 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **119,055** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 51,250 | 43.0% |
| A_ONLY | 3,988 | 3.3% |
| NXDOMAIN | 29,101 | 24.4% |
| NO_RECORDS | 815 | 0.7% |
| TIMEOUT | 33,901 | 28.5% |

**55,238 domains are mail-reachable today** (46.4%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8684 | 9219 |  |
| `route1.mx.cloudflare.net` | 2714 | 3013 | yes |
| `route2.mx.cloudflare.net` | 2714 | 3013 | yes |
| `route3.mx.cloudflare.net` | 2714 | 3013 | yes |
| `email.chatgpt.org.uk` | 2347 | 2360 |  |
| `mail.wabblywabble.com` | 1663 | 1663 |  |
| `mail.wallywatts.com` | 1662 | 1662 |  |
| `park-mx.above.com` | 1303 | 1598 | yes |
| `aero4.unstablemail.com` | 1185 | 1186 |  |
| `srv4.unstablemail.com` | 1183 | 1184 |  |
| `mx4.beavis99.com` | 839 | 840 |  |
| `mx4.beavis99.net` | 838 | 839 |  |
| `aspmx.l.google.com` | 832 | 918 | yes |
| `alt1.aspmx.l.google.com` | 821 | 905 | yes |
| `alt2.aspmx.l.google.com` | 814 | 896 | yes |
| `eforward1.registrar-servers.com` | 794 | 851 | yes |
| `eforward2.registrar-servers.com` | 794 | 851 | yes |
| `eforward3.registrar-servers.com` | 794 | 851 | yes |
| `eforward4.registrar-servers.com` | 794 | 851 | yes |
| `eforward5.registrar-servers.com` | 794 | 851 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8684 | 9219 |
| `email.chatgpt.org.uk` | 2347 | 2360 |
| `mail.wabblywabble.com` | 1663 | 1663 |
| `mail.wallywatts.com` | 1662 | 1662 |
| `aero4.unstablemail.com` | 1185 | 1186 |
| `srv4.unstablemail.com` | 1183 | 1184 |
| `mx4.beavis99.com` | 839 | 840 |
| `mx4.beavis99.net` | 838 | 839 |
| `emailfake.com` | 754 | 769 |
| `smtp.yopmail.com` | 730 | 742 |
| `tinyhost.shop` | 385 | 386 |
| `mx.emlhub.com` | 360 | 360 |
| `smtp.215.im` | 332 | 338 |
| `void.blackhole.mx` | 319 | 326 |
| `mx2-hosting.jellyfish.systems` | 316 | 334 |
| `mx3-hosting.jellyfish.systems` | 316 | 334 |
| `mx1-hosting.jellyfish.systems` | 315 | 333 |
| `mail.h-email.net` | 291 | 357 |
| `mx156.hostedmxserver.com` | 286 | 484 |
| `mx.10mail.org` | 279 | 279 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 9315 | 9856 |
| `162.159.205.11` | 2641 | 2930 |
| `162.159.205.12` | 2641 | 2930 |
| `162.159.205.13` | 2641 | 2930 |
| `162.159.205.17` | 2636 | 2926 |
| `162.159.205.18` | 2636 | 2926 |
| `162.159.205.19` | 2636 | 2926 |
| `162.159.205.23` | 2636 | 2926 |
| `162.159.205.24` | 2636 | 2926 |
| `162.159.205.25` | 2636 | 2926 |
| `158.101.127.66` | 2555 | 2555 |
| `78.47.124.133` | 1909 | 1909 |
| `94.130.108.80` | 1909 | 1909 |
| `201.3.122.6` | 1681 | 1703 |
| `116.202.9.167` | 1551 | 1551 |
| `46.101.111.206` | 1551 | 1551 |
| `142.132.166.12` | 1542 | 1542 |
| `188.166.111.252` | 1542 | 1542 |
| `103.224.212.34` | 1233 | 1514 |
| `146.190.212.90` | 1138 | 1139 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 429 |
| High-confidence disposable IPs | 1,077 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**8121 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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
| `0ut.online` | `smtp.google.com` |


*… and 8,091 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
