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
| [server-country (GeoFeed + Whois + ASN)](#geofeed-whois-asn-database) | 🅭🄍<br>CC0 1.0 | Country | Daily<br>IPv4: 2026-12-16<br>IPv6: 2026-12-16 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false)**<br>5.879 MiB (6.165 MB) – 294,257 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 63a7751303ad23c9fdc1d2773d73ce26<br>SHA1: 025a55eafd042900931fbd4a84e71b281bd9cf61<br>SHA256: 812c845a4a208f901149ce3e4ec78b97457a1e444abf46caf64ceb59ab772165</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false)**<br>18.33 MiB (19.22 MB) – 278,568 rows – 253 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 78be90b2cc4cfe0c85708337a7d242c1<br>SHA1: 95fc151ae76947c4751be43f533a02b17c89e692<br>SHA256: 1dcb415e8c3788b2d5873086e8922d8809eb91ccdcd92f383a92ef9a64401c50</pre></details></small> |
| [iptoasn.com](#iptoasncom-database) | 🄍<br>PDDL v1.0 | Country | Daily<br>IPv4: 2026-11-01<br>IPv6: 2026-11-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false)**<br>9.186 MiB (9.632 MB) – 459,655 rows – 242 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 84167ee008949c7e879c18eaa6df481d<br>SHA1: e998f760da828517741b8a57f76ceac532d2afea<br>SHA256: 03cc8544ec1d65aa3d43c09d4f8db8b5471fb5a48eb435c2e8626cb2c202790e</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false)**<br>7.883 MiB (8.266 MB) – 119,798 rows – 225 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 93720f717969024f48fd382cad72f274<br>SHA1: 5173d179b24a928fce65b1c5c1194626035a37ab<br>SHA256: 645dfd169109e1cda747277411d71f68ca9d428d01b715756c1925f6ae7473f0</pre></details></small> |
| [IPinfo.io](#ipinfoio-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Daily<br>2026-12-16 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false)**<br>13.87 MiB (14.55 MB) – 694,701 rows – 249 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 5b4bbc516dc9c104348039d0c6939e31<br>SHA1: 34d639bd1e3979b831b3427a1829cc89d837ca2c<br>SHA256: dc65f06def69e1ae9132e2f54e38bba7dfe2daaa6fdb69f4f01e25d861007c1a</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false)**<br>40.99 MiB (42.99 MB) – 622,973 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: dba0f2fe108c4f8c7110f9a91d7bbff4<br>SHA1: 75ee8f5c8721cfceaa80ae06262369298c13c7b7<br>SHA256: bfdf3d227f87ef8be87ffc011ac7468d779ccb39994399e0c0e7311c3ae4768a</pre></details></small> |
| [DB-IP Lite](#db-ip-lite-databases) | 🅭🅯<br>CC BY 4.0 | Country | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false)**<br>7.321 MiB (7.676 MB) – 366,755 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 92b356182b698a247d1cb49c68edba19<br>SHA1: 71c700d343a9e8f65318c0ae2699019426354b6d<br>SHA256: cce27216b6b3221796af584ecd86b51d4a4e7aff1dd29b5e7e7b3284581f4078</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false)**<br>22.67 MiB (23.77 MB) – 344,470 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4b0f148a3d5ba053a2963d79b0378e55<br>SHA1: 4bebfd0f4c6887b47a08f7a4b958936828df13fe<br>SHA256: 308052f71ce1c170495218957c5cb45f07a68680dcf8385b754bad3e4ba2611e</pre></details></small> |
| | | Full Location | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv4.tsv?inline=false)**<br>205.3 MiB (215.3 MB) – 3,599,291 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 06a344ec1c0b4903dfac4464bf9e2e00<br>SHA1: 57a7b1c4bcac60524bd360dc1c4e3f47640b3fa5<br>SHA256: f62704828dd555ca944ce6f1c92cd1075001961ddfa7c13cf3a8e3983f49f24c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv6.tsv?inline=false)**<br>404.0 MiB (423.6 MB) – 3,924,966 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8809c8cef6650fe61c7c589bc25da0bf<br>SHA1: be1210d4f6f1fef36d467ccb7b66640eefba94e9<br>SHA256: 204329cd00bfdae3bdb39b4b23e4986fa986468872a1b9cec81d769b45553507</pre></details></small> |
| [IP2Location LITE](#ip2location-lite-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Bimonthly<br>IPv4: 2026-12-14<br>IPv6: 2026-12-14 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false)**<br>5.825 MiB (6.108 MB) – 291,638 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c546add3604640f38002697c5ea44cb4<br>SHA1: 79f116bf886b8898f53b4ceb2a7a3583a872d976<br>SHA256: ba5b8988deebda515a4b9ceb99cc7ca83b409e152a31d53337543260ca4ebe5c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false)**<br>26.04 MiB (27.30 MB) – 395,648 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 1008511f161b09b5482a9036d3950619<br>SHA1: d9ed40a78d48fe3a6c02b9a048ff835706a8605c<br>SHA256: 71d51c85e3772d99c6267b76d9b2a883b030239392db5ca203130a1633fc04e8</pre></details></small> |
| | | Full Location | Bimonthly<br>IPv4: 2026-12-14<br>IPv6: 2026-12-14 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv4.tsv?inline=false)**<br>168.8 MiB (177.0 MB) – 2,918,714 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4dadfda234856d72cbc91d7904c8e605<br>SHA1: d34a7d9e4fa62841fac75900b51133052414777d<br>SHA256: 659eed38284a97724e51c10ac4fe6f7fd1802e0882ade6982b89d87c247cc685</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv6.tsv?inline=false)**<br>325.2 MiB (341.0 MB) – 3,148,813 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4fe0fdf604cbab81cc5e6fab3a5a13e3<br>SHA1: 2e444ce9b76992bed184f8d89aba0907994423ce<br>SHA256: 102f797879364ce75b6bd437951b66e6d2399bad2b9bc2ca41cd01d29a66aeae</pre></details></small> |
| [GeoLite2](#geolite2-databases) | 🅯🄎<br>GeoLite2 EULA | Country | Weekly<br>IPv4: 2026-12-15<br>IPv6: 2026-12-15 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false)**<br>11.49 MiB (12.05 MB) – 575,226 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 3b241d6f9f2d1e6800ec6d586b37368f<br>SHA1: d7e1736ecb7d61e7224d30fa265a62de58d962f9<br>SHA256: d1111b01b952beac4eae50daeba5da3fb2a816292d2b4a9b8bb00e000f9dd15a</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false)**<br>32.56 MiB (34.14 MB) – 494,743 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 86661f0d02cf9384069be452ef027820<br>SHA1: 3fea07ab7217f97b6782e4069963191975f05e8d<br>SHA256: b19f61002e7e43d03c56e1f4429c4f0979f9476ee8cc4fedcf38d01f4b714599</pre></details></small> |
| | | Full Location | Weekly<br>IPv4: 2026-12-15<br>IPv6: 2026-12-15 | ⬇️ **[ipv4-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-de.tsv?inline=false)**<br>184.2 MiB (193.1 MB) – 3,609,976 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 877e754b9cc454e480770de429591a78<br>SHA1: 926dcd7ae76b400ba0a66c118c2d7a38f7e9dc5d<br>SHA256: efbcf8864da02ae6a3e6440911299c410f26a1ba718bc04d556356cf94d29860</pre></details></small>⬇️ **[ipv4-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-en.tsv?inline=false)**<br>192.4 MiB (201.7 MB) – 3,609,976 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ff6f759067c828ec59da6e2e2130b8d2<br>SHA1: 7a23109f6f3da0e265aa7ef8d139ddfde7e2195a<br>SHA256: cbe907e1133153c61340e8ff10c2e9e76b2fddc81e117a1a11a699edaa3fbe41</pre></details></small>⬇️ **[ipv4-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-es.tsv?inline=false)**<br>183.4 MiB (192.3 MB) – 3,609,976 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4f24c59397c36407b8298eb9ae7dbf28<br>SHA1: 922e69ed9d5a5dce1368865da408651f37cb91a0<br>SHA256: 0671cc9edc361234bcec11a06be21f892eb5809c2cc8b0858d7dee332ddfd09d</pre></details></small>⬇️ **[ipv4-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-fr.tsv?inline=false)**<br>184.8 MiB (193.8 MB) – 3,609,976 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 0f9c990455f8b60c6bfc5f18c0ea94e5<br>SHA1: 7cd397935e33f39bf398d846d14d4847118c6139<br>SHA256: eaa5224a0cd937e9922c9b896be553d7bd4a40adf972872c55e42dd8b1e3f785</pre></details></small>⬇️ **[ipv4-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ja.tsv?inline=false)**<br>231.8 MiB (243.0 MB) – 3,609,976 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 35ac3529024e4d343cff8cd516f72a4f<br>SHA1: e06cd3f4af6bea16934ff5343833e1a93468573a<br>SHA256: 99771b267215602698a592c4c412b03899858b61619560805a422ed5306e8e3c</pre></details></small>⬇️ **[ipv4-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-pt-BR.tsv?inline=false)**<br>182.8 MiB (191.6 MB) – 3,609,976 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: bddbb1c8ed754bc38061a25ab0e5c85d<br>SHA1: f4ef6b2674b70d2bed66608aeb19b4ed3326c9fd<br>SHA256: 267b0352786ffcf153165ce26e244d13f3e20b0204e380ad8b48a117e2b8d28b</pre></details></small>⬇️ **[ipv4-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ru.tsv?inline=false)**<br>230.6 MiB (241.8 MB) – 3,609,976 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: a61fe0df95289200f3cc5a21fc8c5497<br>SHA1: 331fa49281950fab3e2f19deedea39f4546ece01<br>SHA256: 7b55cf79b6d4b02c9ad121732b8b0dd72dc70864f524d3b243c8bdc16601da31</pre></details></small>⬇️ **[ipv4-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-zh-CN.tsv?inline=false)**<br>196.8 MiB (206.4 MB) – 3,609,976 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 0d46ce485422e47c95711ee357069c14<br>SHA1: 0fef69a2ff86ed487494ecdc83a72205a56b23ef<br>SHA256: d61e2f63efc5695caacf3dc15841185ec34c71cc4dd2e64806502484c06dd9c5</pre></details></small> | ⬇️ **[ipv6-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-de.tsv?inline=false)**<br>194.6 MiB (204.0 MB) – 2,053,822 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 6ae473de1794da98f518de002cd41d17<br>SHA1: 3a1dd172684db916db86ca0187aaf658a42ba659<br>SHA256: 9a1be823665cab64b5560d14d932cb40b9c4c74ca9bfac31dc6e38afc2d97b14</pre></details></small>⬇️ **[ipv6-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-en.tsv?inline=false)**<br>197.6 MiB (207.2 MB) – 2,053,822 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 0421185d0cc9ced9f5ae192d69ecd87b<br>SHA1: 459126113905b5c719f6d16f029c0835149eeb11<br>SHA256: 978d422cc932a6443a6807802d674a786970f05cbb405534b3d50d82e2c6467d</pre></details></small>⬇️ **[ipv6-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-es.tsv?inline=false)**<br>192.1 MiB (201.4 MB) – 2,053,822 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c8efb9f3ea452898f9628344afc617d5<br>SHA1: cb30eb0677f48012bb4efbcc76046b897ed315c9<br>SHA256: 52dc154ceb7455f7c716ad7301f0c0c83180d788f7aeaffa85d8a7860426ba9c</pre></details></small>⬇️ **[ipv6-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-fr.tsv?inline=false)**<br>192.6 MiB (201.9 MB) – 2,053,822 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 64fefc2ff59e1d73dd23067d07be381e<br>SHA1: a14b159aa8fa18d5b54c72443103ce8207a2ca13<br>SHA256: a940f3a4db0508902a2957b8049e08992c9acf4929bbf2104d85f8d843ca02cf</pre></details></small>⬇️ **[ipv6-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ja.tsv?inline=false)**<br>212.4 MiB (222.7 MB) – 2,053,822 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4f7b5d5abe99df6c6ff294fc624cf729<br>SHA1: 1f60926c2bc4062b2129e1cfe3765660369f17ea<br>SHA256: 533779b085cb74f7999470572588777fc69e63bb1b5b28c588c776053b19b914</pre></details></small>⬇️ **[ipv6-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-pt-BR.tsv?inline=false)**<br>192.0 MiB (201.3 MB) – 2,053,822 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 496bfd3ef0e6ee43770bb547e0e48f89<br>SHA1: b0b6c9f3501c1e5b565caa6f06752db27d6092fa<br>SHA256: 96463fa313f7d526f11377898a8f4b1a0df3200d5540cf404cd6dcd4cc31952e</pre></details></small>⬇️ **[ipv6-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ru.tsv?inline=false)**<br>215.3 MiB (225.7 MB) – 2,053,822 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 7b669903a5f10b12e84d9faeef1881b0<br>SHA1: 7f718f42da5c4a278c0d6a1d52bb115ad1572f28<br>SHA256: 29619f00c8696fcacb0e31348b87ea9bfb15da84a578e01c0f7d6205fb60a9b4</pre></details></small>⬇️ **[ipv6-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-zh-CN.tsv?inline=false)**<br>198.4 MiB (208.1 MB) – 2,053,822 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d7936123cd903ed48bb23c05f0826635<br>SHA1: 021da07baec9d018f9ee8d735e84b522c6fb8799<br>SHA256: 42513d472c77ce0be869549cbd962c34cc8413387f371d1980c7de626e41e8a3</pre></details></small> |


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
