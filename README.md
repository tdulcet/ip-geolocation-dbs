[![CI](https://github.com/tdulcet/ip-geolocation-dbs/actions/workflows/ci.yml/badge.svg)](https://github.com/tdulcet/ip-geolocation-dbs/actions/workflows/ci.yml)
[![pipeline status](https://gitlab.com/tdulcet/ip-geolocation-dbs/badges/main/pipeline.svg)](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/commits/main)

# IP Geolocation Databases
IPv4 and IPv6 Geolocation databases that automatically update daily.

Copyright © 2021 Teal Dulcet

Preprocessed free [IPv4](https://en.wikipedia.org/wiki/IPv4) and [IPv6](https://en.wikipedia.org/wiki/IPv6) [Geolocation](https://en.wikipedia.org/wiki/Internet_geolocation) databases in [TSV format](https://en.wikipedia.org/wiki/Tab-separated_values) that are automatically updated daily. Includes both country only and full location (state/providence/region and city) databases. Based on the [ip-location-db](https://github.com/sapics/ip-location-db) repository, whose update scripts were [not open source](https://github.com/sapics/ip-location-db/issues/7). The scripts used by this repository are 100% open source.

All databases are provided uncompressed and in a consistent TSV format with no quoting. Localized versions are available. The databases are designed so that applications can directly download them, without developers needing to release an entire software update. This allows users to enjoy much more frequent updates and thus more accurate geolocation information.

> [!NOTE]
> On January 1, 2024, the databases changed from [CSV](https://en.wikipedia.org/wiki/Comma-separated_values) to TSV format and the IP addresses from decimal to hexadecimal format to reduce their size.

❤️ Please visit [tealdulcet.com](https://www.tealdulcet.com/) to support this project and my other software development.

The databases are hosted [on GitLab](https://gitlab.com/tdulcet/ip-geolocation-dbs) because while it now has a [100 MiB file size limit](https://docs.gitlab.com/ee/user/free_push_limit.html) for regular files, it has no maximum file size for Git Large File Storage (LFS) files, just a [10 GiB repository size limit](https://en.wikipedia.org/w/index.php?title=GitLab&oldid=1104375442#Repository_size_limits). In contrast, GitHub has a [100 MiB file size limit](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-large-files-on-github) and [strict bandwidth limits](https://docs.github.com/en/repositories/working-with-files/managing-large-files/about-storage-and-bandwidth-usage) on Git LFS files. Commits older than one day (previously one month) are automatically squashed to keep the repository size under that limit. Please see the [CHANGELOG](CHANGELOG.md) for the full history. The databases are now updated [on GitHub](https://github.com/tdulcet/ip-geolocation-dbs) as it has no limit for CI minutes for public repositories. In contrast, GitLab has a [400 CI minutes/month limit](https://about.gitlab.com/blog/2020/09/01/ci-minutes-update-free-users/).

## Database comparison
Click link to view the [full table](README.md#database-comparison) with all the files or scroll right »

| Database | License | Type | Updated | Download IPv4 | Download IPv6 |
| --- | --- | --- | --- | --- | --- |
| [server-country (GeoFeed + Whois + ASN)](#geofeed-whois-asn-database) | 🅭🄍<br>CC0 1.0 | Country | Daily<br>IPv4: 2026-12-02<br>IPv6: 2026-12-02 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false)**<br>5.841 MiB (6.125 MB) – 292,345 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: a9ceb1ca18ad3ef5983172bba2c579c8<br>SHA1: 9c9c6ac58c59811a3e8ac99394f4c4d35da099c2<br>SHA256: c2f0df20dfb327ea29d00f020de21f695d65603d24e281481d9cb2b125b27993</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false)**<br>18.21 MiB (19.09 MB) – 276,734 rows – 253 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 680a293304e17ed14dfb5bae06bceddf<br>SHA1: e0ce248bc5b2890ed1ffb90a93a259204b37414a<br>SHA256: da57ae3cb9b5351e01568ca55f02805e4b032159d6e4ccae9fb39b5c2d2859f3</pre></details></small> |
| [iptoasn.com](#iptoasncom-database) | 🄍<br>PDDL v1.0 | Country | Daily<br>IPv4: 2026-11-01<br>IPv6: 2026-11-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false)**<br>9.186 MiB (9.632 MB) – 459,655 rows – 242 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 84167ee008949c7e879c18eaa6df481d<br>SHA1: e998f760da828517741b8a57f76ceac532d2afea<br>SHA256: 03cc8544ec1d65aa3d43c09d4f8db8b5471fb5a48eb435c2e8626cb2c202790e</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false)**<br>7.883 MiB (8.266 MB) – 119,798 rows – 225 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 93720f717969024f48fd382cad72f274<br>SHA1: 5173d179b24a928fce65b1c5c1194626035a37ab<br>SHA256: 645dfd169109e1cda747277411d71f68ca9d428d01b715756c1925f6ae7473f0</pre></details></small> |
| [IPinfo.io](#ipinfoio-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Daily<br>2026-12-03 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false)**<br>13.84 MiB (14.51 MB) – 692,879 rows – 249 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: dbece81617bda5f6602ec9692be2872c<br>SHA1: 25891f30284278ef6f9ec72b7a5086f8fcb5385d<br>SHA256: 5c0c4353de031212fc6a7caadcc2f0e2dc8a68b12a0b2e41b60db123d0f3d73a</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false)**<br>48.02 MiB (50.35 MB) – 729,779 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 86aada272b51f24cf8418d179351ca70<br>SHA1: f0e5f1da462364312374829c63ea482e15c08351<br>SHA256: 98bc9369e33b54d99ef38535f8745251446aba109d629f51685d04b88c70289d</pre></details></small> |
| [DB-IP Lite](#db-ip-lite-databases) | 🅭🅯<br>CC BY 4.0 | Country | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false)**<br>7.321 MiB (7.676 MB) – 366,755 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 92b356182b698a247d1cb49c68edba19<br>SHA1: 71c700d343a9e8f65318c0ae2699019426354b6d<br>SHA256: cce27216b6b3221796af584ecd86b51d4a4e7aff1dd29b5e7e7b3284581f4078</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false)**<br>22.67 MiB (23.77 MB) – 344,470 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4b0f148a3d5ba053a2963d79b0378e55<br>SHA1: 4bebfd0f4c6887b47a08f7a4b958936828df13fe<br>SHA256: 308052f71ce1c170495218957c5cb45f07a68680dcf8385b754bad3e4ba2611e</pre></details></small> |
| | | Full Location | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv4.tsv?inline=false)**<br>205.3 MiB (215.3 MB) – 3,599,291 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 06a344ec1c0b4903dfac4464bf9e2e00<br>SHA1: 57a7b1c4bcac60524bd360dc1c4e3f47640b3fa5<br>SHA256: f62704828dd555ca944ce6f1c92cd1075001961ddfa7c13cf3a8e3983f49f24c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv6.tsv?inline=false)**<br>404.0 MiB (423.6 MB) – 3,924,966 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8809c8cef6650fe61c7c589bc25da0bf<br>SHA1: be1210d4f6f1fef36d467ccb7b66640eefba94e9<br>SHA256: 204329cd00bfdae3bdb39b4b23e4986fa986468872a1b9cec81d769b45553507</pre></details></small> |
| [IP2Location LITE](#ip2location-lite-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Bimonthly<br>IPv4: 2026-11-30<br>IPv6: 2026-11-30 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false)**<br>5.685 MiB (5.961 MB) – 284,601 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 28967ef6ec8c0930163f9b2c1878a52f<br>SHA1: 45e6d86129d80f786b10b81774cc9f63e086ea09<br>SHA256: 938205b5889065998f63830add307f6f9cc429868a8b82674b9bc4b69a86b876</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false)**<br>25.90 MiB (27.16 MB) – 393,587 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 001a9453a7d3c1a854f03963f19d2bbf<br>SHA1: e1fe4d9b7c448b4d2fad4905733cdd051bb3df0e<br>SHA256: 9196d5f7ffc433924ba36fc46cc71dc0a681d053f440e978789f3475132df3de</pre></details></small> |
| | | Full Location | Bimonthly<br>IPv4: 2026-11-30<br>IPv6: 2026-11-30 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv4.tsv?inline=false)**<br>168.2 MiB (176.4 MB) – 2,910,743 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 84f3ff9f9a5cd4c03762e0857c4dec7b<br>SHA1: 9cbb35f0a5a4e60309f64d8647a5d2e6d132c1bf<br>SHA256: 0fe10b62d4da24d066b30ba7a1efe540cf17e1e9f28e747746a03e1c1cb54427</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv6.tsv?inline=false)**<br>321.8 MiB (337.4 MB) – 3,114,501 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ab675515d73cee5ac5b6320354ef2ac2<br>SHA1: bf9d5f5f8213592387277b871153849644a43612<br>SHA256: 2c61b54a8f9ee4a0d732ee675cbd3956899c24b380e8b3ea15f1742f66d9e5b3</pre></details></small> |
| [GeoLite2](#geolite2-databases) | 🅯🄎<br>GeoLite2 EULA | Country | Weekly<br>IPv4: 2026-12-01<br>IPv6: 2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false)**<br>11.48 MiB (12.03 MB) – 574,632 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 006ecf5591fedb2c8520adb784b85271<br>SHA1: bd285d4398e5a1fa4a06ed802b7323fd1adec369<br>SHA256: 03d76c4cf3ad4b2a0cac3d643d44f0532c7a8a8b4839f5d620a8c433be44e44a</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false)**<br>33.39 MiB (35.01 MB) – 507,458 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d52268eee069026a0eb3af6d9af6588d<br>SHA1: b6136aed51a182c2a4a72d6172ebe0a678470d57<br>SHA256: daa34172f4330c22585a5c2639282e1bbc92ec5599cc89f18824fd53bcfe76c7</pre></details></small> |
| | | Full Location | Weekly<br>IPv4: 2026-12-01<br>IPv6: 2026-12-01 | ⬇️ **[ipv4-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-de.tsv?inline=false)**<br>185.4 MiB (194.4 MB) – 3,635,329 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4d9edf81ac5ba002a3b15b8451f8d0cd<br>SHA1: 14c366527df4ca5713270498639ad105133f963d<br>SHA256: 5e38762f129c4ca32a88a7880c1bf2212c4ce6eaa7997322b22eea0acca99886</pre></details></small>⬇️ **[ipv4-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-en.tsv?inline=false)**<br>193.8 MiB (203.2 MB) – 3,635,329 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8f50d292c1afde459a0a0b422afa13b1<br>SHA1: c67450b9b2091d5b9d81a5e00799f158a7877633<br>SHA256: 526f52a344052d9195fefc87d84b2d6357681889283cf5c76e32baaaac2f21fb</pre></details></small>⬇️ **[ipv4-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-es.tsv?inline=false)**<br>184.6 MiB (193.5 MB) – 3,635,329 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 83fc76a23acd74ac1363f1118e5f02f3<br>SHA1: aa656cea442b819d71ee095ac83b0ca6b6a5fbc4<br>SHA256: d216cc74dd461928c2e071819efd9fabdaa0355537abc682dedcdead74705e69</pre></details></small>⬇️ **[ipv4-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-fr.tsv?inline=false)**<br>186.1 MiB (195.1 MB) – 3,635,329 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 79c1f0e67ceabbbee017e754e0e9f82e<br>SHA1: e6b48f351c18b0821c4e57441705cc5c9a1ce218<br>SHA256: 5a8ad0abc527ac6de120118396bd60c21235d32415eb222598a919b0f7afc49a</pre></details></small>⬇️ **[ipv4-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ja.tsv?inline=false)**<br>233.6 MiB (244.9 MB) – 3,635,329 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c632f392e083aac47b40493f55735ea7<br>SHA1: a25c9a2ba968c94754f77f87440f6a88a75002f1<br>SHA256: 4b9d115a0bae2a1a9193f683ae66247f53d31eae2dafbde772725a41e9438ef3</pre></details></small>⬇️ **[ipv4-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-pt-BR.tsv?inline=false)**<br>184.0 MiB (192.9 MB) – 3,635,329 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ccf85b40dd529af770fbe3d1554b9c59<br>SHA1: d8a64c4ffc2383de3ddacd37f1d6e999ed0dbf5c<br>SHA256: acc7fa2f7d9817c78a1701a4d7fdba5607edd9689f5bc28c10e4eb38d256f12b</pre></details></small>⬇️ **[ipv4-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ru.tsv?inline=false)**<br>232.3 MiB (243.5 MB) – 3,635,329 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d7799210add744e0e15c15956995d68d<br>SHA1: 8d776dbfcc4370b96806a935872627d084ed1261<br>SHA256: 8126da8556ca04fa0ce26592805d23c94e06a607ecf4ae016ebe56cce8e48ab1</pre></details></small>⬇️ **[ipv4-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-zh-CN.tsv?inline=false)**<br>198.2 MiB (207.9 MB) – 3,635,329 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 5b60466da68731cdcb14ec1d4be70bba<br>SHA1: bc0ea45df95046d647af141e1b08ee6d57dc177a<br>SHA256: fa99e8645db91769fc564ca79d28b92c27eadc70a9e023a715c11d146399ac3c</pre></details></small> | ⬇️ **[ipv6-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-de.tsv?inline=false)**<br>193.2 MiB (202.6 MB) – 2,039,486 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 6348678603411b16b932e9e4f46f7002<br>SHA1: 0ad011ce2b88cb6891607b2bbfc979ce51546eb5<br>SHA256: 3da2a3ffd5dffa08392cf5227e681586aeaa61edde2558d2f6672486ba3cb453</pre></details></small>⬇️ **[ipv6-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-en.tsv?inline=false)**<br>196.2 MiB (205.7 MB) – 2,039,486 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 6b90b89562caac85a4aa768e4f8f2e63<br>SHA1: b6a4ea72c21d0929199e010577b26ce268d38202<br>SHA256: 4977cf911309c0b1471bc990b03eebaf040d33d83e6ecd3a6b93aac3dc85b33c</pre></details></small>⬇️ **[ipv6-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-es.tsv?inline=false)**<br>190.8 MiB (200.1 MB) – 2,039,486 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: f38b8aab3a2bdaee56049d3dd323c9bb<br>SHA1: de9fa5b1a97271fe5aecacb94b66f7e899b51ccf<br>SHA256: c7abcb1dca1dcb355102065f467fad1c6bc70b85891dba0831087d91f6fcd89f</pre></details></small>⬇️ **[ipv6-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-fr.tsv?inline=false)**<br>191.2 MiB (200.5 MB) – 2,039,486 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 727847a321b4ab40fd111a274235272a<br>SHA1: ab6e028597afd6ed09332ead383d3f6f250db8fd<br>SHA256: 3a26120fe535dc4da40b925cc5445d247dbb256aa1410d95577b22548c68ccd6</pre></details></small>⬇️ **[ipv6-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ja.tsv?inline=false)**<br>211.0 MiB (221.2 MB) – 2,039,486 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 6ac22056e355649b451dce55536d21a9<br>SHA1: b97721255ab52a328581db2212b765f97eb66801<br>SHA256: b4dc43e6865f4650051b2ffa22ac37655278c7a1b583b037841c1bf369af4bf4</pre></details></small>⬇️ **[ipv6-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-pt-BR.tsv?inline=false)**<br>190.7 MiB (199.9 MB) – 2,039,486 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ec5d5f6ed3f9d616c181bf855338cb35<br>SHA1: 960ed53f4877499d7ea0e7a7291ba63f8a17e466<br>SHA256: 2d3df0b51010dda617d54162b3b6ebc619e69f5abd349f638f8a0e0faa661c64</pre></details></small>⬇️ **[ipv6-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ru.tsv?inline=false)**<br>213.7 MiB (224.1 MB) – 2,039,486 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: efea5f54fe1c44414057ff18ad3e7eaa<br>SHA1: f66c62b85457952a20edc823df102ebc8a09279e<br>SHA256: 85b460cd5ec4258f9759f3b5d0577b1bb1fdea06fe76af722705fbfacfe367ad</pre></details></small>⬇️ **[ipv6-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-zh-CN.tsv?inline=false)**<br>197.1 MiB (206.7 MB) – 2,039,486 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8deb448799bb3e7b3aebc6e89de45f4d<br>SHA1: 7ac40853b9ccb827739256af2370c6d5c136cfdd<br>SHA256: 4fd0608352c273e6198cd3f0b3f25e6314a19feadd4be745b80bbbc178e67af0</pre></details></small> |


## Databases

### GeoFeed + WHOIS + ASN database
Uses the [ip-location-db server-country](https://github.com/sapics/ip-location-db/#original-databases-update-daily-free-for-commercial--personal-use-no-attribution-required) (GeoFeed + Whois + ASN) database. It is created by merging the five [Regional Internet Registries](https://en.wikipedia.org/wiki/Regional_Internet_registry) (RIRs) ([AFRINIC](https://afrinic.net), [APNIC](https://www.apnic.net), [ARIN](https://www.arin.net), [LACNIC](https://www.lacnic.net), [RIPE NCC](https://www.ripe.net)) IP-ASN, WHOIS and [OpenGeoFeed](https://opengeofeed.org/) databases. Licensed [Public Domain](https://creativecommons.org/publicdomain/zero/1.0/deed) (CC0 1.0).

##### TSV format
`ip_range_start	ip_range_end	country_code`

### iptoasn.com database
Uses the [iptoasn.com](https://iptoasn.com/) database. Licensed [Public Domain Dedication](https://opendatacommons.org/licenses/pddl/1-0/) (PDDL v1.0). If you need hourly updates, you can use the source databases which are in TSV format with [gzip](https://en.wikipedia.org/wiki/Gzip) compression.

##### TSV format
`ip_range_start	ip_range_end	country_code`

### IPinfo.io database
Uses the [IPinfo.io](https://ipinfo.io/products/free-ip-database) database. Licensed [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0), so users must attribute it to IPinfo:
```html
<p>IP address data powered by <a href="https://ipinfo.io">IPinfo</a></p>
```

##### TSV format
`ip_range_start	ip_range_end	country_code`

### DB-IP Lite databases
Uses the [DB-IP Lite](https://db-ip.com/db/lite.php) databases. Licensed [Creative Commons Attribution 4.0 International License](https://creativecommons.org/licenses/by/4.0/) (CC BY 4.0), so users must attribute it to DB-IP:
```html
<a href='https://db-ip.com/'>IP Geolocation by DB-IP</a>
```

##### Country TSV format
`ip_range_start	ip_range_end	country_code`

##### Full location TSV format
`ip_range_start	ip_range_end	country_code	state/providence	city	latitude	longitude`

Note that `state/providence` and `city` are blank for some rows.

### GeoLite2 databases
Uses the [MaxMind GeoLite2](https://dev.maxmind.com/geoip/geolite2-free-geolocation-data) databases. Licensed under the [GeoLite2 end-user license agreement](https://www.maxmind.com/en/geolite2/eula) (EULA), similar to the [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0), so users must attribute it to MaxMind:
```html
This product includes GeoLite2 data created by MaxMind, available from
<a href="https://www.maxmind.com">https://www.maxmind.com</a>.
```
Localized versions of the Full location databases are available. See the filenames in the table above for the supported locales.

##### Country TSV format
`ip_range_start	ip_range_end	country_code`

##### Full location TSV format
`ip_range_start	ip_range_end	country_code	state/providence_2	state/providence_1	city	latitude	longitude`

Note that `country_code`, `state/providence_2`, `state/providence_1` and `city` are blank for some rows.

### IP2Location LITE databases
Uses the [IP2Location LITE](https://lite.ip2location.com/ip2location-lite) databases. Licensed [Creative Commons Attribution-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-sa/4.0/) (CC BY-SA 4.0), so users must attribute it to IP2Location:
```html
This site or product includes IP2Location LITE data available from <a href="https://lite.ip2location.com">https://lite.ip2location.com</a>.
```

##### Country TSV format
`ip_range_start	ip_range_end	country_code`

##### Full location TSV format
`ip_range_start	ip_range_end	country_code	state/providence	city	latitude	longitude`

Note that `state/providence` and `city` are blank for some rows.

## TSV format

See above for the specific format of each database.

### IP address ranges
`ip_range_start` and `ip_range_end` is an IP address range.
- IPv4: `1000000	10000FF	AU` means that the IP addresses between `1.0.0.0` and `1.0.0.255` inclusive are in Australia 🇦🇺 (`AU` country code). `1000000` is the hexadecimal format of the IP address `1.0.0.0`. The numbers are 32-bit unsigned integers.
- IPv6: `20010200000000000000000000000000	20010200FFFFFFFFFFFFFFFFFFFFFFFF	JP` means that the IP addresses between `2001:200::` and `2001:200:ffff:ffff:ffff:ffff:ffff:ffff` inclusive are in Japan 🇯🇵 (`JP` country code). `20010200000000000000000000000000` is the hexadecimal format of the IP address `2001:200::`. The numbers are 128-bit unsigned integers.

### Country code
`country_code` is the two-letter code defined in [ISO 3166-1 alpha-2](https://wikipedia.org/wiki/ISO_3166-1_alpha-2).

## Contributing

Merge requests welcome! Ideas for contributions:

* Improve the performance of the update scripts.
* Reduce the size of the databases.
* Provide localized versions of the IP2Location databases using their separate [Region Multilingual](https://www.ip2location.com/free/region-multilingual) and [City Multilingual](https://www.ip2location.com/free/city-multilingual) Databases.
* Add more databases.
