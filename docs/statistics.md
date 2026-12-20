# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-20 02:20 UTC**.*  
*Last DNS snapshot: **2026-12-20T02:11:18+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 111,800 |
| `domains_strict.txt` | 112,866 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **119,285** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 50,251 | 42.1% |
| A_ONLY | 3,967 | 3.3% |
| NXDOMAIN | 29,067 | 24.4% |
| NO_RECORDS | 811 | 0.7% |
| TIMEOUT | 35,189 | 29.5% |

**54,218 domains are mail-reachable today** (45.5%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8091 | 8625 |  |
| `route1.mx.cloudflare.net` | 2688 | 2987 | yes |
| `route2.mx.cloudflare.net` | 2688 | 2987 | yes |
| `route3.mx.cloudflare.net` | 2688 | 2987 | yes |
| `email.chatgpt.org.uk` | 2357 | 2370 |  |
| `mail.wabblywabble.com` | 1657 | 1657 |  |
| `mail.wallywatts.com` | 1656 | 1656 |  |
| `park-mx.above.com` | 1235 | 1530 | yes |
| `aero4.unstablemail.com` | 1182 | 1184 |  |
| `srv4.unstablemail.com` | 1180 | 1182 |  |
| `mx4.beavis99.com` | 839 | 839 |  |
| `mx4.beavis99.net` | 838 | 838 |  |
| `aspmx.l.google.com` | 824 | 911 | yes |
| `alt1.aspmx.l.google.com` | 814 | 898 | yes |
| `alt2.aspmx.l.google.com` | 807 | 889 | yes |
| `eforward1.registrar-servers.com` | 787 | 844 | yes |
| `eforward2.registrar-servers.com` | 787 | 844 | yes |
| `eforward3.registrar-servers.com` | 787 | 844 | yes |
| `eforward4.registrar-servers.com` | 787 | 844 | yes |
| `eforward5.registrar-servers.com` | 787 | 844 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8091 | 8625 |
| `email.chatgpt.org.uk` | 2357 | 2370 |
| `mail.wabblywabble.com` | 1657 | 1657 |
| `mail.wallywatts.com` | 1656 | 1656 |
| `aero4.unstablemail.com` | 1182 | 1184 |
| `srv4.unstablemail.com` | 1180 | 1182 |
| `mx4.beavis99.com` | 839 | 839 |
| `mx4.beavis99.net` | 838 | 838 |
| `emailfake.com` | 747 | 762 |
| `smtp.yopmail.com` | 731 | 743 |
| `tinyhost.shop` | 367 | 367 |
| `mx.emlhub.com` | 360 | 360 |
| `smtp.215.im` | 331 | 335 |
| `mx2-hosting.jellyfish.systems` | 312 | 330 |
| `mx3-hosting.jellyfish.systems` | 312 | 330 |
| `mx1-hosting.jellyfish.systems` | 311 | 329 |
| `void.blackhole.mx` | 304 | 319 |
| `mx156.hostedmxserver.com` | 285 | 484 |
| `mx.10mail.org` | 279 | 279 |
| `mail.h-email.net` | 278 | 348 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 8587 | 9127 |
| `162.159.205.11` | 2607 | 2896 |
| `162.159.205.12` | 2607 | 2896 |
| `162.159.205.13` | 2607 | 2896 |
| `162.159.205.17` | 2604 | 2894 |
| `162.159.205.18` | 2604 | 2894 |
| `162.159.205.19` | 2604 | 2894 |
| `162.159.205.23` | 2602 | 2892 |
| `162.159.205.24` | 2602 | 2892 |
| `162.159.205.25` | 2602 | 2892 |
| `158.101.127.66` | 2540 | 2540 |
| `78.47.124.133` | 1911 | 1911 |
| `94.130.108.80` | 1911 | 1911 |
| `201.3.122.6` | 1646 | 1668 |
| `116.202.9.167` | 1545 | 1545 |
| `46.101.111.206` | 1545 | 1545 |
| `142.132.166.12` | 1536 | 1536 |
| `188.166.111.252` | 1536 | 1536 |
| `103.224.212.34` | 1150 | 1431 |
| `146.190.212.90` | 1133 | 1135 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 426 |
| High-confidence disposable IPs | 1,070 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**7998 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 7,968 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
