# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-28 02:24 UTC**.*  
*Last DNS snapshot: **2026-12-28T02:10:43+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 112,825 |
| `domains_strict.txt` | 113,891 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **121,103** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 53,470 | 44.2% |
| A_ONLY | 4,735 | 3.9% |
| NXDOMAIN | 33,890 | 28.0% |
| NO_RECORDS | 866 | 0.7% |
| TIMEOUT | 28,142 | 23.2% |

**58,205 domains are mail-reachable today** (48.1%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8787 | 9319 |  |
| `email.chatgpt.org.uk` | 3227 | 3240 |  |
| `route1.mx.cloudflare.net` | 2790 | 3114 | yes |
| `route2.mx.cloudflare.net` | 2790 | 3114 | yes |
| `route3.mx.cloudflare.net` | 2789 | 3113 | yes |
| `mail.wabblywabble.com` | 1724 | 1724 |  |
| `mail.wallywatts.com` | 1723 | 1723 |  |
| `park-mx.above.com` | 1367 | 1719 | yes |
| `aero4.unstablemail.com` | 1211 | 1214 |  |
| `srv4.unstablemail.com` | 1209 | 1212 |  |
| `mx4.beavis99.com` | 986 | 986 |  |
| `mx4.beavis99.net` | 985 | 985 |  |
| `aspmx.l.google.com` | 875 | 970 | yes |
| `alt1.aspmx.l.google.com` | 857 | 949 | yes |
| `alt2.aspmx.l.google.com` | 856 | 946 | yes |
| `eforward1.registrar-servers.com` | 812 | 882 | yes |
| `eforward2.registrar-servers.com` | 812 | 882 | yes |
| `eforward3.registrar-servers.com` | 812 | 882 | yes |
| `eforward4.registrar-servers.com` | 812 | 882 | yes |
| `eforward5.registrar-servers.com` | 812 | 882 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8787 | 9319 |
| `email.chatgpt.org.uk` | 3227 | 3240 |
| `mail.wabblywabble.com` | 1724 | 1724 |
| `mail.wallywatts.com` | 1723 | 1723 |
| `aero4.unstablemail.com` | 1211 | 1214 |
| `srv4.unstablemail.com` | 1209 | 1212 |
| `mx4.beavis99.com` | 986 | 986 |
| `mx4.beavis99.net` | 985 | 985 |
| `emailfake.com` | 792 | 807 |
| `smtp.yopmail.com` | 470 | 483 |
| `mx.emlhub.com` | 387 | 387 |
| `mx2-hosting.jellyfish.systems` | 323 | 346 |
| `mx3-hosting.jellyfish.systems` | 323 | 346 |
| `mx1-hosting.jellyfish.systems` | 322 | 345 |
| `void.blackhole.mx` | 315 | 322 |
| `mx156.hostedmxserver.com` | 308 | 509 |
| `mail.h-email.net` | 299 | 361 |
| `tinyhost.shop` | 291 | 291 |
| `mx1.hostinger.com` | 275 | 302 |
| `mx2.hostinger.com` | 274 | 301 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 9478 | 10016 |
| `158.101.127.66` | 3316 | 3317 |
| `162.159.205.11` | 2719 | 3031 |
| `162.159.205.12` | 2719 | 3031 |
| `162.159.205.13` | 2719 | 3031 |
| `162.159.205.17` | 2717 | 3032 |
| `162.159.205.18` | 2717 | 3032 |
| `162.159.205.19` | 2717 | 3032 |
| `162.159.205.23` | 2714 | 3028 |
| `162.159.205.24` | 2714 | 3028 |
| `162.159.205.25` | 2714 | 3028 |
| `78.47.124.133` | 1960 | 1960 |
| `94.130.108.80` | 1960 | 1960 |
| `142.132.166.12` | 1635 | 1635 |
| `188.166.111.252` | 1635 | 1635 |
| `116.202.9.167` | 1629 | 1629 |
| `46.101.111.206` | 1629 | 1629 |
| `201.3.122.6` | 1455 | 1668 |
| `103.224.212.34` | 1312 | 1646 |
| `146.190.212.90` | 1166 | 1169 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 445 |
| High-confidence disposable IPs | 1,134 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**8357 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 8,327 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
