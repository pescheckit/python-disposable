# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-29 02:27 UTC**.*  
*Last DNS snapshot: **2026-12-29T02:16:13+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 112,886 |
| `domains_strict.txt` | 113,952 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **121,363** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 54,940 | 45.3% |
| A_ONLY | 5,004 | 4.1% |
| NXDOMAIN | 35,426 | 29.2% |
| NO_RECORDS | 904 | 0.7% |
| TIMEOUT | 25,089 | 20.7% |

**59,944 domains are mail-reachable today** (49.4%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 8947 | 9479 |  |
| `email.chatgpt.org.uk` | 3527 | 3540 |  |
| `route1.mx.cloudflare.net` | 2860 | 3188 | yes |
| `route2.mx.cloudflare.net` | 2860 | 3188 | yes |
| `route3.mx.cloudflare.net` | 2859 | 3187 | yes |
| `mail.wabblywabble.com` | 1783 | 1783 |  |
| `mail.wallywatts.com` | 1782 | 1782 |  |
| `park-mx.above.com` | 1423 | 1773 | yes |
| `aero4.unstablemail.com` | 1237 | 1241 |  |
| `srv4.unstablemail.com` | 1235 | 1239 |  |
| `mx4.beavis99.com` | 1021 | 1021 |  |
| `mx4.beavis99.net` | 1020 | 1020 |  |
| `aspmx.l.google.com` | 891 | 985 | yes |
| `alt1.aspmx.l.google.com` | 873 | 964 | yes |
| `alt2.aspmx.l.google.com` | 872 | 961 | yes |
| `eforward1.registrar-servers.com` | 817 | 888 | yes |
| `eforward2.registrar-servers.com` | 817 | 888 | yes |
| `eforward3.registrar-servers.com` | 817 | 888 | yes |
| `eforward4.registrar-servers.com` | 817 | 888 | yes |
| `eforward5.registrar-servers.com` | 817 | 888 | yes |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 8947 | 9479 |
| `email.chatgpt.org.uk` | 3527 | 3540 |
| `mail.wabblywabble.com` | 1783 | 1783 |
| `mail.wallywatts.com` | 1782 | 1782 |
| `aero4.unstablemail.com` | 1237 | 1241 |
| `srv4.unstablemail.com` | 1235 | 1239 |
| `mx4.beavis99.com` | 1021 | 1021 |
| `mx4.beavis99.net` | 1020 | 1020 |
| `emailfake.com` | 805 | 820 |
| `smtp.yopmail.com` | 475 | 488 |
| `mx.emlhub.com` | 399 | 399 |
| `mx156.hostedmxserver.com` | 327 | 528 |
| `mx2-hosting.jellyfish.systems` | 325 | 348 |
| `mx3-hosting.jellyfish.systems` | 325 | 348 |
| `mx1-hosting.jellyfish.systems` | 324 | 347 |
| `void.blackhole.mx` | 321 | 325 |
| `tinyhost.shop` | 313 | 313 |
| `mail.h-email.net` | 306 | 376 |
| `mail.mailerhost.net` | 285 | 292 |
| `mx1.hostinger.com` | 282 | 309 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 9689 | 10227 |
| `158.101.127.66` | 3642 | 3643 |
| `162.159.205.11` | 2802 | 3118 |
| `162.159.205.12` | 2802 | 3118 |
| `162.159.205.13` | 2802 | 3118 |
| `162.159.205.17` | 2801 | 3120 |
| `162.159.205.18` | 2801 | 3120 |
| `162.159.205.19` | 2801 | 3120 |
| `162.159.205.23` | 2797 | 3115 |
| `162.159.205.24` | 2797 | 3115 |
| `162.159.205.25` | 2797 | 3115 |
| `78.47.124.133` | 2055 | 2055 |
| `94.130.108.80` | 2055 | 2055 |
| `142.132.166.12` | 1702 | 1702 |
| `188.166.111.252` | 1702 | 1702 |
| `116.202.9.167` | 1698 | 1698 |
| `46.101.111.206` | 1698 | 1698 |
| `201.3.122.6` | 1452 | 1673 |
| `103.224.212.34` | 1372 | 1704 |
| `146.190.212.90` | 1196 | 1200 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 448 |
| High-confidence disposable IPs | 1,133 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**8561 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 8,531 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
