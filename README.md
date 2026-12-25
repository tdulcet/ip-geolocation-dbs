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
| [server-country (GeoFeed + Whois + ASN)](#geofeed-whois-asn-database) | 🅭🄍<br>CC0 1.0 | Country | Daily<br>IPv4: 2026-12-25<br>IPv6: 2026-12-25 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false)**<br>5.919 MiB (6.206 MB) – 296,251 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 532ca0eb45790dc54a0b3e1eca77eaee<br>SHA1: 03b84cee00f6419ddf824bdb54bd5fc961493c84<br>SHA256: fc2a0b9b8dba66d69374c06b45ea3ed6694ee47fb20b2b92a2402789f98d0f06</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false)**<br>18.45 MiB (19.35 MB) – 280,420 rows – 253 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 0bd338338b7c4afa32266125bcd91c4d<br>SHA1: 8fe4998e058f051dce48dd69d7469f39174a36e9<br>SHA256: 7c90060a4917f289c24c13b2f0c1073114f24187d879efef2b2c1680a27c0a8d</pre></details></small> |
| [iptoasn.com](#iptoasncom-database) | 🄍<br>PDDL v1.0 | Country | Daily<br>IPv4: 2026-12-23<br>IPv6: 2026-12-23 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false)**<br>9.247 MiB (9.696 MB) – 462,759 rows – 242 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d4c5e2ed819a26639a215a14e7a13530<br>SHA1: 9168763fcfe99475e366fa62331617159a91c721<br>SHA256: 2588b3f3f478648ef7a3e1e844dd75a59e8192d97a0d7de266d1499485b5d1ce</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false)**<br>8.037 MiB (8.428 MB) – 122,134 rows – 223 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8b62d504b1820678382f6bc903a5bc5d<br>SHA1: 8f8134eba5a05055db20f13032b3fbf2878369a1<br>SHA256: a5d18be7df996cdea5b203d838856e32cfd1781d70a76260589698101e7340b3</pre></details></small> |
| [IPinfo.io](#ipinfoio-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Daily<br>2026-12-25 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false)**<br>13.77 MiB (14.44 MB) – 689,631 rows – 249 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: dd87c2e8ce1ed1c795db9def3b8ac601<br>SHA1: d6d08f51a29036b1a993d0eb92bfd462ebef9bbc<br>SHA256: 74c15a22b40dfe30d51d07c05440c51bbbfb45fad7e7a8f989289efc6e5c24c0</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false)**<br>56.04 MiB (58.76 MB) – 851,646 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: aade73cb255ea3faab4c6d2b17e4d5f5<br>SHA1: da1c114b13932dd6372b8aeae6b7dab189b3d4c4<br>SHA256: fcccb689778485bb147eba3d9f17e6c1ed7cdedb12f58a54afb5b3680c7b90ff</pre></details></small> |
| [DB-IP Lite](#db-ip-lite-databases) | 🅭🅯<br>CC BY 4.0 | Country | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false)**<br>7.321 MiB (7.676 MB) – 366,755 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 92b356182b698a247d1cb49c68edba19<br>SHA1: 71c700d343a9e8f65318c0ae2699019426354b6d<br>SHA256: cce27216b6b3221796af584ecd86b51d4a4e7aff1dd29b5e7e7b3284581f4078</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false)**<br>22.67 MiB (23.77 MB) – 344,470 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4b0f148a3d5ba053a2963d79b0378e55<br>SHA1: 4bebfd0f4c6887b47a08f7a4b958936828df13fe<br>SHA256: 308052f71ce1c170495218957c5cb45f07a68680dcf8385b754bad3e4ba2611e</pre></details></small> |
| | | Full Location | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv4.tsv?inline=false)**<br>205.3 MiB (215.3 MB) – 3,599,291 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 06a344ec1c0b4903dfac4464bf9e2e00<br>SHA1: 57a7b1c4bcac60524bd360dc1c4e3f47640b3fa5<br>SHA256: f62704828dd555ca944ce6f1c92cd1075001961ddfa7c13cf3a8e3983f49f24c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv6.tsv?inline=false)**<br>404.0 MiB (423.6 MB) – 3,924,966 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8809c8cef6650fe61c7c589bc25da0bf<br>SHA1: be1210d4f6f1fef36d467ccb7b66640eefba94e9<br>SHA256: 204329cd00bfdae3bdb39b4b23e4986fa986468872a1b9cec81d769b45553507</pre></details></small> |
| [IP2Location LITE](#ip2location-lite-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Bimonthly<br>IPv4: 2026-12-14<br>IPv6: 2026-12-14 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false)**<br>5.825 MiB (6.108 MB) – 291,638 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c546add3604640f38002697c5ea44cb4<br>SHA1: 79f116bf886b8898f53b4ceb2a7a3583a872d976<br>SHA256: ba5b8988deebda515a4b9ceb99cc7ca83b409e152a31d53337543260ca4ebe5c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false)**<br>26.04 MiB (27.30 MB) – 395,648 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 1008511f161b09b5482a9036d3950619<br>SHA1: d9ed40a78d48fe3a6c02b9a048ff835706a8605c<br>SHA256: 71d51c85e3772d99c6267b76d9b2a883b030239392db5ca203130a1633fc04e8</pre></details></small> |
| | | Full Location | Bimonthly<br>IPv4: 2026-12-14<br>IPv6: 2026-12-14 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv4.tsv?inline=false)**<br>168.8 MiB (177.0 MB) – 2,918,714 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4dadfda234856d72cbc91d7904c8e605<br>SHA1: d34a7d9e4fa62841fac75900b51133052414777d<br>SHA256: 659eed38284a97724e51c10ac4fe6f7fd1802e0882ade6982b89d87c247cc685</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv6.tsv?inline=false)**<br>325.2 MiB (341.0 MB) – 3,148,813 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4fe0fdf604cbab81cc5e6fab3a5a13e3<br>SHA1: 2e444ce9b76992bed184f8d89aba0907994423ce<br>SHA256: 102f797879364ce75b6bd437951b66e6d2399bad2b9bc2ca41cd01d29a66aeae</pre></details></small> |
| [GeoLite2](#geolite2-databases) | 🅯🄎<br>GeoLite2 EULA | Country | Weekly<br>IPv4: 2026-12-25<br>IPv6: 2026-12-25 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false)**<br>11.58 MiB (12.14 MB) – 579,934 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8c5d52735727ed7e147c0367b7ba0d21<br>SHA1: a5787cc1e49acbfe18b20e3698484dbf68a17aaf<br>SHA256: 99bc225b6bfc7ab0e7e5001912ab7853a129569c41bacc3821b61d3dcf2f37aa</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false)**<br>32.96 MiB (34.56 MB) – 500,832 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: daa7bb1c6312a84cd555b5ead97169d6<br>SHA1: ed614d6679c4af029d44ad38364d2fa4f1c25d33<br>SHA256: a6dcee679863471a4b4fbc3e79fa7ae8d4ddcb37a4663a9d0ccacebea03d75d5</pre></details></small> |
| | | Full Location | Weekly<br>IPv4: 2026-12-25<br>IPv6: 2026-12-25 | ⬇️ **[ipv4-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-de.tsv?inline=false)**<br>184.2 MiB (193.1 MB) – 3,609,007 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: eb4affcf573781314238bfda5c7a780a<br>SHA1: 95987699d47d9583f9c39b6a36624d4ffee0fd45<br>SHA256: 447643f3d7855efc0902a28719b65cc9888414e32a5db208c079ffb964dc4360</pre></details></small>⬇️ **[ipv4-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-en.tsv?inline=false)**<br>192.2 MiB (201.6 MB) – 3,609,007 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: a1b9c0bf354248f00a8fedf336fbec97<br>SHA1: bee610f2281621e14349a2fa58991173f7ad5303<br>SHA256: 0cbd3d49fd361a93c1b989e6ea527164185aa326950f0783b87347fb6ab61290</pre></details></small>⬇️ **[ipv4-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-es.tsv?inline=false)**<br>183.3 MiB (192.2 MB) – 3,609,007 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: f4510ef5470e60a936d395e695da1b28<br>SHA1: 744f373c737d6dd45fb009ccb448792c69c74f95<br>SHA256: 980f078f6b620c42a890a66ccdd4ddf26850b7b567567edb05402b66c6c2262f</pre></details></small>⬇️ **[ipv4-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-fr.tsv?inline=false)**<br>184.7 MiB (193.7 MB) – 3,609,007 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ba6cc61b9cfa19fb773883d48ce175a8<br>SHA1: d10db3127b6755b57b4ba2587bab74661fac15fc<br>SHA256: 1ff2a903441f6b27fd5c2f1ae3875f20145fe5ffb7b7bbbe5d4767500fdd6c53</pre></details></small>⬇️ **[ipv4-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ja.tsv?inline=false)**<br>231.6 MiB (242.8 MB) – 3,609,007 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 75b7e3325487e251ba035b3ca96c51cf<br>SHA1: d18ffbb69e83507f4b15affa249692c9a6108bd0<br>SHA256: 3a0697c68c4e3bbb1f34178e7bdc27a68ead4a353e3e2569335dea51b13af0a8</pre></details></small>⬇️ **[ipv4-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-pt-BR.tsv?inline=false)**<br>182.6 MiB (191.5 MB) – 3,609,007 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: b52122f669cfa880a7e97566f3f3ff08<br>SHA1: d85ec980b8ca0375555e457ea26273ce9e7fbcab<br>SHA256: 1e31b4c8f5f75405fe85c2638781ae19cc6cab7cd165db889ae557ac6709a4fd</pre></details></small>⬇️ **[ipv4-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ru.tsv?inline=false)**<br>230.4 MiB (241.6 MB) – 3,609,007 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: b70183a1dc80e9c3d904b1bbc2c94b1c<br>SHA1: 3a41753705f392516877408972db97f685c18954<br>SHA256: 2889671ea450231dda54124c4fa323676377a91045157da965aaef82a2bfe814</pre></details></small>⬇️ **[ipv4-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-zh-CN.tsv?inline=false)**<br>196.6 MiB (206.1 MB) – 3,609,007 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: f992e997c2bf38febf6f4ce5d14724ee<br>SHA1: fbabe321bd469bce9e3f05abc19446753c7a4ab4<br>SHA256: 07e96c04118768042dc4699722ae246db922b40dac04b72dbdbd68d1c35f0b46</pre></details></small> | ⬇️ **[ipv6-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-de.tsv?inline=false)**<br>195.0 MiB (204.4 MB) – 2,058,540 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c35a5b677d97cf57f8d0c7d22b7b6c3f<br>SHA1: 5dd3661fbe21d7cccd8733fdf9c0f673f7e96749<br>SHA256: 3fba336d5637eaf6e6626e49e12d367a6930e24dd7f1e6af03109ed4f3bddbfe</pre></details></small>⬇️ **[ipv6-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-en.tsv?inline=false)**<br>198.0 MiB (207.6 MB) – 2,058,540 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 53fe7605957b5ab220448464c2c74cac<br>SHA1: c9e72f5a8bdb376ffde51d4ac6d2b7eb53a31869<br>SHA256: 0d40f7ab6bf504e180cef0db6bb270f75d96df52950a820ad2f96d282d38449b</pre></details></small>⬇️ **[ipv6-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-es.tsv?inline=false)**<br>192.5 MiB (201.8 MB) – 2,058,540 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 2d3202590bb4d0c32f41296e05f97aa4<br>SHA1: 7650571ecac68a7a250cb4cd4c855b5514eabefb<br>SHA256: 2d6c511e59f506392a53f41e9dbdd7961d935866adfbb15bdd09ba5d7af300db</pre></details></small>⬇️ **[ipv6-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-fr.tsv?inline=false)**<br>193.0 MiB (202.4 MB) – 2,058,540 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: b70f9610b1939d4dbc101ac5f680d2db<br>SHA1: 52b67bf6fbdbe294ecc668eaea48d13938a66587<br>SHA256: 071393c4501b872a3b0e34404b7db888ae5b90d789288a2a6de19c581b980b2d</pre></details></small>⬇️ **[ipv6-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ja.tsv?inline=false)**<br>212.9 MiB (223.3 MB) – 2,058,540 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 94efdd5301c75e801cb51c72d5119acc<br>SHA1: 64a38d0a5cdb31c80cceb79b31adbe1561b89bb0<br>SHA256: 306953ce45426d4bddaaca2b5bfb4af2c40afcae6be58231e08d03c0cbeb6af0</pre></details></small>⬇️ **[ipv6-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-pt-BR.tsv?inline=false)**<br>192.4 MiB (201.7 MB) – 2,058,540 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 7e950d0e5f605d249155b06b38daee8e<br>SHA1: 4de8a780774867f6856840031cad7f1f6aa1128a<br>SHA256: 3f170e0a2cba15ce102b72a09bf714ebc3c227570af5348e55a1c53185df79ee</pre></details></small>⬇️ **[ipv6-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ru.tsv?inline=false)**<br>215.7 MiB (226.2 MB) – 2,058,540 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: db68b65f550b78629882451487377e6f<br>SHA1: 9882116989cdd64cd729cb97dd5bc360e9326de5<br>SHA256: 345394455d1b23447242ca484c4a7d3df42a4e87aaec0671c3e5609d904772fa</pre></details></small>⬇️ **[ipv6-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-zh-CN.tsv?inline=false)**<br>198.9 MiB (208.6 MB) – 2,058,540 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 0619b97dc322e0d472ce07ff550777de<br>SHA1: 5422c2ae4bb6b3969964c709fc7c42df880e992d<br>SHA256: 6fee3f129b7a38d4f84a2a2335e45693326ed1f3d191fb4540a933d34ae97dc3</pre></details></small> |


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
