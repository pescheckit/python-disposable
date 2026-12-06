# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-06 02:22 UTC**.*  
*Last DNS snapshot: **2026-12-06T02:12:46+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 109,462 |
| `domains_strict.txt` | 110,526 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **116,140** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 33,207 | 28.6% |
| A_ONLY | 3,407 | 2.9% |
| NXDOMAIN | 26,443 | 22.8% |
| NO_RECORDS | 683 | 0.6% |
| TIMEOUT | 52,400 | 45.1% |

**36,614 domains are mail-reachable today** (31.5%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 6320 | 6739 |  |
| `route2.mx.cloudflare.net` | 1243 | 1500 | yes |
| `route3.mx.cloudflare.net` | 1243 | 1500 | yes |
| `route1.mx.cloudflare.net` | 1242 | 1499 | yes |
| `mail.wabblywabble.com` | 1079 | 1079 |  |
| `mail.wallywatts.com` | 1078 | 1078 |  |
| `park-mx.above.com` | 793 | 1018 | yes |
| `mx4.beavis99.com` | 662 | 662 |  |
| `mx4.beavis99.net` | 661 | 661 |  |
| `smtp.yopmail.com` | 646 | 658 |  |
| `aero4.unstablemail.com` | 616 | 618 |  |
| `srv4.unstablemail.com` | 614 | 616 |  |
| `email.chatgpt.org.uk` | 613 | 626 |  |
| `emailfake.com` | 537 | 552 |  |
| `aspmx.l.google.com` | 461 | 548 | yes |
| `alt1.aspmx.l.google.com` | 458 | 543 | yes |
| `alt2.aspmx.l.google.com` | 456 | 539 | yes |
| `eforward1.registrar-servers.com` | 393 | 448 | yes |
| `eforward2.registrar-servers.com` | 393 | 448 | yes |
| `eforward3.registrar-servers.com` | 393 | 448 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 6320 | 6739 |
| `mail.wabblywabble.com` | 1079 | 1079 |
| `mail.wallywatts.com` | 1078 | 1078 |
| `mx4.beavis99.com` | 662 | 662 |
| `mx4.beavis99.net` | 661 | 661 |
| `smtp.yopmail.com` | 646 | 658 |
| `aero4.unstablemail.com` | 616 | 618 |
| `srv4.unstablemail.com` | 614 | 616 |
| `email.chatgpt.org.uk` | 613 | 626 |
| `emailfake.com` | 537 | 552 |
| `tinyhost.shop` | 370 | 370 |
| `mx.emlhub.com` | 351 | 351 |
| `smtp.215.im` | 299 | 303 |
| `mx.10mail.org` | 281 | 281 |
| `mx156.hostedmxserver.com` | 220 | 407 |
| `mx.emltmp.com` | 217 | 217 |
| `mx.emlpro.com` | 211 | 211 |
| `mx.spymail.one` | 209 | 209 |
| `email.gravityengine.cc` | 198 | 198 |
| `mail.h-email.net` | 188 | 246 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 6172 | 6596 |
| `78.47.124.133` | 1809 | 1809 |
| `94.130.108.80` | 1809 | 1809 |
| `162.159.205.23` | 981 | 1229 |
| `162.159.205.24` | 981 | 1229 |
| `162.159.205.25` | 981 | 1229 |
| `162.159.205.11` | 978 | 1225 |
| `162.159.205.12` | 978 | 1225 |
| `162.159.205.13` | 978 | 1225 |
| `162.159.205.17` | 975 | 1223 |
| `162.159.205.18` | 975 | 1223 |
| `162.159.205.19` | 975 | 1223 |
| `116.202.9.167` | 890 | 890 |
| `46.101.111.206` | 890 | 890 |
| `142.132.166.12` | 889 | 889 |
| `188.166.111.252` | 889 | 889 |
| `158.101.127.66` | 748 | 748 |
| `103.224.212.34` | 677 | 892 |
| `87.98.164.155` | 642 | 652 |
| `13.223.25.84` | 579 | 585 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 325 |
| High-confidence disposable IPs | 761 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**4078 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 4,048 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
