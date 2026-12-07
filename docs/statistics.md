# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-07 02:22 UTC**.*  
*Last DNS snapshot: **2026-12-07T02:13:09+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 109,581 |
| `domains_strict.txt` | 110,645 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **116,272** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 39,752 | 34.2% |
| A_ONLY | 4,700 | 4.0% |
| NXDOMAIN | 35,328 | 30.4% |
| NO_RECORDS | 895 | 0.8% |
| TIMEOUT | 35,597 | 30.6% |

**44,452 domains are mail-reachable today** (38.2%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8106 | 8520 |  |
| `route2.mx.cloudflare.net` | 1482 | 1739 | yes |
| `route3.mx.cloudflare.net` | 1482 | 1739 | yes |
| `route1.mx.cloudflare.net` | 1481 | 1738 | yes |
| `mail.wabblywabble.com` | 1355 | 1355 |  |
| `mail.wallywatts.com` | 1354 | 1354 |  |
| `park-mx.above.com` | 1030 | 1252 | yes |
| `mx4.beavis99.com` | 915 | 915 |  |
| `mx4.beavis99.net` | 914 | 914 |  |
| `aero4.unstablemail.com` | 696 | 697 |  |
| `srv4.unstablemail.com` | 694 | 695 |  |
| `email.chatgpt.org.uk` | 684 | 697 |  |
| `smtp.yopmail.com` | 678 | 690 |  |
| `emailfake.com` | 618 | 633 |  |
| `aspmx.l.google.com` | 555 | 642 | yes |
| `alt1.aspmx.l.google.com` | 548 | 633 | yes |
| `alt2.aspmx.l.google.com` | 543 | 626 | yes |
| `eforward1.registrar-servers.com` | 473 | 528 | yes |
| `eforward2.registrar-servers.com` | 473 | 528 | yes |
| `eforward3.registrar-servers.com` | 473 | 528 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8106 | 8520 |
| `mail.wabblywabble.com` | 1355 | 1355 |
| `mail.wallywatts.com` | 1354 | 1354 |
| `mx4.beavis99.com` | 915 | 915 |
| `mx4.beavis99.net` | 914 | 914 |
| `aero4.unstablemail.com` | 696 | 697 |
| `srv4.unstablemail.com` | 694 | 695 |
| `email.chatgpt.org.uk` | 684 | 697 |
| `smtp.yopmail.com` | 678 | 690 |
| `emailfake.com` | 618 | 633 |
| `mx.emlhub.com` | 415 | 415 |
| `tinyhost.shop` | 414 | 414 |
| `smtp.215.im` | 307 | 312 |
| `email.gravityengine.cc` | 297 | 297 |
| `mx.emltmp.com` | 288 | 288 |
| `mx.spymail.one` | 285 | 285 |
| `mx.10mail.org` | 281 | 281 |
| `mx156.hostedmxserver.com` | 267 | 455 |
| `mx.emlpro.com` | 265 | 265 |
| `mx.dropmail.me` | 237 | 237 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 8317 | 8736 |
| `78.47.124.133` | 2351 | 2351 |
| `94.130.108.80` | 2351 | 2351 |
| `162.159.205.23` | 1263 | 1511 |
| `162.159.205.24` | 1263 | 1511 |
| `162.159.205.25` | 1263 | 1511 |
| `162.159.205.11` | 1261 | 1508 |
| `162.159.205.12` | 1261 | 1508 |
| `162.159.205.13` | 1261 | 1508 |
| `162.159.205.17` | 1259 | 1507 |
| `162.159.205.18` | 1259 | 1507 |
| `162.159.205.19` | 1259 | 1507 |
| `116.202.9.167` | 1205 | 1205 |
| `46.101.111.206` | 1205 | 1205 |
| `142.132.166.12` | 1193 | 1193 |
| `188.166.111.252` | 1193 | 1193 |
| `158.101.127.66` | 944 | 944 |
| `103.224.212.34` | 926 | 1138 |
| `188.245.74.208` | 842 | 842 |
| `195.201.18.63` | 833 | 833 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 359 |
| High-confidence disposable IPs | 907 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**4984 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 4,954 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
