# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-05 02:22 UTC**.*  
*Last DNS snapshot: **2026-12-05T02:09:40+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 109,191 |
| `domains_strict.txt` | 110,255 |
| `domains_inferred.txt` (opt-in) | 3 |

## Reachability

Of **116,059** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 25,783 | 22.2% |
| A_ONLY | 1,554 | 1.3% |
| NXDOMAIN | 15,450 | 13.3% |
| NO_RECORDS | 418 | 0.4% |
| TIMEOUT | 72,854 | 62.8% |

**27,337 domains are mail-reachable today** (23.6%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 5050 | 5596 |  |
| `route1.mx.cloudflare.net` | 924 | 1184 | yes |
| `route2.mx.cloudflare.net` | 924 | 1184 | yes |
| `route3.mx.cloudflare.net` | 924 | 1184 | yes |
| `mail.wabblywabble.com` | 624 | 624 |  |
| `mail.wallywatts.com` | 624 | 624 |  |
| `smtp.yopmail.com` | 623 | 635 |  |
| `park-mx.above.com` | 617 | 840 | yes |
| `email.chatgpt.org.uk` | 520 | 533 |  |
| `aero4.unstablemail.com` | 460 | 461 |  |
| `srv4.unstablemail.com` | 458 | 459 |  |
| `emailfake.com` | 429 | 444 |  |
| `mx4.beavis99.com` | 388 | 388 |  |
| `mx4.beavis99.net` | 387 | 387 |  |
| `aspmx.l.google.com` | 312 | 398 | yes |
| `alt1.aspmx.l.google.com` | 310 | 394 | yes |
| `alt2.aspmx.l.google.com` | 310 | 392 | yes |
| `smtp.215.im` | 297 | 301 |  |
| `eforward1.registrar-servers.com` | 293 | 348 | yes |
| `eforward2.registrar-servers.com` | 293 | 348 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 5050 | 5596 |
| `mail.wabblywabble.com` | 624 | 624 |
| `mail.wallywatts.com` | 624 | 624 |
| `smtp.yopmail.com` | 623 | 635 |
| `email.chatgpt.org.uk` | 520 | 533 |
| `aero4.unstablemail.com` | 460 | 461 |
| `srv4.unstablemail.com` | 458 | 459 |
| `emailfake.com` | 429 | 444 |
| `mx4.beavis99.com` | 388 | 388 |
| `mx4.beavis99.net` | 387 | 387 |
| `smtp.215.im` | 297 | 301 |
| `tinyhost.shop` | 284 | 284 |
| `mx.10mail.org` | 281 | 281 |
| `mx.emlhub.com` | 258 | 258 |
| `mx.10mail.xyz` | 171 | 171 |
| `mx37.m1bp.com` | 159 | 161 |
| `mx37.mb5p.com` | 159 | 161 |
| `mail.h-email.net` | 141 | 190 |
| `mx156.hostedmxserver.com` | 140 | 325 |
| `email.gravityengine.cc` | 135 | 135 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 4531 | 5068 |
| `78.47.124.133` | 1116 | 1116 |
| `94.130.108.80` | 1116 | 1116 |
| `162.159.205.23` | 607 | 858 |
| `162.159.205.24` | 607 | 858 |
| `162.159.205.25` | 607 | 858 |
| `162.159.205.17` | 606 | 857 |
| `162.159.205.18` | 606 | 857 |
| `162.159.205.19` | 606 | 857 |
| `162.159.205.11` | 605 | 855 |
| `162.159.205.12` | 605 | 855 |
| `162.159.205.13` | 605 | 855 |
| `87.98.164.155` | 582 | 591 |
| `158.101.127.66` | 555 | 555 |
| `103.224.212.34` | 468 | 681 |
| `116.202.9.167` | 377 | 377 |
| `46.101.111.206` | 377 | 377 |
| `142.132.166.12` | 372 | 372 |
| `188.166.111.252` | 372 | 372 |
| `147.182.130.78` | 302 | 474 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 254 |
| High-confidence disposable IPs | 513 |
| Promoted to `domains_inferred.txt` | 3 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**3057 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 3,027 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
