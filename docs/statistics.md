# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-03 02:58 UTC**.*  
*Last DNS snapshot: **2026-12-03T02:58:32+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 109,420 |
| `domains_strict.txt` | 110,483 |
| `domains_inferred.txt` (opt-in) | 3 |

## Reachability

Of **115,877** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 25,625 | 22.1% |
| A_ONLY | 1,548 | 1.3% |
| NXDOMAIN | 15,435 | 13.3% |
| NO_RECORDS | 417 | 0.4% |
| TIMEOUT | 72,852 | 62.9% |

**27,173 domains are mail-reachable today** (23.4%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 5178 | 5594 |  |
| `route1.mx.cloudflare.net` | 910 | 1172 | yes |
| `route2.mx.cloudflare.net` | 910 | 1172 | yes |
| `route3.mx.cloudflare.net` | 910 | 1172 | yes |
| `mail.wabblywabble.com` | 624 | 624 |  |
| `mail.wallywatts.com` | 624 | 624 |  |
| `smtp.yopmail.com` | 624 | 635 |  |
| `park-mx.above.com` | 586 | 786 | yes |
| `email.chatgpt.org.uk` | 521 | 534 |  |
| `aero4.unstablemail.com` | 459 | 461 |  |
| `srv4.unstablemail.com` | 457 | 459 |  |
| `emailfake.com` | 428 | 443 |  |
| `mx4.beavis99.com` | 388 | 388 |  |
| `mx4.beavis99.net` | 387 | 387 |  |
| `aspmx.l.google.com` | 306 | 394 | yes |
| `alt1.aspmx.l.google.com` | 304 | 390 | yes |
| `alt2.aspmx.l.google.com` | 304 | 388 | yes |
| `smtp.215.im` | 297 | 301 |  |
| `eforward1.registrar-servers.com` | 292 | 346 | yes |
| `eforward2.registrar-servers.com` | 292 | 346 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 5178 | 5594 |
| `mail.wabblywabble.com` | 624 | 624 |
| `mail.wallywatts.com` | 624 | 624 |
| `smtp.yopmail.com` | 624 | 635 |
| `email.chatgpt.org.uk` | 521 | 534 |
| `aero4.unstablemail.com` | 459 | 461 |
| `srv4.unstablemail.com` | 457 | 459 |
| `emailfake.com` | 428 | 443 |
| `mx4.beavis99.com` | 388 | 388 |
| `mx4.beavis99.net` | 387 | 387 |
| `smtp.215.im` | 297 | 301 |
| `tinyhost.shop` | 285 | 285 |
| `mx.10mail.org` | 281 | 281 |
| `mx.emlhub.com` | 258 | 258 |
| `mx.10mail.xyz` | 171 | 171 |
| `mx37.m1bp.com` | 158 | 160 |
| `mx37.mb5p.com` | 158 | 160 |
| `mx156.hostedmxserver.com` | 141 | 326 |
| `email.gravityengine.cc` | 138 | 138 |
| `mail.h-email.net` | 132 | 190 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 4643 | 5064 |
| `78.47.124.133` | 1116 | 1116 |
| `94.130.108.80` | 1116 | 1116 |
| `162.159.205.23` | 595 | 848 |
| `162.159.205.24` | 595 | 848 |
| `162.159.205.25` | 595 | 848 |
| `162.159.205.17` | 593 | 846 |
| `162.159.205.18` | 593 | 846 |
| `162.159.205.19` | 593 | 846 |
| `162.159.205.11` | 591 | 843 |
| `162.159.205.12` | 591 | 843 |
| `162.159.205.13` | 591 | 843 |
| `87.98.164.155` | 583 | 591 |
| `158.101.127.66` | 559 | 559 |
| `103.224.212.34` | 437 | 630 |
| `116.202.9.167` | 377 | 377 |
| `46.101.111.206` | 377 | 377 |
| `142.132.166.12` | 372 | 372 |
| `188.166.111.252` | 372 | 372 |
| `147.182.130.78` | 300 | 474 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 254 |
| High-confidence disposable IPs | 497 |
| Promoted to `domains_inferred.txt` | 3 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**2996 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 2,966 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
