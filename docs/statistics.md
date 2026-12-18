# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-18 02:18 UTC**.*  
*Last DNS snapshot: **2026-12-18T02:09:01+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 110,909 |
| `domains_strict.txt` | 111,975 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **118,225** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 50,508 | 42.7% |
| A_ONLY | 3,955 | 3.3% |
| NXDOMAIN | 29,031 | 24.6% |
| NO_RECORDS | 815 | 0.7% |
| TIMEOUT | 33,916 | 28.7% |

**54,463 domains are mail-reachable today** (46.1%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8711 | 9247 |  |
| `route1.mx.cloudflare.net` | 2630 | 2911 | yes |
| `route2.mx.cloudflare.net` | 2630 | 2911 | yes |
| `route3.mx.cloudflare.net` | 2630 | 2911 | yes |
| `email.chatgpt.org.uk` | 1782 | 1795 |  |
| `mail.wabblywabble.com` | 1652 | 1652 |  |
| `mail.wallywatts.com` | 1651 | 1651 |  |
| `park-mx.above.com` | 1274 | 1523 | yes |
| `aero4.unstablemail.com` | 1183 | 1187 |  |
| `srv4.unstablemail.com` | 1181 | 1185 |  |
| `mx4.beavis99.com` | 840 | 840 |  |
| `mx4.beavis99.net` | 839 | 839 |  |
| `aspmx.l.google.com` | 822 | 908 | yes |
| `alt1.aspmx.l.google.com` | 810 | 894 | yes |
| `alt2.aspmx.l.google.com` | 803 | 885 | yes |
| `eforward1.registrar-servers.com` | 791 | 849 | yes |
| `eforward2.registrar-servers.com` | 791 | 849 | yes |
| `eforward3.registrar-servers.com` | 791 | 849 | yes |
| `eforward4.registrar-servers.com` | 791 | 849 | yes |
| `eforward5.registrar-servers.com` | 791 | 849 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8711 | 9247 |
| `email.chatgpt.org.uk` | 1782 | 1795 |
| `mail.wabblywabble.com` | 1652 | 1652 |
| `mail.wallywatts.com` | 1651 | 1651 |
| `aero4.unstablemail.com` | 1183 | 1187 |
| `srv4.unstablemail.com` | 1181 | 1185 |
| `mx4.beavis99.com` | 840 | 840 |
| `mx4.beavis99.net` | 839 | 839 |
| `smtp.yopmail.com` | 760 | 772 |
| `emailfake.com` | 755 | 770 |
| `tinyhost.shop` | 388 | 388 |
| `mx.emlhub.com` | 361 | 361 |
| `mx2.timeweb.ru` | 340 | 372 |
| `mx1.timeweb.ru` | 339 | 371 |
| `smtp.215.im` | 334 | 338 |
| `void.blackhole.mx` | 319 | 322 |
| `mx2-hosting.jellyfish.systems` | 313 | 331 |
| `mx3-hosting.jellyfish.systems` | 313 | 331 |
| `mx1-hosting.jellyfish.systems` | 312 | 330 |
| `mx156.hostedmxserver.com` | 303 | 501 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 9355 | 9897 |
| `162.159.205.23` | 2552 | 2824 |
| `162.159.205.24` | 2552 | 2824 |
| `162.159.205.25` | 2552 | 2824 |
| `162.159.205.17` | 2551 | 2823 |
| `162.159.205.18` | 2551 | 2823 |
| `162.159.205.19` | 2551 | 2823 |
| `162.159.205.11` | 2550 | 2821 |
| `162.159.205.12` | 2550 | 2821 |
| `162.159.205.13` | 2550 | 2821 |
| `158.101.127.66` | 1980 | 1981 |
| `78.47.124.133` | 1910 | 1910 |
| `94.130.108.80` | 1910 | 1910 |
| `201.3.122.6` | 1679 | 1697 |
| `116.202.9.167` | 1540 | 1540 |
| `46.101.111.206` | 1540 | 1540 |
| `142.132.166.12` | 1522 | 1522 |
| `188.166.111.252` | 1522 | 1522 |
| `103.224.212.34` | 1206 | 1445 |
| `146.190.212.90` | 1137 | 1141 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 424 |
| High-confidence disposable IPs | 1,078 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**8010 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 7,980 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
