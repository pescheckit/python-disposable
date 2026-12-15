# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-15 03:05 UTC**.*  
*Last DNS snapshot: **2026-12-15T03:05:34+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 110,246 |
| `domains_strict.txt` | 111,311 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **117,459** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 49,764 | 42.4% |
| A_ONLY | 3,919 | 3.3% |
| NXDOMAIN | 28,996 | 24.7% |
| NO_RECORDS | 818 | 0.7% |
| TIMEOUT | 33,962 | 28.9% |

**53,683 domains are mail-reachable today** (45.7%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8713 | 9249 |  |
| `route1.mx.cloudflare.net` | 2613 | 2879 | yes |
| `route2.mx.cloudflare.net` | 2613 | 2879 | yes |
| `route3.mx.cloudflare.net` | 2613 | 2879 | yes |
| `mail.wabblywabble.com` | 1648 | 1648 |  |
| `mail.wallywatts.com` | 1647 | 1647 |  |
| `park-mx.above.com` | 1279 | 1525 | yes |
| `aero4.unstablemail.com` | 1183 | 1186 |  |
| `email.chatgpt.org.uk` | 1181 | 1194 |  |
| `srv4.unstablemail.com` | 1181 | 1184 |  |
| `mx4.beavis99.com` | 840 | 840 |  |
| `mx4.beavis99.net` | 839 | 839 |  |
| `aspmx.l.google.com` | 813 | 898 | yes |
| `alt1.aspmx.l.google.com` | 801 | 884 | yes |
| `alt2.aspmx.l.google.com` | 794 | 875 | yes |
| `eforward1.registrar-servers.com` | 791 | 847 | yes |
| `eforward2.registrar-servers.com` | 791 | 847 | yes |
| `eforward3.registrar-servers.com` | 791 | 847 | yes |
| `eforward4.registrar-servers.com` | 791 | 847 | yes |
| `eforward5.registrar-servers.com` | 791 | 847 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8713 | 9249 |
| `mail.wabblywabble.com` | 1648 | 1648 |
| `mail.wallywatts.com` | 1647 | 1647 |
| `aero4.unstablemail.com` | 1183 | 1186 |
| `email.chatgpt.org.uk` | 1181 | 1194 |
| `srv4.unstablemail.com` | 1181 | 1184 |
| `mx4.beavis99.com` | 840 | 840 |
| `mx4.beavis99.net` | 839 | 839 |
| `smtp.yopmail.com` | 763 | 775 |
| `emailfake.com` | 757 | 772 |
| `tinyhost.shop` | 389 | 389 |
| `mx.emlhub.com` | 357 | 357 |
| `mx2.timeweb.ru` | 344 | 377 |
| `mx1.timeweb.ru` | 343 | 376 |
| `smtp.215.im` | 338 | 342 |
| `void.blackhole.mx` | 315 | 322 |
| `mx2-hosting.jellyfish.systems` | 308 | 326 |
| `mx3-hosting.jellyfish.systems` | 308 | 326 |
| `mx1-hosting.jellyfish.systems` | 307 | 325 |
| `mx156.hostedmxserver.com` | 303 | 498 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 9359 | 9901 |
| `162.159.205.11` | 2535 | 2791 |
| `162.159.205.12` | 2535 | 2791 |
| `162.159.205.13` | 2535 | 2791 |
| `162.159.205.17` | 2534 | 2791 |
| `162.159.205.18` | 2534 | 2791 |
| `162.159.205.19` | 2534 | 2791 |
| `162.159.205.23` | 2534 | 2791 |
| `162.159.205.24` | 2534 | 2791 |
| `162.159.205.25` | 2534 | 2791 |
| `78.47.124.133` | 1901 | 1901 |
| `94.130.108.80` | 1901 | 1901 |
| `201.3.122.6` | 1675 | 1695 |
| `116.202.9.167` | 1536 | 1536 |
| `46.101.111.206` | 1536 | 1536 |
| `142.132.166.12` | 1518 | 1518 |
| `188.166.111.252` | 1518 | 1518 |
| `158.101.127.66` | 1379 | 1379 |
| `103.224.212.34` | 1210 | 1446 |
| `146.190.212.90` | 1137 | 1140 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 422 |
| High-confidence disposable IPs | 1,072 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**7994 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 7,964 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
