# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-14 02:24 UTC**.*  
*Last DNS snapshot: **2026-12-14T02:15:14+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 110,207 |
| `domains_strict.txt` | 111,272 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **117,367** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 57,955 | 49.4% |
| A_ONLY | 5,617 | 4.8% |
| NXDOMAIN | 39,202 | 33.4% |
| NO_RECORDS | 1,189 | 1.0% |
| TIMEOUT | 13,404 | 11.4% |

**63,572 domains are mail-reachable today** (54.2%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 9943 | 10480 |  |
| `route1.mx.cloudflare.net` | 2957 | 3219 | yes |
| `route2.mx.cloudflare.net` | 2957 | 3219 | yes |
| `route3.mx.cloudflare.net` | 2956 | 3218 | yes |
| `mail.wabblywabble.com` | 1935 | 1935 |  |
| `mail.wallywatts.com` | 1934 | 1934 |  |
| `park-mx.above.com` | 1564 | 1806 | yes |
| `email.chatgpt.org.uk` | 1350 | 1363 |  |
| `aero4.unstablemail.com` | 1308 | 1308 |  |
| `srv4.unstablemail.com` | 1306 | 1306 |  |
| `mx4.beavis99.com` | 1176 | 1177 |  |
| `mx4.beavis99.net` | 1175 | 1176 |  |
| `emailfake.com` | 985 | 1000 |  |
| `smtp.yopmail.com` | 972 | 984 |  |
| `aspmx.l.google.com` | 933 | 1022 | yes |
| `alt1.aspmx.l.google.com` | 914 | 1001 | yes |
| `alt2.aspmx.l.google.com` | 909 | 994 | yes |
| `eforward1.registrar-servers.com` | 901 | 957 | yes |
| `eforward2.registrar-servers.com` | 901 | 957 | yes |
| `eforward3.registrar-servers.com` | 901 | 957 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 9943 | 10480 |
| `mail.wabblywabble.com` | 1935 | 1935 |
| `mail.wallywatts.com` | 1934 | 1934 |
| `email.chatgpt.org.uk` | 1350 | 1363 |
| `aero4.unstablemail.com` | 1308 | 1308 |
| `srv4.unstablemail.com` | 1306 | 1306 |
| `mx4.beavis99.com` | 1176 | 1177 |
| `mx4.beavis99.net` | 1175 | 1176 |
| `emailfake.com` | 985 | 1000 |
| `smtp.yopmail.com` | 972 | 984 |
| `tinyhost.shop` | 476 | 476 |
| `mx.emlhub.com` | 444 | 444 |
| `smtp.215.im` | 389 | 393 |
| `mx2.timeweb.ru` | 373 | 405 |
| `mx1.timeweb.ru` | 372 | 404 |
| `mail.h-email.net` | 354 | 417 |
| `mx156.hostedmxserver.com` | 353 | 548 |
| `mx.spymail.one` | 345 | 345 |
| `mx.10mail.org` | 344 | 344 |
| `void.blackhole.mx` | 340 | 342 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 11134 | 11677 |
| `162.159.205.23` | 2952 | 3205 |
| `162.159.205.24` | 2952 | 3205 |
| `162.159.205.25` | 2952 | 3205 |
| `162.159.205.11` | 2950 | 3202 |
| `162.159.205.12` | 2950 | 3202 |
| `162.159.205.13` | 2950 | 3202 |
| `162.159.205.17` | 2949 | 3202 |
| `162.159.205.18` | 2949 | 3202 |
| `162.159.205.19` | 2949 | 3202 |
| `78.47.124.133` | 2911 | 2911 |
| `94.130.108.80` | 2911 | 2911 |
| `116.202.9.167` | 1889 | 1889 |
| `46.101.111.206` | 1889 | 1889 |
| `142.132.166.12` | 1862 | 1862 |
| `188.166.111.252` | 1862 | 1862 |
| `201.3.122.6` | 1724 | 1752 |
| `158.101.127.66` | 1657 | 1657 |
| `103.224.212.34` | 1535 | 1767 |
| `146.190.212.90` | 1286 | 1286 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 471 |
| High-confidence disposable IPs | 1,204 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**9202 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 9,172 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
