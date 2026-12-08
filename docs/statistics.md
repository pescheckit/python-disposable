# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-08 02:23 UTC**.*  
*Last DNS snapshot: **2026-12-08T02:23:16+00:00**.*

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
| MX_OK | 45,651 | 39.3% |
| A_ONLY | 6,116 | 5.3% |
| NXDOMAIN | 43,058 | 37.0% |
| NO_RECORDS | 1,188 | 1.0% |
| TIMEOUT | 20,259 | 17.4% |

**51,767 domains are mail-reachable today** (44.5%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8259 | 8673 |  |
| `route2.mx.cloudflare.net` | 1772 | 2029 | yes |
| `route1.mx.cloudflare.net` | 1771 | 2028 | yes |
| `route3.mx.cloudflare.net` | 1771 | 2028 | yes |
| `mail.wabblywabble.com` | 1601 | 1601 |  |
| `mail.wallywatts.com` | 1600 | 1600 |  |
| `park-mx.above.com` | 1257 | 1479 | yes |
| `mx4.beavis99.com` | 1197 | 1197 |  |
| `mx4.beavis99.net` | 1196 | 1196 |  |
| `smtp.yopmail.com` | 874 | 886 |  |
| `email.chatgpt.org.uk` | 838 | 851 |  |
| `emailfake.com` | 818 | 833 |  |
| `aero4.unstablemail.com` | 809 | 810 |  |
| `srv4.unstablemail.com` | 807 | 808 |  |
| `aspmx.l.google.com` | 651 | 738 | yes |
| `alt1.aspmx.l.google.com` | 639 | 724 | yes |
| `alt2.aspmx.l.google.com` | 636 | 719 | yes |
| `eforward1.registrar-servers.com` | 557 | 612 | yes |
| `eforward2.registrar-servers.com` | 557 | 612 | yes |
| `eforward3.registrar-servers.com` | 557 | 612 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8259 | 8673 |
| `mail.wabblywabble.com` | 1601 | 1601 |
| `mail.wallywatts.com` | 1600 | 1600 |
| `mx4.beavis99.com` | 1197 | 1197 |
| `mx4.beavis99.net` | 1196 | 1196 |
| `smtp.yopmail.com` | 874 | 886 |
| `email.chatgpt.org.uk` | 838 | 851 |
| `emailfake.com` | 818 | 833 |
| `aero4.unstablemail.com` | 809 | 810 |
| `srv4.unstablemail.com` | 807 | 808 |
| `tinyhost.shop` | 499 | 499 |
| `mx.emlhub.com` | 480 | 480 |
| `mx.spymail.one` | 363 | 363 |
| `mx.emltmp.com` | 360 | 360 |
| `smtp.215.im` | 356 | 361 |
| `mx.10mail.org` | 344 | 344 |
| `mx.emlpro.com` | 344 | 344 |
| `mx.dropmail.me` | 315 | 315 |
| `mx156.hostedmxserver.com` | 309 | 497 |
| `mx.freeml.net` | 302 | 302 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 8819 | 9238 |
| `78.47.124.133` | 3115 | 3115 |
| `94.130.108.80` | 3115 | 3115 |
| `162.159.205.11` | 1603 | 1850 |
| `162.159.205.12` | 1603 | 1850 |
| `162.159.205.13` | 1603 | 1850 |
| `162.159.205.17` | 1601 | 1849 |
| `162.159.205.18` | 1601 | 1849 |
| `162.159.205.19` | 1601 | 1849 |
| `162.159.205.23` | 1600 | 1848 |
| `162.159.205.24` | 1600 | 1848 |
| `162.159.205.25` | 1600 | 1848 |
| `116.202.9.167` | 1486 | 1486 |
| `46.101.111.206` | 1486 | 1486 |
| `142.132.166.12` | 1482 | 1482 |
| `188.166.111.252` | 1482 | 1482 |
| `103.224.212.34` | 1193 | 1405 |
| `188.245.74.208` | 1168 | 1168 |
| `195.201.18.63` | 1159 | 1159 |
| `158.101.127.66` | 1123 | 1123 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 397 |
| High-confidence disposable IPs | 1,009 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**5948 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 5,918 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
