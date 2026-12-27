# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-27 02:21 UTC**.*  
*Last DNS snapshot: **2026-12-27T02:21:27+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 112,583 |
| `domains_strict.txt` | 113,649 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **120,852** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 52,137 | 43.1% |
| A_ONLY | 4,701 | 3.9% |
| NXDOMAIN | 33,826 | 28.0% |
| NO_RECORDS | 861 | 0.7% |
| TIMEOUT | 29,327 | 24.3% |

**56,838 domains are mail-reachable today** (47.0%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8317 | 8849 |  |
| `email.chatgpt.org.uk` | 2908 | 2921 |  |
| `route1.mx.cloudflare.net` | 2746 | 3073 | yes |
| `route2.mx.cloudflare.net` | 2746 | 3073 | yes |
| `route3.mx.cloudflare.net` | 2745 | 3072 | yes |
| `mail.wabblywabble.com` | 1718 | 1718 |  |
| `mail.wallywatts.com` | 1717 | 1717 |  |
| `park-mx.above.com` | 1284 | 1636 | yes |
| `aero4.unstablemail.com` | 1207 | 1209 |  |
| `srv4.unstablemail.com` | 1205 | 1207 |  |
| `mx4.beavis99.com` | 983 | 983 |  |
| `mx4.beavis99.net` | 982 | 982 |  |
| `aspmx.l.google.com` | 866 | 959 | yes |
| `alt1.aspmx.l.google.com` | 848 | 938 | yes |
| `alt2.aspmx.l.google.com` | 847 | 935 | yes |
| `eforward1.registrar-servers.com` | 803 | 873 | yes |
| `eforward2.registrar-servers.com` | 803 | 873 | yes |
| `eforward3.registrar-servers.com` | 803 | 873 | yes |
| `eforward4.registrar-servers.com` | 803 | 873 | yes |
| `eforward5.registrar-servers.com` | 803 | 873 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8317 | 8849 |
| `email.chatgpt.org.uk` | 2908 | 2921 |
| `mail.wabblywabble.com` | 1718 | 1718 |
| `mail.wallywatts.com` | 1717 | 1717 |
| `aero4.unstablemail.com` | 1207 | 1209 |
| `srv4.unstablemail.com` | 1205 | 1207 |
| `mx4.beavis99.com` | 983 | 983 |
| `mx4.beavis99.net` | 982 | 982 |
| `emailfake.com` | 786 | 801 |
| `smtp.yopmail.com` | 470 | 483 |
| `mx.emlhub.com` | 387 | 387 |
| `mx2-hosting.jellyfish.systems` | 319 | 342 |
| `mx3-hosting.jellyfish.systems` | 319 | 342 |
| `mx1-hosting.jellyfish.systems` | 318 | 341 |
| `void.blackhole.mx` | 307 | 314 |
| `mx156.hostedmxserver.com` | 305 | 506 |
| `mail.h-email.net` | 288 | 354 |
| `tinyhost.shop` | 272 | 272 |
| `mail.mailerhost.net` | 271 | 278 |
| `mx1.hostinger.com` | 271 | 300 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 8920 | 9458 |
| `158.101.127.66` | 2975 | 2976 |
| `162.159.205.11` | 2669 | 2984 |
| `162.159.205.12` | 2669 | 2984 |
| `162.159.205.13` | 2669 | 2984 |
| `162.159.205.17` | 2667 | 2985 |
| `162.159.205.18` | 2667 | 2985 |
| `162.159.205.19` | 2667 | 2985 |
| `162.159.205.23` | 2664 | 2981 |
| `162.159.205.24` | 2664 | 2981 |
| `162.159.205.25` | 2664 | 2981 |
| `78.47.124.133` | 1961 | 1961 |
| `94.130.108.80` | 1961 | 1961 |
| `142.132.166.12` | 1628 | 1628 |
| `188.166.111.252` | 1628 | 1628 |
| `116.202.9.167` | 1622 | 1622 |
| `46.101.111.206` | 1622 | 1622 |
| `201.3.122.6` | 1418 | 1640 |
| `103.224.212.34` | 1219 | 1553 |
| `146.190.212.90` | 1160 | 1162 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 440 |
| High-confidence disposable IPs | 1,127 |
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
