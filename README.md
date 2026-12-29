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
| [IPinfo.io](#ipinfoio-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Daily<br>2026-12-29 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false)**<br>13.73 MiB (14.39 MB) – 687,230 rows – 249 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c9210eafb50e78861aa1f2d1f5fae0b6<br>SHA1: 86457fbb3d51667751806371cc06e68a677521cd<br>SHA256: 39230b6969fb7088edccb421e1e7bcc62e8d0c30cb2b0eb98e4b91206f03deac</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false)**<br>54.07 MiB (56.70 MB) – 821,734 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ad9bdedf7fc6f07359f39da08ed51a8e<br>SHA1: f244daa755b4027b94bda93cdf44325533702b90<br>SHA256: d8e28493c4a7790e076764e76d6dc54e8d0e2ec25c1579f65f1290b49fd0209b</pre></details></small> |
| [DB-IP Lite](#db-ip-lite-databases) | 🅭🅯<br>CC BY 4.0 | Country | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false)**<br>7.321 MiB (7.676 MB) – 366,755 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 92b356182b698a247d1cb49c68edba19<br>SHA1: 71c700d343a9e8f65318c0ae2699019426354b6d<br>SHA256: cce27216b6b3221796af584ecd86b51d4a4e7aff1dd29b5e7e7b3284581f4078</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false)**<br>22.67 MiB (23.77 MB) – 344,470 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4b0f148a3d5ba053a2963d79b0378e55<br>SHA1: 4bebfd0f4c6887b47a08f7a4b958936828df13fe<br>SHA256: 308052f71ce1c170495218957c5cb45f07a68680dcf8385b754bad3e4ba2611e</pre></details></small> |
| | | Full Location | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv4.tsv?inline=false)**<br>205.3 MiB (215.3 MB) – 3,599,291 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 06a344ec1c0b4903dfac4464bf9e2e00<br>SHA1: 57a7b1c4bcac60524bd360dc1c4e3f47640b3fa5<br>SHA256: f62704828dd555ca944ce6f1c92cd1075001961ddfa7c13cf3a8e3983f49f24c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv6.tsv?inline=false)**<br>404.0 MiB (423.6 MB) – 3,924,966 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8809c8cef6650fe61c7c589bc25da0bf<br>SHA1: be1210d4f6f1fef36d467ccb7b66640eefba94e9<br>SHA256: 204329cd00bfdae3bdb39b4b23e4986fa986468872a1b9cec81d769b45553507</pre></details></small> |
| [IP2Location LITE](#ip2location-lite-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Bimonthly<br>IPv4: 2026-12-14<br>IPv6: 2026-12-14 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false)**<br>5.825 MiB (6.108 MB) – 291,638 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c546add3604640f38002697c5ea44cb4<br>SHA1: 79f116bf886b8898f53b4ceb2a7a3583a872d976<br>SHA256: ba5b8988deebda515a4b9ceb99cc7ca83b409e152a31d53337543260ca4ebe5c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false)**<br>26.04 MiB (27.30 MB) – 395,648 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 1008511f161b09b5482a9036d3950619<br>SHA1: d9ed40a78d48fe3a6c02b9a048ff835706a8605c<br>SHA256: 71d51c85e3772d99c6267b76d9b2a883b030239392db5ca203130a1633fc04e8</pre></details></small> |
| | | Full Location | Bimonthly<br>IPv4: 2026-12-14<br>IPv6: 2026-12-14 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv4.tsv?inline=false)**<br>168.8 MiB (177.0 MB) – 2,918,714 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4dadfda234856d72cbc91d7904c8e605<br>SHA1: d34a7d9e4fa62841fac75900b51133052414777d<br>SHA256: 659eed38284a97724e51c10ac4fe6f7fd1802e0882ade6982b89d87c247cc685</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv6.tsv?inline=false)**<br>325.2 MiB (341.0 MB) – 3,148,813 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4fe0fdf604cbab81cc5e6fab3a5a13e3<br>SHA1: 2e444ce9b76992bed184f8d89aba0907994423ce<br>SHA256: 102f797879364ce75b6bd437951b66e6d2399bad2b9bc2ca41cd01d29a66aeae</pre></details></small> |
| [GeoLite2](#geolite2-databases) | 🅯🄎<br>GeoLite2 EULA | Country | Weekly<br>IPv4: 2026-12-29<br>IPv6: 2026-12-29 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false)**<br>11.59 MiB (12.15 MB) – 580,400 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 35736c6f9afd01712f772ed4e9d05f8f<br>SHA1: 16255756e752b284016d52edc23ac2b0a542c86a<br>SHA256: 25abf89d435f6438cbc8b716eeea708a69b127496b97c8242d8d66129a726607</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false)**<br>32.96 MiB (34.57 MB) – 500,944 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 7c4e0536362b2fea86c3e092c0513485<br>SHA1: 8042c0c5cd20253cf86088f1675c1e180568a6eb<br>SHA256: 3ab329f9f7301d0737640b31bc4c9024145c47d2eb04c6c4c69ea8ba72d6202f</pre></details></small> |
| | | Full Location | Weekly<br>IPv4: 2026-12-29<br>IPv6: 2026-12-29 | ⬇️ **[ipv4-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-de.tsv?inline=false)**<br>184.1 MiB (193.1 MB) – 3,608,135 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: b3265cc4bd451d76d905a1f5bb78c1b7<br>SHA1: 0f3afdf322e973861fb83cca7d9c2e588690912a<br>SHA256: 1b747c6037121d14199822b72a2f5d6e0ccdd39c2093c617e3f1dc1374064095</pre></details></small>⬇️ **[ipv4-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-en.tsv?inline=false)**<br>192.2 MiB (201.5 MB) – 3,608,135 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 7b0fbe9c90d5a9211f83263e28b0e245<br>SHA1: 7350d7a1d829c2732b58c5c6de4a84f9b9457fd5<br>SHA256: 9504d304251dfc30861b462bf93ff19969722defbff003b65e3d80e412ab7340</pre></details></small>⬇️ **[ipv4-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-es.tsv?inline=false)**<br>183.2 MiB (192.1 MB) – 3,608,135 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4352eef37cdaa5c190c77cfa68a0aef1<br>SHA1: 3b7dbbe4dd91f4d9110b7a5fa1a572e1311b5738<br>SHA256: efffbb03ea211fd447346c018f987a05ccedc4eb3cf9cc2b01b7b236366a3f17</pre></details></small>⬇️ **[ipv4-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-fr.tsv?inline=false)**<br>184.6 MiB (193.6 MB) – 3,608,135 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 0e063401ede9be37733edfcfcd2a3bdd<br>SHA1: a75c1a00e5bb5cbbf60b9247e6c69f89484755c4<br>SHA256: 10d2e5698b87b2c5cef419c76c455a012913b5346a884979bd81757bfcee8618</pre></details></small>⬇️ **[ipv4-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ja.tsv?inline=false)**<br>231.5 MiB (242.7 MB) – 3,608,135 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: bd8fe236d740917d7cc0f61ecef81168<br>SHA1: f8b5b9a6d3630dbdbf5655bcfc86f345d9f038f4<br>SHA256: 2facb37d587830ee032790d4e347aa83e9352e12ba949d98bc0ec3e9cdebd422</pre></details></small>⬇️ **[ipv4-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-pt-BR.tsv?inline=false)**<br>182.6 MiB (191.4 MB) – 3,608,135 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: aa975296f877b0b4e1edbf5bb3acd20c<br>SHA1: 8247107e49cc47215cc8b03e57ae734dda2c03f7<br>SHA256: 09874a7ce7d483ebacc5747a6806c2d6f4a35db2605330c4e71f378b8b284ecd</pre></details></small>⬇️ **[ipv4-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ru.tsv?inline=false)**<br>230.3 MiB (241.5 MB) – 3,608,135 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ea2e68ea81f7ed0c2e273ee9f6515b75<br>SHA1: 1e2bf9ae91a7ab777f4290cddbdd8d1f589aaebd<br>SHA256: b4464ee83a5924132f34aaa8b48453c7e9de26dec54dbdad071623d25a1f334f</pre></details></small>⬇️ **[ipv4-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-zh-CN.tsv?inline=false)**<br>196.5 MiB (206.1 MB) – 3,608,135 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: bc530f2a8edd7068370da1ddc0724cdb<br>SHA1: dcee3671788e75cf472601a9105f9429ac2772ef<br>SHA256: 3887300aad8b8287bb2642e7fd8035e12181a493dc1de58d8a343b741c100ac4</pre></details></small> | ⬇️ **[ipv6-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-de.tsv?inline=false)**<br>194.7 MiB (204.1 MB) – 2,055,626 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d7cec0a1750e8f28fdec1ca159e7b240<br>SHA1: 865411941d711f06aa3aa3b771ff8cc77ce6238a<br>SHA256: dbc5e9f7bb8cf3a5ec9dfdbfd233aaf58341d510edff65c9bc58d62330d8ab89</pre></details></small>⬇️ **[ipv6-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-en.tsv?inline=false)**<br>197.7 MiB (207.3 MB) – 2,055,626 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 06ed2153659ab7e43ec98b77e4c69203<br>SHA1: 81ebf80cd3f8ef4017c0053a87ac8712ab34ab4c<br>SHA256: 2d86381302d54a5ba7fd1900bad9feea9d2e9a4b6d9567ffd92326db7453257c</pre></details></small>⬇️ **[ipv6-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-es.tsv?inline=false)**<br>192.2 MiB (201.5 MB) – 2,055,626 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: be49344150fd43db75ecefc3273ab1a3<br>SHA1: 23e802f44b1b25fbaeb0710026cc36f0c9556ead<br>SHA256: 4d2693580ef7f422a1d78cbb0bb6d9bad3b931d66708be5ed1dc3fc52bbe10da</pre></details></small>⬇️ **[ipv6-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-fr.tsv?inline=false)**<br>192.7 MiB (202.1 MB) – 2,055,626 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 7c3c92356d1593e373cacbde367d0c1e<br>SHA1: 047ecaa8aacd8b262b5fe182c4b8d885c56c6291<br>SHA256: 71ad3cfc8c0e1554f49d1bd9505101d0a67f2dda4ea728546dd59fa25f218aec</pre></details></small>⬇️ **[ipv6-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ja.tsv?inline=false)**<br>212.6 MiB (222.9 MB) – 2,055,626 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: fedb05bc34c95b01776a43d76891c362<br>SHA1: 1545c7af781c0eaea2cc34bf89ca84d9c746d670<br>SHA256: e76de2d982681d4d4f145c68cffa7313f36f7fece58fd66ec802421b11674120</pre></details></small>⬇️ **[ipv6-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-pt-BR.tsv?inline=false)**<br>192.1 MiB (201.4 MB) – 2,055,626 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 3a64f88993324b4ee93545671f1a9c58<br>SHA1: 2de28e6ace4b3b45d067e5c0f4c8b4ee0115aaa9<br>SHA256: 09422c3ac71729471cb874123ed76348911c3382736e64ba210c54516deb5195</pre></details></small>⬇️ **[ipv6-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ru.tsv?inline=false)**<br>215.4 MiB (225.8 MB) – 2,055,626 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 88e898951f1427f1481aae65be1ea826<br>SHA1: 213a6a70e4b2c7a4bf922488987b908eed3ab68d<br>SHA256: ab0f896c34ce0db5d08c96bc3a7f032890fde47543267cfe60b3fd04765fa125</pre></details></small>⬇️ **[ipv6-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-zh-CN.tsv?inline=false)**<br>198.6 MiB (208.3 MB) – 2,055,626 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c6f9de977de0f5a5f2b261dbc271b766<br>SHA1: b0eed48107caa3aff0b1d8341aeb91ffc15cbc32<br>SHA256: b11d95d73fe6c1f74728fe11d3793783451c3a8ff48a39677ba5ef3269442ed0</pre></details></small> |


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
