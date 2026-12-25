# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-25 02:30 UTC**.*  
*Last DNS snapshot: **2026-12-25T02:19:23+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 111,850 |
| `domains_strict.txt` | 112,916 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **119,856** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 51,100 | 42.6% |
| A_ONLY | 4,669 | 3.9% |
| NXDOMAIN | 33,798 | 28.2% |
| NO_RECORDS | 858 | 0.7% |
| TIMEOUT | 29,431 | 24.6% |

**55,769 domains are mail-reachable today** (46.5%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8249 | 8781 |  |
| `route1.mx.cloudflare.net` | 2737 | 3058 | yes |
| `route2.mx.cloudflare.net` | 2737 | 3058 | yes |
| `route3.mx.cloudflare.net` | 2736 | 3057 | yes |
| `email.chatgpt.org.uk` | 2037 | 2050 |  |
| `mail.wabblywabble.com` | 1718 | 1718 |  |
| `mail.wallywatts.com` | 1717 | 1717 |  |
| `park-mx.above.com` | 1274 | 1618 | yes |
| `aero4.unstablemail.com` | 1204 | 1205 |  |
| `srv4.unstablemail.com` | 1202 | 1203 |  |
| `mx4.beavis99.com` | 983 | 983 |  |
| `mx4.beavis99.net` | 982 | 982 |  |
| `aspmx.l.google.com` | 867 | 953 | yes |
| `alt1.aspmx.l.google.com` | 848 | 932 | yes |
| `alt2.aspmx.l.google.com` | 847 | 929 | yes |
| `eforward1.registrar-servers.com` | 803 | 873 | yes |
| `eforward2.registrar-servers.com` | 803 | 873 | yes |
| `eforward3.registrar-servers.com` | 803 | 873 | yes |
| `eforward4.registrar-servers.com` | 803 | 873 | yes |
| `eforward5.registrar-servers.com` | 803 | 873 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8249 | 8781 |
| `email.chatgpt.org.uk` | 2037 | 2050 |
| `mail.wabblywabble.com` | 1718 | 1718 |
| `mail.wallywatts.com` | 1717 | 1717 |
| `aero4.unstablemail.com` | 1204 | 1205 |
| `srv4.unstablemail.com` | 1202 | 1203 |
| `mx4.beavis99.com` | 983 | 983 |
| `mx4.beavis99.net` | 982 | 982 |
| `emailfake.com` | 800 | 815 |
| `smtp.yopmail.com` | 478 | 491 |
| `mx.emlhub.com` | 387 | 387 |
| `mx2-hosting.jellyfish.systems` | 320 | 341 |
| `mx3-hosting.jellyfish.systems` | 320 | 341 |
| `mx1-hosting.jellyfish.systems` | 319 | 340 |
| `mx156.hostedmxserver.com` | 298 | 497 |
| `void.blackhole.mx` | 293 | 312 |
| `mail.h-email.net` | 289 | 354 |
| `mx1.hostinger.com` | 275 | 301 |
| `mx2.hostinger.com` | 274 | 300 |
| `tinyhost.shop` | 273 | 273 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 8839 | 9377 |
| `162.159.205.11` | 2658 | 2967 |
| `162.159.205.12` | 2658 | 2967 |
| `162.159.205.13` | 2658 | 2967 |
| `162.159.205.23` | 2656 | 2967 |
| `162.159.205.24` | 2656 | 2967 |
| `162.159.205.25` | 2656 | 2967 |
| `162.159.205.17` | 2654 | 2966 |
| `162.159.205.18` | 2654 | 2966 |
| `162.159.205.19` | 2654 | 2966 |
| `158.101.127.66` | 2141 | 2141 |
| `78.47.124.133` | 1964 | 1964 |
| `94.130.108.80` | 1964 | 1964 |
| `142.132.166.12` | 1623 | 1623 |
| `188.166.111.252` | 1623 | 1623 |
| `116.202.9.167` | 1621 | 1621 |
| `46.101.111.206` | 1621 | 1621 |
| `201.3.122.6` | 1416 | 1627 |
| `103.224.212.34` | 1196 | 1523 |
| `146.190.212.90` | 1162 | 1163 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 439 |
| High-confidence disposable IPs | 1,067 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**8186 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 8,156 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
