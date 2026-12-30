# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-30 02:21 UTC**.*  
*Last DNS snapshot: **2026-12-30T02:12:03+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 113,396 |
| `domains_strict.txt` | 114,462 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **121,907** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 61,806 | 50.7% |
| A_ONLY | 6,407 | 5.3% |
| NXDOMAIN | 43,778 | 35.9% |
| NO_RECORDS | 1,079 | 0.9% |
| TIMEOUT | 8,837 | 7.2% |

**68,213 domains are mail-reachable today** (56.0%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 9963 | 10495 |  |
| `email.chatgpt.org.uk` | 4308 | 4321 |  |
| `route1.mx.cloudflare.net` | 3180 | 3507 | yes |
| `route2.mx.cloudflare.net` | 3179 | 3506 | yes |
| `route3.mx.cloudflare.net` | 3178 | 3505 | yes |
| `mail.wabblywabble.com` | 2099 | 2099 |  |
| `mail.wallywatts.com` | 2098 | 2098 |  |
| `park-mx.above.com` | 1571 | 1920 | yes |
| `aero4.unstablemail.com` | 1325 | 1329 |  |
| `srv4.unstablemail.com` | 1323 | 1327 |  |
| `mx4.beavis99.com` | 1288 | 1288 |  |
| `mx4.beavis99.net` | 1287 | 1287 |  |
| `aspmx.l.google.com` | 992 | 1087 | yes |
| `alt1.aspmx.l.google.com` | 974 | 1066 | yes |
| `alt2.aspmx.l.google.com` | 970 | 1060 | yes |
| `emailfake.com` | 889 | 904 |  |
| `eforward1.registrar-servers.com` | 887 | 959 | yes |
| `eforward2.registrar-servers.com` | 887 | 959 | yes |
| `eforward3.registrar-servers.com` | 887 | 959 | yes |
| `eforward4.registrar-servers.com` | 887 | 959 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 9963 | 10495 |
| `email.chatgpt.org.uk` | 4308 | 4321 |
| `mail.wabblywabble.com` | 2099 | 2099 |
| `mail.wallywatts.com` | 2098 | 2098 |
| `aero4.unstablemail.com` | 1325 | 1329 |
| `srv4.unstablemail.com` | 1323 | 1327 |
| `mx4.beavis99.com` | 1288 | 1288 |
| `mx4.beavis99.net` | 1287 | 1287 |
| `emailfake.com` | 889 | 904 |
| `smtp.yopmail.com` | 493 | 506 |
| `mx.emlhub.com` | 477 | 477 |
| `mx156.hostedmxserver.com` | 375 | 577 |
| `mx.spymail.one` | 360 | 360 |
| `mx.emltmp.com` | 359 | 359 |
| `tinyhost.shop` | 358 | 358 |
| `mx2-hosting.jellyfish.systems` | 347 | 368 |
| `mx3-hosting.jellyfish.systems` | 347 | 368 |
| `mx1-hosting.jellyfish.systems` | 346 | 367 |
| `mx.emlpro.com` | 344 | 344 |
| `mail.h-email.net` | 340 | 416 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 11027 | 11565 |
| `158.101.127.66` | 4525 | 4526 |
| `162.159.205.17` | 3180 | 3498 |
| `162.159.205.18` | 3180 | 3498 |
| `162.159.205.19` | 3180 | 3498 |
| `162.159.205.11` | 3179 | 3494 |
| `162.159.205.12` | 3179 | 3494 |
| `162.159.205.13` | 3179 | 3494 |
| `162.159.205.23` | 3174 | 3491 |
| `162.159.205.24` | 3174 | 3491 |
| `162.159.205.25` | 3174 | 3491 |
| `78.47.124.133` | 2660 | 2660 |
| `94.130.108.80` | 2660 | 2660 |
| `116.202.9.167` | 2077 | 2077 |
| `46.101.111.206` | 2077 | 2077 |
| `142.132.166.12` | 2074 | 2074 |
| `188.166.111.252` | 2074 | 2074 |
| `103.224.212.34` | 1554 | 1885 |
| `201.3.122.6` | 1530 | 1735 |
| `146.190.212.90` | 1301 | 1305 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 474 |
| High-confidence disposable IPs | 1,217 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**9475 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 9,445 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
