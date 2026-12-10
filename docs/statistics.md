# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-10 02:20 UTC**.*  
*Last DNS snapshot: **2026-12-10T02:12:41+00:00**.*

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
| MX_OK | 46,582 | 40.1% |
| A_ONLY | 6,312 | 5.4% |
| NXDOMAIN | 44,045 | 37.9% |
| NO_RECORDS | 1,205 | 1.0% |
| TIMEOUT | 18,128 | 15.6% |

**52,894 domains are mail-reachable today** (45.5%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8282 | 8696 |  |
| `route2.mx.cloudflare.net` | 1819 | 2076 | yes |
| `route1.mx.cloudflare.net` | 1818 | 2075 | yes |
| `route3.mx.cloudflare.net` | 1818 | 2075 | yes |
| `mail.wabblywabble.com` | 1655 | 1655 |  |
| `mail.wallywatts.com` | 1654 | 1654 |  |
| `mx4.beavis99.com` | 1237 | 1237 |  |
| `mx4.beavis99.net` | 1236 | 1236 |  |
| `park-mx.above.com` | 1224 | 1446 | yes |
| `smtp.yopmail.com` | 877 | 889 |  |
| `aero4.unstablemail.com` | 839 | 840 |  |
| `srv4.unstablemail.com` | 837 | 838 |  |
| `email.chatgpt.org.uk` | 832 | 845 |  |
| `emailfake.com` | 827 | 842 |  |
| `aspmx.l.google.com` | 670 | 757 | yes |
| `alt1.aspmx.l.google.com` | 660 | 745 | yes |
| `alt2.aspmx.l.google.com` | 656 | 739 | yes |
| `eforward1.registrar-servers.com` | 579 | 634 | yes |
| `eforward2.registrar-servers.com` | 579 | 634 | yes |
| `eforward3.registrar-servers.com` | 579 | 634 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8282 | 8696 |
| `mail.wabblywabble.com` | 1655 | 1655 |
| `mail.wallywatts.com` | 1654 | 1654 |
| `mx4.beavis99.com` | 1237 | 1237 |
| `mx4.beavis99.net` | 1236 | 1236 |
| `smtp.yopmail.com` | 877 | 889 |
| `aero4.unstablemail.com` | 839 | 840 |
| `srv4.unstablemail.com` | 837 | 838 |
| `email.chatgpt.org.uk` | 832 | 845 |
| `emailfake.com` | 827 | 842 |
| `tinyhost.shop` | 499 | 499 |
| `mx.emlhub.com` | 487 | 487 |
| `mx.spymail.one` | 382 | 382 |
| `mx.emltmp.com` | 374 | 374 |
| `mx.emlpro.com` | 356 | 356 |
| `smtp.215.im` | 355 | 360 |
| `mx.10mail.org` | 344 | 344 |
| `mx.dropmail.me` | 335 | 335 |
| `mx156.hostedmxserver.com` | 318 | 506 |
| `mx.freeml.net` | 313 | 313 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 8869 | 9288 |
| `78.47.124.133` | 3212 | 3212 |
| `94.130.108.80` | 3212 | 3212 |
| `162.159.205.11` | 1661 | 1908 |
| `162.159.205.12` | 1661 | 1908 |
| `162.159.205.13` | 1661 | 1908 |
| `162.159.205.17` | 1658 | 1906 |
| `162.159.205.18` | 1658 | 1906 |
| `162.159.205.19` | 1658 | 1906 |
| `162.159.205.23` | 1655 | 1903 |
| `162.159.205.24` | 1655 | 1903 |
| `162.159.205.25` | 1655 | 1903 |
| `116.202.9.167` | 1549 | 1549 |
| `46.101.111.206` | 1549 | 1549 |
| `142.132.166.12` | 1543 | 1543 |
| `188.166.111.252` | 1543 | 1543 |
| `188.245.74.208` | 1213 | 1213 |
| `195.201.18.63` | 1205 | 1205 |
| `103.224.212.34` | 1162 | 1374 |
| `13.223.25.84` | 1138 | 1144 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 407 |
| High-confidence disposable IPs | 1,038 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**6091 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 6,061 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
