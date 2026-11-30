# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-11-30 02:46 UTC**.*  
*Last DNS snapshot: **2026-11-30T02:39:40+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 109,355 |
| `domains_strict.txt` | 110,418 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **115,641** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 40,608 | 35.1% |
| A_ONLY | 1,800 | 1.6% |
| NXDOMAIN | 16,797 | 14.5% |
| NO_RECORDS | 536 | 0.5% |
| TIMEOUT | 55,900 | 48.3% |

**42,408 domains are mail-reachable today** (36.7%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 7433 | 7873 |  |
| `route1.mx.cloudflare.net` | 2107 | 2358 | yes |
| `route2.mx.cloudflare.net` | 2107 | 2358 | yes |
| `route3.mx.cloudflare.net` | 2106 | 2357 | yes |
| `mail.wabblywabble.com` | 1154 | 1154 |  |
| `mail.wallywatts.com` | 1154 | 1154 |  |
| `aero4.unstablemail.com` | 1035 | 1037 |  |
| `srv4.unstablemail.com` | 1033 | 1035 |  |
| `park-mx.above.com` | 933 | 1114 | yes |
| `smtp.yopmail.com` | 772 | 785 |  |
| `smtp.google.com` | 752 | 806 | yes |
| `aspmx.l.google.com` | 673 | 759 | yes |
| `alt1.aspmx.l.google.com` | 665 | 749 | yes |
| `alt2.aspmx.l.google.com` | 663 | 745 | yes |
| `eforward1.registrar-servers.com` | 657 | 710 | yes |
| `eforward2.registrar-servers.com` | 657 | 710 | yes |
| `eforward3.registrar-servers.com` | 657 | 710 | yes |
| `eforward4.registrar-servers.com` | 657 | 710 | yes |
| `eforward5.registrar-servers.com` | 657 | 710 | yes |
| `emailfake.com` | 635 | 649 |  |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 7433 | 7873 |
| `mail.wabblywabble.com` | 1154 | 1154 |
| `mail.wallywatts.com` | 1154 | 1154 |
| `aero4.unstablemail.com` | 1035 | 1037 |
| `srv4.unstablemail.com` | 1033 | 1035 |
| `smtp.yopmail.com` | 772 | 785 |
| `emailfake.com` | 635 | 649 |
| `email.chatgpt.org.uk` | 587 | 600 |
| `mx4.beavis99.com` | 493 | 494 |
| `mx4.beavis99.net` | 492 | 493 |
| `smtp.215.im` | 336 | 341 |
| `mx1.timeweb.ru` | 327 | 359 |
| `mx2.timeweb.ru` | 327 | 359 |
| `tinyhost.shop` | 307 | 307 |
| `void.blackhole.mx` | 299 | 305 |
| `mx2-hosting.jellyfish.systems` | 288 | 306 |
| `mx3-hosting.jellyfish.systems` | 288 | 306 |
| `mx1-hosting.jellyfish.systems` | 287 | 305 |
| `mx.10mail.org` | 281 | 281 |
| `mx.emlhub.com` | 269 | 269 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 7686 | 8127 |
| `162.159.205.17` | 1983 | 2224 |
| `162.159.205.18` | 1983 | 2224 |
| `162.159.205.19` | 1983 | 2224 |
| `162.159.205.23` | 1982 | 2223 |
| `162.159.205.24` | 1982 | 2223 |
| `162.159.205.25` | 1982 | 2223 |
| `162.159.205.11` | 1977 | 2217 |
| `162.159.205.12` | 1977 | 2217 |
| `162.159.205.13` | 1977 | 2217 |
| `201.3.122.6` | 1642 | 1652 |
| `78.47.124.133` | 1235 | 1235 |
| `94.130.108.80` | 1235 | 1235 |
| `116.202.9.167` | 1004 | 1004 |
| `46.101.111.206` | 1004 | 1004 |
| `142.132.166.12` | 1001 | 1001 |
| `188.166.111.252` | 1001 | 1001 |
| `146.190.223.124` | 966 | 968 |
| `146.190.212.90` | 965 | 967 |
| `103.224.212.34` | 837 | 1013 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 359 |
| High-confidence disposable IPs | 901 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**6554 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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
| `007jlbu.com` | `route1.mx.cloudflare.net` |
| `007jlkw.com` | `route1.mx.cloudflare.net` |
| `007jlphp.com` | `route1.mx.cloudflare.net` |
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


*… and 6,524 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
