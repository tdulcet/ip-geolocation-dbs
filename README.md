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
| [server-country (GeoFeed + Whois + ASN)](#geofeed-whois-asn-database) | 🅭🄍<br>CC0 1.0 | Country | Daily<br>IPv4: 2027-01-01<br>IPv6: 2027-01-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false)**<br>6.052 MiB (6.346 MB) – 302,991 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8ab2149101c3b89aba54ad44efc24576<br>SHA1: 0577468e4ec42f71f79d3fcab7898047b2cbc471<br>SHA256: 93b156222d175f9a7cbd8128b600ab538286d19ae29c74cb64f684778cd94476</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false)**<br>18.55 MiB (19.45 MB) – 281,852 rows – 253 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 7bf9de40b32b83ce151619053b4a797d<br>SHA1: 449daf895f59416c6d84b0fc493dfb272c20a488<br>SHA256: 7b40754fbcdcdb9a3c1717fd929ebc9efa9c0a0fed2ac2bb3eba22d1e590d6b6</pre></details></small> |
| [iptoasn.com](#iptoasncom-database) | 🄍<br>PDDL v1.0 | Country | Daily<br>IPv4: 2026-12-23<br>IPv6: 2026-12-23 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false)**<br>9.247 MiB (9.696 MB) – 462,759 rows – 242 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d4c5e2ed819a26639a215a14e7a13530<br>SHA1: 9168763fcfe99475e366fa62331617159a91c721<br>SHA256: 2588b3f3f478648ef7a3e1e844dd75a59e8192d97a0d7de266d1499485b5d1ce</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false)**<br>8.037 MiB (8.428 MB) – 122,134 rows – 223 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8b62d504b1820678382f6bc903a5bc5d<br>SHA1: 8f8134eba5a05055db20f13032b3fbf2878369a1<br>SHA256: a5d18be7df996cdea5b203d838856e32cfd1781d70a76260589698101e7340b3</pre></details></small> |
| [IPinfo.io](#ipinfoio-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Daily<br>2027-01-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false)**<br>13.73 MiB (14.40 MB) – 687,536 rows – 249 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 597d0e6bbe8cd56c788d001e16797365<br>SHA1: 735a6507e0684b8286522abbea49151010fc1f6e<br>SHA256: 97cf35a13540e3b4b5d4f6dff6d1d1b8aa3a6ed319facfc8f9b1ef6b103940ca</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false)**<br>54.19 MiB (56.83 MB) – 823,574 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 26dbebda9ddcee70394587531b8db18f<br>SHA1: 01bfe20724dc84a3cb32e2be07691c9e7fa60013<br>SHA256: 7a01eba3e70644a96516d785a1d71ad194b818bf27408e3e19794e6358bfea48</pre></details></small> |
| [DB-IP Lite](#db-ip-lite-databases) | 🅭🅯<br>CC BY 4.0 | Country | Monthly<br>2027-01-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false)**<br>7.460 MiB (7.822 MB) – 373,791 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ec8e25d5a0abac3ed5edc99b9578a2a5<br>SHA1: bad7cb3b13594fcabf242b845cfd40df26cc3088<br>SHA256: 69a4f46b3ce81b235a61a95b14b51ddf679c65d62076a25d89f003f0a6602887</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false)**<br>19.13 MiB (20.06 MB) – 290,722 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 53eaf87ef21dd78f68a0d08fa68d914b<br>SHA1: 656213d903dc4589540bb96ff57eedf0faa11c44<br>SHA256: bc0220778f3038632da83770511d896b07f81278ea3df14ec45875297a38bf8a</pre></details></small> |
| | | Full Location | Monthly<br>2027-01-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv4.tsv?inline=false)**<br>205.5 MiB (215.4 MB) – 3,598,870 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: a9d19158b34683da7e24a9c0e805a387<br>SHA1: 0b9474a9dca0627c25169b9e5e80e7ea87f45c54<br>SHA256: 2ce194fc99dcdf32303e310386a17fdc5444d1925248c62db0b419dc67dbaa1d</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv6.tsv?inline=false)**<br>383.8 MiB (402.4 MB) – 3,727,495 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: dda29da98c4c5cf8bd5def8dbee544fe<br>SHA1: 4c42c5470121d759778093493cdbf4ccd9239a4b<br>SHA256: 92c59b60362af68019b44b46eaf5ba682b5aadf7856022f2eaebe479e9f3cb64</pre></details></small> |
| [GeoLite2](#geolite2-databases) | 🅯🄎<br>GeoLite2 EULA | Country | Weekly<br>IPv4: 2027-01-01<br>IPv6: 2027-01-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false)**<br>11.60 MiB (12.16 MB) – 580,722 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 70f770b4d7b44c0e6857280d10c63c92<br>SHA1: f943714ca2efa7c3d99a93cd141bca0e51011bea<br>SHA256: c1462219632dee81436db978af9ab94bcccb679ba3a55eb9e34246dc649e9cf8</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false)**<br>32.98 MiB (34.58 MB) – 501,157 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 9d7d95347fc31a53ba885fc2ccab992f<br>SHA1: bd978b48b6b906fd0a10dc935123db380e2a16fb<br>SHA256: e4ad149a9b27a2a6926ac9fd20297601595a43e6c44ac09d63e333bb0b316092</pre></details></small> |
| | | Full Location | Weekly<br>IPv4: 2027-01-01<br>IPv6: 2027-01-01 | ⬇️ **[ipv4-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-de.tsv?inline=false)**<br>184.2 MiB (193.2 MB) – 3,610,263 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 61300d919c3f3dbad2d5ed1e5d06501e<br>SHA1: 0bd39d672be4d80ad34e5ac88ddef767af439cd4<br>SHA256: 2be8580a0c204c86327318ec283c9fd21ab5f1904464bbee9d31f536c8f79ab3</pre></details></small>⬇️ **[ipv4-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-en.tsv?inline=false)**<br>192.3 MiB (201.6 MB) – 3,610,263 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 19a5db00781df69853de053e28e2cf2c<br>SHA1: 7e169643fc8c9d85dba8b283fc22e31234770b46<br>SHA256: cd19a290152a52016fb129778303405e7c34affb8a2dcfeef7d557958fbe41ad</pre></details></small>⬇️ **[ipv4-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-es.tsv?inline=false)**<br>183.3 MiB (192.2 MB) – 3,610,263 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 82829a679c0368d7515d01ba0ab19e01<br>SHA1: a34ccb7903883454d1781351ccc2325ecec04eda<br>SHA256: 59a1babbe9ad5cc27b555a72ed719f91d64520875ddf03e3ce7d60bbdc57109c</pre></details></small>⬇️ **[ipv4-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-fr.tsv?inline=false)**<br>184.8 MiB (193.7 MB) – 3,610,263 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d07392d222a0b7fcee5f2ba2fc602434<br>SHA1: b528050135933da7e5f9358f1bf35853ee964fa6<br>SHA256: 31089895b964a754f4394557222d8b4de1a8b0e92df89ff00973d47318bb8533</pre></details></small>⬇️ **[ipv4-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ja.tsv?inline=false)**<br>231.6 MiB (242.9 MB) – 3,610,263 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 5cb8050714ad4e811a495b16edb952ab<br>SHA1: e05b8e3b092fedd87159ae4fbbf7819406b605cf<br>SHA256: ac96fa6cd75724d708a9ddf8ae94433aa1c84b291c97ea5d655c2d1636157f21</pre></details></small>⬇️ **[ipv4-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-pt-BR.tsv?inline=false)**<br>182.7 MiB (191.5 MB) – 3,610,263 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: f26c8c735abab677f5999fe212e209b5<br>SHA1: 607a1bf5c42fbcf38cd96193d25ecac6bd077f81<br>SHA256: 1c9e95cd08796a5559a59012f7f5e2b34fffd773582a58b8484dbee331a6bce5</pre></details></small>⬇️ **[ipv4-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ru.tsv?inline=false)**<br>230.4 MiB (241.6 MB) – 3,610,263 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: a069f5a3efb87b1c265f4948ab51e66a<br>SHA1: ef3bfd8d8fd07d73a24f387c30345bbf1c3b408f<br>SHA256: 6f42d15d5002a775aaa11fc3496162bb8012a703eee3bc60fa7e06e677921b45</pre></details></small>⬇️ **[ipv4-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-zh-CN.tsv?inline=false)**<br>196.6 MiB (206.2 MB) – 3,610,263 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 61073739adf3b3a09167fbe063936deb<br>SHA1: 0277ff97159d2fe0e4c37fc3b239d5c113659eaf<br>SHA256: da47e074e312183cc1babb0928d3b9f21d2093458563871ebe775593fa0b3794</pre></details></small> | ⬇️ **[ipv6-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-de.tsv?inline=false)**<br>194.8 MiB (204.3 MB) – 2,057,139 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 23afade082816463e5cec4e9fe43d6c3<br>SHA1: 3609c66d5ca9a11d4d2927a1cd221acff9aaed38<br>SHA256: 69c50276164f829e58891fad4c2c638378ab6e761ca22ab8f75ff1fb6db134fe</pre></details></small>⬇️ **[ipv6-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-en.tsv?inline=false)**<br>197.9 MiB (207.5 MB) – 2,057,139 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: a53942f00d8b65b6052b3904dceb9427<br>SHA1: 8507597a6fda01e31ba287f8f4c1b17da607849c<br>SHA256: a2d7a7f0745e2ce76766ffe1045651414a345f1580db81e098eacb8b47aa1a3e</pre></details></small>⬇️ **[ipv6-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-es.tsv?inline=false)**<br>192.4 MiB (201.7 MB) – 2,057,139 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: b29104b92e2a5bb5bc98ce15c575edfe<br>SHA1: 4c39601eddaaaf0b56a956e697d0860b9ae75ce9<br>SHA256: bdd29f5da25f74d829a8ab33d837fae826ef9730ab5b48a05173c25c92ac1318</pre></details></small>⬇️ **[ipv6-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-fr.tsv?inline=false)**<br>192.9 MiB (202.2 MB) – 2,057,139 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 1a367fc795ab0de993d0ae17dc5bb713<br>SHA1: 02328c41f0e051b896db34510fc0b0b6b2236d5e<br>SHA256: 74d952e5d2b42ca644a9dfd3e445d190f6b053b0e095868fcc740c60e494ce64</pre></details></small>⬇️ **[ipv6-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ja.tsv?inline=false)**<br>212.8 MiB (223.1 MB) – 2,057,139 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: fe7f3822054aa5dc822d24bcea8839c1<br>SHA1: 121f3c1dbb498b816acf5c92259251471d5de58b<br>SHA256: 03a6773ec7bd38921df580d8d0d5b3f7222316e32f4d1470838cb17855f59466</pre></details></small>⬇️ **[ipv6-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-pt-BR.tsv?inline=false)**<br>192.2 MiB (201.6 MB) – 2,057,139 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d1ed05707cbffef4880904262e36f3e1<br>SHA1: f2433af2899f87a7b0c8b249712c52ac92a2f034<br>SHA256: a1623f856adfcf792ffac53298482b558d0341487847dd5d46a204b04a4e2026</pre></details></small>⬇️ **[ipv6-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ru.tsv?inline=false)**<br>215.5 MiB (226.0 MB) – 2,057,139 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 1837eaf90164d71a881390ec0d23fe69<br>SHA1: 2bbd364fea9f632a587b8dbbac7b0ee6f9d6de19<br>SHA256: f4644e8814ba2f19acd0c24efd13a0f177cd29142f71153bd7dddd80a20220b4</pre></details></small>⬇️ **[ipv6-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-zh-CN.tsv?inline=false)**<br>198.8 MiB (208.4 MB) – 2,057,139 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: e6d4f6b513a3fd27ebdc70312e260f71<br>SHA1: 55124707cd3950c107872b045702136b68e26558<br>SHA256: c270db9453601f07df2492c7cb830cd8e8e26de9f85e3d1c787dffe8bd0f9ee6</pre></details></small> |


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
