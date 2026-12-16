# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-16 02:21 UTC**.*  
*Last DNS snapshot: **2026-12-16T02:08:28+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 110,875 |
| `domains_strict.txt` | 111,940 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **118,138** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 50,440 | 42.7% |
| A_ONLY | 3,921 | 3.3% |
| NXDOMAIN | 28,999 | 24.5% |
| NO_RECORDS | 820 | 0.7% |
| TIMEOUT | 33,958 | 28.7% |

**54,361 domains are mail-reachable today** (46.0%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8713 | 9249 |  |
| `route1.mx.cloudflare.net` | 2621 | 2888 | yes |
| `route2.mx.cloudflare.net` | 2621 | 2888 | yes |
| `route3.mx.cloudflare.net` | 2621 | 2888 | yes |
| `email.chatgpt.org.uk` | 1781 | 1794 |  |
| `mail.wabblywabble.com` | 1648 | 1648 |  |
| `mail.wallywatts.com` | 1647 | 1647 |  |
| `park-mx.above.com` | 1281 | 1526 | yes |
| `aero4.unstablemail.com` | 1185 | 1186 |  |
| `srv4.unstablemail.com` | 1183 | 1184 |  |
| `mx4.beavis99.com` | 840 | 840 |  |
| `mx4.beavis99.net` | 839 | 839 |  |
| `aspmx.l.google.com` | 813 | 899 | yes |
| `alt1.aspmx.l.google.com` | 801 | 885 | yes |
| `alt2.aspmx.l.google.com` | 794 | 876 | yes |
| `eforward1.registrar-servers.com` | 792 | 848 | yes |
| `eforward2.registrar-servers.com` | 792 | 848 | yes |
| `eforward3.registrar-servers.com` | 792 | 848 | yes |
| `eforward4.registrar-servers.com` | 792 | 848 | yes |
| `eforward5.registrar-servers.com` | 792 | 848 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8713 | 9249 |
| `email.chatgpt.org.uk` | 1781 | 1794 |
| `mail.wabblywabble.com` | 1648 | 1648 |
| `mail.wallywatts.com` | 1647 | 1647 |
| `aero4.unstablemail.com` | 1185 | 1186 |
| `srv4.unstablemail.com` | 1183 | 1184 |
| `mx4.beavis99.com` | 840 | 840 |
| `mx4.beavis99.net` | 839 | 839 |
| `smtp.yopmail.com` | 763 | 775 |
| `emailfake.com` | 757 | 772 |
| `tinyhost.shop` | 389 | 389 |
| `mx.emlhub.com` | 357 | 357 |
| `mx2.timeweb.ru` | 345 | 377 |
| `mx1.timeweb.ru` | 344 | 376 |
| `smtp.215.im` | 338 | 342 |
| `void.blackhole.mx` | 316 | 322 |
| `mx2-hosting.jellyfish.systems` | 311 | 331 |
| `mx3-hosting.jellyfish.systems` | 311 | 331 |
| `mx1-hosting.jellyfish.systems` | 310 | 330 |
| `mx156.hostedmxserver.com` | 301 | 499 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 9359 | 9901 |
| `162.159.205.11` | 2543 | 2800 |
| `162.159.205.12` | 2543 | 2800 |
| `162.159.205.13` | 2543 | 2800 |
| `162.159.205.17` | 2542 | 2800 |
| `162.159.205.18` | 2542 | 2800 |
| `162.159.205.19` | 2542 | 2800 |
| `162.159.205.23` | 2542 | 2800 |
| `162.159.205.24` | 2542 | 2800 |
| `162.159.205.25` | 2542 | 2800 |
| `158.101.127.66` | 1979 | 1979 |
| `78.47.124.133` | 1901 | 1901 |
| `94.130.108.80` | 1901 | 1901 |
| `201.3.122.6` | 1654 | 1696 |
| `116.202.9.167` | 1536 | 1536 |
| `46.101.111.206` | 1536 | 1536 |
| `142.132.166.12` | 1518 | 1518 |
| `188.166.111.252` | 1518 | 1518 |
| `103.224.212.34` | 1212 | 1447 |
| `146.190.212.90` | 1139 | 1140 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 423 |
| High-confidence disposable IPs | 1,073 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**8006 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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
| `079betcc.net` | `park-mx.above.com` |
| `0ak.org` | `mx00.ionos.com` |
| `0hcow.com` | `mxa.mailgun.org` |
| `0hio.net` | `aspmx1.migadu.com` |
| `0nce.net` | `route1.mx.cloudflare.net` |
| `0rg.fr` | `mx1.mail.ovh.net` |


*… and 7,976 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
