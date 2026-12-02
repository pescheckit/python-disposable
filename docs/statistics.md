# Disposable Email Infrastructure — Statistics

*Generated automatically. Last build: **2026-12-02 02:25 UTC**.*  
*Last DNS snapshot: **2026-12-02T02:17:49+00:00**.*

This document is regenerated nightly from the bundled [`resolution.sqlite`](../disposable_email/data/) snapshot.
It captures the live mail infrastructure of the disposable email domains shipped with this package.

## Domain list sizes

| List | Domains |
|---|---|
| `domains.txt` (default) | 109,388 |
| `domains_strict.txt` | 110,451 |
| `domains_inferred.txt` (opt-in) | 4 |

## Reachability

Of **115,780** resolved domains:

| Status | Count | % of resolved |
|---|---|---|
| MX_OK | 39,677 | 34.3% |
| A_ONLY | 1,632 | 1.4% |
| NXDOMAIN | 15,961 | 13.8% |
| NO_RECORDS | 519 | 0.4% |
| TIMEOUT | 57,991 | 50.1% |

**41,309 domains are mail-reachable today** (35.7%). The remainder are historical: domains that no longer resolve (NXDOMAIN) but are kept on the list because disposable operators frequently re-register such names.

## Top disposable mail backends (MX hosts)

Including shared infrastructure (Cloudflare/Google/etc.):

| MX host | Disposable domains | Total resolved | Shared infra |
|---|---|---|---|
| `generator.email` | 7425 | 7845 |  |
| `route1.mx.cloudflare.net` | 2053 | 2317 | yes |
| `route2.mx.cloudflare.net` | 2053 | 2317 | yes |
| `route3.mx.cloudflare.net` | 2052 | 2316 | yes |
| `mail.wabblywabble.com` | 1103 | 1103 |  |
| `mail.wallywatts.com` | 1103 | 1103 |  |
| `aero4.unstablemail.com` | 1006 | 1007 |  |
| `srv4.unstablemail.com` | 1004 | 1005 |  |
| `park-mx.above.com` | 896 | 1081 | yes |
| `smtp.yopmail.com` | 762 | 775 |  |
| `smtp.google.com` | 716 | 770 | yes |
| `aspmx.l.google.com` | 649 | 736 | yes |
| `alt1.aspmx.l.google.com` | 639 | 724 | yes |
| `alt2.aspmx.l.google.com` | 638 | 721 | yes |
| `eforward1.registrar-servers.com` | 636 | 689 | yes |
| `eforward2.registrar-servers.com` | 636 | 689 | yes |
| `eforward3.registrar-servers.com` | 636 | 689 | yes |
| `eforward4.registrar-servers.com` | 636 | 689 | yes |
| `eforward5.registrar-servers.com` | 636 | 689 | yes |
| `emailfake.com` | 630 | 646 |  |


With shared infrastructure excluded (these are the *true* disposable mail backends):

| MX host | Disposable domains | Total resolved |
|---|---|---|
| `generator.email` | 7425 | 7845 |
| `mail.wabblywabble.com` | 1103 | 1103 |
| `mail.wallywatts.com` | 1103 | 1103 |
| `aero4.unstablemail.com` | 1006 | 1007 |
| `srv4.unstablemail.com` | 1004 | 1005 |
| `smtp.yopmail.com` | 762 | 775 |
| `emailfake.com` | 630 | 646 |
| `email.chatgpt.org.uk` | 578 | 591 |
| `mx4.beavis99.com` | 459 | 459 |
| `mx4.beavis99.net` | 458 | 458 |
| `smtp.215.im` | 330 | 335 |
| `mx1.timeweb.ru` | 310 | 344 |
| `mx2.timeweb.ru` | 310 | 344 |
| `tinyhost.shop` | 308 | 308 |
| `void.blackhole.mx` | 296 | 300 |
| `mx.10mail.org` | 281 | 281 |
| `mx2-hosting.jellyfish.systems` | 280 | 298 |
| `mx3-hosting.jellyfish.systems` | 280 | 298 |
| `mx1-hosting.jellyfish.systems` | 279 | 297 |
| `mx.emlhub.com` | 258 | 258 |


## Top mail IPs by disposable domain count

| IP address | Disposable domains | Total resolved |
|---|---|---|
| `91.196.52.205` | 7657 | 8081 |
| `162.159.205.17` | 1920 | 2174 |
| `162.159.205.18` | 1920 | 2174 |
| `162.159.205.19` | 1920 | 2174 |
| `162.159.205.23` | 1919 | 2173 |
| `162.159.205.24` | 1919 | 2173 |
| `162.159.205.25` | 1919 | 2173 |
| `162.159.205.11` | 1913 | 2166 |
| `162.159.205.12` | 1913 | 2166 |
| `162.159.205.13` | 1913 | 2166 |
| `201.3.122.6` | 1572 | 1593 |
| `78.47.124.133` | 1126 | 1126 |
| `94.130.108.80` | 1126 | 1126 |
| `116.202.9.167` | 944 | 944 |
| `46.101.111.206` | 944 | 944 |
| `142.132.166.12` | 943 | 943 |
| `188.166.111.252` | 943 | 943 |
| `146.190.223.124` | 933 | 934 |
| `146.190.212.90` | 931 | 932 |
| `103.224.212.34` | 799 | 978 |


## Inferred candidates pipeline

| Metric | Value |
|---|---|
| High-confidence disposable MX hosts (≥5 disposables, not shared) | 353 |
| High-confidence disposable IPs | 882 |
| Promoted to `domains_inferred.txt` | 4 |


A candidate domain (sourced from Certificate Transparency logs) is promoted to `domains_inferred.txt` when its MX or IP intersects with one of the high-confidence disposable clusters above.

## Possible upstream false positives (phase 3b)

**6333 domains** in `domains.txt` resolve *only* to MX hosts on the shared-infra allowlist (Google Workspace, Microsoft 365, Cloudflare Email Routing, etc.). These may be legitimate businesses incorrectly listed upstream — or shell domains owned by disposable operators who happen to use mainstream mail. Review manually; this script does NOT auto-remove them.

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


*… and 6,303 more. Full list available by querying the SQLite directly.*


---

*This file is auto-generated by `scripts/generate_stats.py`. Do not edit by hand.*
