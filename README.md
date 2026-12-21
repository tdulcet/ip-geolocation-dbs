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
| [server-country (GeoFeed + Whois + ASN)](#geofeed-whois-asn-database) | 🅭🄍<br>CC0 1.0 | Country | Daily<br>IPv4: 2026-12-20<br>IPv6: 2026-12-20 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false)**<br>5.906 MiB (6.193 MB) – 295,607 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 49758e1aa9ee83da291cc0bf770f7cc8<br>SHA1: a1c89bbb9f17a9b84b25307857b3115467394211<br>SHA256: 3ef40e343c46fbfd4c837ff4254fd3832b545bf65b7f2adab36a69526bc4c435</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false)**<br>18.43 MiB (19.32 MB) – 280,050 rows – 253 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: aa1343a52d3ed72e4d5bb082685f6bff<br>SHA1: 1766eaec5e542308fad5da09ba840dccde447896<br>SHA256: 2167115a6db26ec433bfa6941626269197c91fc076024e43c1c98ed7b2d91719</pre></details></small> |
| [iptoasn.com](#iptoasncom-database) | 🄍<br>PDDL v1.0 | Country | Daily<br>IPv4: 2026-11-01<br>IPv6: 2026-11-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false)**<br>9.186 MiB (9.632 MB) – 459,655 rows – 242 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 84167ee008949c7e879c18eaa6df481d<br>SHA1: e998f760da828517741b8a57f76ceac532d2afea<br>SHA256: 03cc8544ec1d65aa3d43c09d4f8db8b5471fb5a48eb435c2e8626cb2c202790e</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false)**<br>7.883 MiB (8.266 MB) – 119,798 rows – 225 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 93720f717969024f48fd382cad72f274<br>SHA1: 5173d179b24a928fce65b1c5c1194626035a37ab<br>SHA256: 645dfd169109e1cda747277411d71f68ca9d428d01b715756c1925f6ae7473f0</pre></details></small> |
| [IPinfo.io](#ipinfoio-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Daily<br>2026-12-21 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false)**<br>13.85 MiB (14.52 MB) – 693,332 rows – 249 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 2ef6603d0e950860f59163a5ad8f72ca<br>SHA1: d730fe8738d79037dc125c88ab71faa574e27205<br>SHA256: f2a3796e827ea484e6132f791fcd12a4371823e55f0a4a2278014177464023d8</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false)**<br>57.63 MiB (60.42 MB) – 875,720 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 5e2ad2fe613c243312ea30d868e25eae<br>SHA1: 86aa92df6f591a3bdced9ee38759f7fedd1fac4c<br>SHA256: fd1649b640faaa8aa51cc964e88f76dabcb7904fdef33778640c54c58dc4e91b</pre></details></small> |
| [DB-IP Lite](#db-ip-lite-databases) | 🅭🅯<br>CC BY 4.0 | Country | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false)**<br>7.321 MiB (7.676 MB) – 366,755 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 92b356182b698a247d1cb49c68edba19<br>SHA1: 71c700d343a9e8f65318c0ae2699019426354b6d<br>SHA256: cce27216b6b3221796af584ecd86b51d4a4e7aff1dd29b5e7e7b3284581f4078</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false)**<br>22.67 MiB (23.77 MB) – 344,470 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4b0f148a3d5ba053a2963d79b0378e55<br>SHA1: 4bebfd0f4c6887b47a08f7a4b958936828df13fe<br>SHA256: 308052f71ce1c170495218957c5cb45f07a68680dcf8385b754bad3e4ba2611e</pre></details></small> |
| | | Full Location | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv4.tsv?inline=false)**<br>205.3 MiB (215.3 MB) – 3,599,291 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 06a344ec1c0b4903dfac4464bf9e2e00<br>SHA1: 57a7b1c4bcac60524bd360dc1c4e3f47640b3fa5<br>SHA256: f62704828dd555ca944ce6f1c92cd1075001961ddfa7c13cf3a8e3983f49f24c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv6.tsv?inline=false)**<br>404.0 MiB (423.6 MB) – 3,924,966 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8809c8cef6650fe61c7c589bc25da0bf<br>SHA1: be1210d4f6f1fef36d467ccb7b66640eefba94e9<br>SHA256: 204329cd00bfdae3bdb39b4b23e4986fa986468872a1b9cec81d769b45553507</pre></details></small> |
| [IP2Location LITE](#ip2location-lite-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Bimonthly<br>IPv4: 2026-12-14<br>IPv6: 2026-12-14 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false)**<br>5.825 MiB (6.108 MB) – 291,638 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c546add3604640f38002697c5ea44cb4<br>SHA1: 79f116bf886b8898f53b4ceb2a7a3583a872d976<br>SHA256: ba5b8988deebda515a4b9ceb99cc7ca83b409e152a31d53337543260ca4ebe5c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false)**<br>26.04 MiB (27.30 MB) – 395,648 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 1008511f161b09b5482a9036d3950619<br>SHA1: d9ed40a78d48fe3a6c02b9a048ff835706a8605c<br>SHA256: 71d51c85e3772d99c6267b76d9b2a883b030239392db5ca203130a1633fc04e8</pre></details></small> |
| | | Full Location | Bimonthly<br>IPv4: 2026-12-14<br>IPv6: 2026-12-14 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv4.tsv?inline=false)**<br>168.8 MiB (177.0 MB) – 2,918,714 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4dadfda234856d72cbc91d7904c8e605<br>SHA1: d34a7d9e4fa62841fac75900b51133052414777d<br>SHA256: 659eed38284a97724e51c10ac4fe6f7fd1802e0882ade6982b89d87c247cc685</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv6.tsv?inline=false)**<br>325.2 MiB (341.0 MB) – 3,148,813 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4fe0fdf604cbab81cc5e6fab3a5a13e3<br>SHA1: 2e444ce9b76992bed184f8d89aba0907994423ce<br>SHA256: 102f797879364ce75b6bd437951b66e6d2399bad2b9bc2ca41cd01d29a66aeae</pre></details></small> |
| [GeoLite2](#geolite2-databases) | 🅯🄎<br>GeoLite2 EULA | Country | Weekly<br>IPv4: 2026-12-18<br>IPv6: 2026-12-18 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false)**<br>11.57 MiB (12.14 MB) – 579,471 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: e28154ff287335a7974f11a4c8235a00<br>SHA1: 1ef9fc482f0030fb099720bf4cf2f0a368737878<br>SHA256: 755d61bcff4a4c719ee112847ba9b14b76d6a0e7cd1d530e49d470be96bcb1f7</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false)**<br>32.99 MiB (34.59 MB) – 501,342 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d961f4d104e2f80923c05e99d00af526<br>SHA1: 941f5a55ed319a80aa4973513f65094bfa417c99<br>SHA256: 8a353e96c4ec35c7fb35f06651d6c9a3c884433567f87d2f2d33bb372bde86ff</pre></details></small> |
| | | Full Location | Weekly<br>IPv4: 2026-12-18<br>IPv6: 2026-12-18 | ⬇️ **[ipv4-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-de.tsv?inline=false)**<br>184.4 MiB (193.4 MB) – 3,613,870 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: e08e4ca451dcff0cf7ab7cab0edbf6bd<br>SHA1: 0d6289910803fed3c51718fbc5ed47c60dde0195<br>SHA256: 0c4e5a946e7c0d27106a669a2682b85faec21507cd32150eeacbdd7fc3b9b57b</pre></details></small>⬇️ **[ipv4-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-en.tsv?inline=false)**<br>192.6 MiB (202.0 MB) – 3,613,870 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 850847ba21676b8cf98aa4d9bd1e3f77<br>SHA1: 842f893b35520d13e0990f8d2325d26fcbeac91e<br>SHA256: fdcce8b9191c177505ff4fcc7d4880a1bebcd9c71c5b2e20acf002e97a473f1d</pre></details></small>⬇️ **[ipv4-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-es.tsv?inline=false)**<br>183.6 MiB (192.5 MB) – 3,613,870 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: b3fc1517e374db692ab2fd2bebf776e8<br>SHA1: cbf2d6469ff5bd1a45b0d30df2518b34def86173<br>SHA256: a9a5a2ecf44cb2fff5499c4608b3a586ef5a92ce07eca54c41aa8e044f429c27</pre></details></small>⬇️ **[ipv4-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-fr.tsv?inline=false)**<br>185.0 MiB (194.0 MB) – 3,613,870 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 20da0d7911f4e61690008ec29ab40fdd<br>SHA1: 297509d53485c1d114769746147aabd2834ccc33<br>SHA256: 10a66145552501bd5e45570e65b2074da1d77a5feffb55706ea4e9367d40fb53</pre></details></small>⬇️ **[ipv4-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ja.tsv?inline=false)**<br>232.0 MiB (243.3 MB) – 3,613,870 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 030527321ff242af0ee16fc2cad2845b<br>SHA1: 1e178a195696fcf8a8d198945907f75ddbdb704f<br>SHA256: 00aadf86d94c63faba38c305c77e6c4b3794f7492642c853f96c1de56a02cd86</pre></details></small>⬇️ **[ipv4-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-pt-BR.tsv?inline=false)**<br>183.0 MiB (191.9 MB) – 3,613,870 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c09faf413eadd3d41e0c5bc9588d5d3c<br>SHA1: 20e165d7e64f54a1967f073828a698143d37d674<br>SHA256: 2d7287551af88cf96870bbfee8306bec0e1f3fd80a4571d0714c3f15c077a033</pre></details></small>⬇️ **[ipv4-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ru.tsv?inline=false)**<br>230.9 MiB (242.1 MB) – 3,613,870 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ef88cdbb762e532b3db6475fa433428c<br>SHA1: ebc5766cd60994c395879e63d5c08d11d4c90a56<br>SHA256: 98d7cabe79cdf87332aa97a0e27bc1fe974ca2b7f020e100bf75966e2f593ffd</pre></details></small>⬇️ **[ipv4-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-zh-CN.tsv?inline=false)**<br>197.0 MiB (206.6 MB) – 3,613,870 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d28d5aecd8464d803e5a40dc9a2a3192<br>SHA1: c2452a04fb6510e4af948fb16d84fe19b8c70468<br>SHA256: 8dea7e6d8f1415b36bdbf7d5f21db2698f3e63abe1356203b0b14acb8c00daf7</pre></details></small> | ⬇️ **[ipv6-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-de.tsv?inline=false)**<br>195.4 MiB (204.9 MB) – 2,062,892 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: cf560313a7a4cbe8b7de487c90f6fafa<br>SHA1: 78e113fcda1bb3ae66fddb76629fd2b0118f4265<br>SHA256: 7b42637ce20d2be47e6fd89ddce5baa50a5476ee749cb95ae9635b09256e5070</pre></details></small>⬇️ **[ipv6-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-en.tsv?inline=false)**<br>198.5 MiB (208.1 MB) – 2,062,892 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ebf741ca7c310d89a3a690416a748716<br>SHA1: 29dcf11722d3dbbeb86ba712b2b6ab0658c4dfe2<br>SHA256: 69a050a5461f83965ab4dd1e688424ae88ad7550d621077235ef97218f2f8063</pre></details></small>⬇️ **[ipv6-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-es.tsv?inline=false)**<br>192.9 MiB (202.3 MB) – 2,062,892 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 0261eab0d99544a2ff3700dcd1310de6<br>SHA1: 739067677ccdaf8c761672a0fbacdb1d36a509f0<br>SHA256: 986b3d455b4ab33456dc74ecf7b692f9ab1d2eb57fee72aab8650aa0739dfda5</pre></details></small>⬇️ **[ipv6-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-fr.tsv?inline=false)**<br>193.5 MiB (202.9 MB) – 2,062,892 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: f40e2e8c3f279b78d3fca12ec2ae3816<br>SHA1: 54592b959dae52403ec0d3afca32a84106dacc94<br>SHA256: 1e822ab7387fd0cfdbc90dd3ef22c123a41c5ddaafd8faf0626fa79619156ec0</pre></details></small>⬇️ **[ipv6-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ja.tsv?inline=false)**<br>213.4 MiB (223.8 MB) – 2,062,892 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 742dd3d5c6c6dcbc5dd6cc8de2656e91<br>SHA1: 1f903a80dcd54ce884e4f604e8dd547f4d25e64f<br>SHA256: d985c674dba8911eeba9aa01bf3c9558868cecc9387e81e5d33a1dab2119990f</pre></details></small>⬇️ **[ipv6-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-pt-BR.tsv?inline=false)**<br>192.8 MiB (202.2 MB) – 2,062,892 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: f63c25f872cb1e6e725ab6c99afccc47<br>SHA1: e35e98bf9f2712ac767575ea031f0a3dbe691550<br>SHA256: f182fc63105cd582b9aea39996f42a46d8f2ccced17bb018e03e38d904ba3d44</pre></details></small>⬇️ **[ipv6-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ru.tsv?inline=false)**<br>216.3 MiB (226.8 MB) – 2,062,892 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 2873b124720b54f47619120d7a666227<br>SHA1: 0a65315930b73d90700b234fee382776100aaf1b<br>SHA256: a06c0de19eeccbec29ab07f684a11afa32ecfc6cd328218ce8efac7c51e0172d</pre></details></small>⬇️ **[ipv6-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-zh-CN.tsv?inline=false)**<br>199.4 MiB (209.1 MB) – 2,062,892 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8cdc6422434d89fac30d770927872151<br>SHA1: de5499be378fba2880a91367fc921adf850e3f6c<br>SHA256: 8952b8305655231b909595fbff97a46f2a0c3febc0355c8f971b444a2b200823</pre></details></small> |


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
