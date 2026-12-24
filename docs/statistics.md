# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-24 02:22 UTC**.*  
*Last DNS snapshot: **2026-12-24T02:09:05+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 111,855 |
| `domains_strict.txt` | 112,921 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **119,765** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 54,597 | 45.6% |
| A_ONLY | 4,941 | 4.1% |
| NXDOMAIN | 34,892 | 29.1% |
| NO_RECORDS | 1,054 | 0.9% |
| TIMEOUT | 24,281 | 20.3% |

**59,538 domains are mail-reachable today** (49.7%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8523 | 9055 |  |
| `route1.mx.cloudflare.net` | 2866 | 3184 | yes |
| `route2.mx.cloudflare.net` | 2866 | 3184 | yes |
| `route3.mx.cloudflare.net` | 2865 | 3183 | yes |
| `email.chatgpt.org.uk` | 2345 | 2358 |  |
| `mail.wabblywabble.com` | 1793 | 1793 |  |
| `mail.wallywatts.com` | 1792 | 1792 |  |
| `park-mx.above.com` | 1350 | 1663 | yes |
| `aero4.unstablemail.com` | 1267 | 1269 |  |
| `srv4.unstablemail.com` | 1265 | 1267 |  |
| `mx4.beavis99.com` | 1026 | 1026 |  |
| `mx4.beavis99.net` | 1025 | 1025 |  |
| `smtp.yopmail.com` | 921 | 934 |  |
| `emailfake.com` | 904 | 919 |  |
| `aspmx.l.google.com` | 899 | 987 | yes |
| `alt1.aspmx.l.google.com` | 881 | 967 | yes |
| `alt2.aspmx.l.google.com` | 879 | 963 | yes |
| `eforward1.registrar-servers.com` | 836 | 904 | yes |
| `eforward2.registrar-servers.com` | 836 | 904 | yes |
| `eforward3.registrar-servers.com` | 836 | 904 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8523 | 9055 |
| `email.chatgpt.org.uk` | 2345 | 2358 |
| `mail.wabblywabble.com` | 1793 | 1793 |
| `mail.wallywatts.com` | 1792 | 1792 |
| `aero4.unstablemail.com` | 1267 | 1269 |
| `srv4.unstablemail.com` | 1265 | 1267 |
| `mx4.beavis99.com` | 1026 | 1026 |
| `mx4.beavis99.net` | 1025 | 1025 |
| `smtp.yopmail.com` | 921 | 934 |
| `emailfake.com` | 904 | 919 |
| `tinyhost.shop` | 415 | 415 |
| `mx.emlhub.com` | 399 | 399 |
| `smtp.215.im` | 374 | 378 |
| `mx.10mail.org` | 343 | 343 |
| `mx2-hosting.jellyfish.systems` | 334 | 354 |
| `mx3-hosting.jellyfish.systems` | 334 | 354 |
| `mx1-hosting.jellyfish.systems` | 333 | 353 |
| `void.blackhole.mx` | 320 | 327 |
| `mx156.hostedmxserver.com` | 309 | 508 |
| `mail.h-email.net` | 303 | 367 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 9331 | 9869 |
| `162.159.205.23` | 2815 | 3123 |
| `162.159.205.24` | 2815 | 3123 |
| `162.159.205.25` | 2815 | 3123 |
| `162.159.205.11` | 2812 | 3118 |
| `162.159.205.12` | 2812 | 3118 |
| `162.159.205.13` | 2812 | 3118 |
| `162.159.205.17` | 2809 | 3118 |
| `162.159.205.18` | 2809 | 3118 |
| `162.159.205.19` | 2809 | 3118 |
| `158.101.127.66` | 2516 | 2516 |
| `78.47.124.133` | 2494 | 2494 |
| `94.130.108.80` | 2494 | 2494 |
| `142.132.166.12` | 1710 | 1710 |
| `188.166.111.252` | 1710 | 1710 |
| `116.202.9.167` | 1707 | 1707 |
| `46.101.111.206` | 1707 | 1707 |
| `201.3.122.6` | 1537 | 1703 |
| `103.224.212.34` | 1275 | 1571 |
| `146.190.212.90` | 1239 | 1241 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 459 |
| High-confidence disposable IPs | 1,138 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**8572 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 8,542 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
