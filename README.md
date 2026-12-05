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
| [server-country (GeoFeed + Whois + ASN)](#geofeed-whois-asn-database) | 🅭🄍<br>CC0 1.0 | Country | Daily<br>IPv4: 2026-12-05<br>IPv6: 2026-12-05 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false)**<br>5.838 MiB (6.122 MB) – 292,227 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 89a6bd9f7a9b2eb6946f328e009767df<br>SHA1: e6090cd76a5810fcad76f8f555adb208c46006ee<br>SHA256: 844c07c9a827f18a77d60c06ead82fe91ca101cf7c018412870f0f30b9b3f11c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false)**<br>18.20 MiB (19.09 MB) – 276,646 rows – 253 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c9afed161d502c8c87e6cdc8f939524b<br>SHA1: 5e329b5d914829c4b8128fe9c344552fa9cdf645<br>SHA256: 4d748d8d2e067bd91bdb556e696a5fc854b9227f9dcaf36355fd2b69d347bbd0</pre></details></small> |
| [iptoasn.com](#iptoasncom-database) | 🄍<br>PDDL v1.0 | Country | Daily<br>IPv4: 2026-11-01<br>IPv6: 2026-11-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false)**<br>9.186 MiB (9.632 MB) – 459,655 rows – 242 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 84167ee008949c7e879c18eaa6df481d<br>SHA1: e998f760da828517741b8a57f76ceac532d2afea<br>SHA256: 03cc8544ec1d65aa3d43c09d4f8db8b5471fb5a48eb435c2e8626cb2c202790e</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false)**<br>7.883 MiB (8.266 MB) – 119,798 rows – 225 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 93720f717969024f48fd382cad72f274<br>SHA1: 5173d179b24a928fce65b1c5c1194626035a37ab<br>SHA256: 645dfd169109e1cda747277411d71f68ca9d428d01b715756c1925f6ae7473f0</pre></details></small> |
| [IPinfo.io](#ipinfoio-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Daily<br>2026-12-05 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false)**<br>14.00 MiB (14.68 MB) – 700,872 rows – 249 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 0ba89953830902cddb679b78e0205b9b<br>SHA1: e857674d2c1a9948672dadd1e0576e6357f85a6f<br>SHA256: 81b1e66aad3adb48fbbdbf9a09727a462398a18b1d8493847de7eba72e331f86</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false)**<br>41.17 MiB (43.17 MB) – 625,720 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d3030c6c2e0310ada709ea9a830be47a<br>SHA1: b0cce2e6f5f118ed0c201cb00585c5d39a5a8bcd<br>SHA256: 031ad26b66877fb0af530e5d85bf8fada614b85ceaf478cc89bf6c1c73f59611</pre></details></small> |
| [DB-IP Lite](#db-ip-lite-databases) | 🅭🅯<br>CC BY 4.0 | Country | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false)**<br>7.321 MiB (7.676 MB) – 366,755 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 92b356182b698a247d1cb49c68edba19<br>SHA1: 71c700d343a9e8f65318c0ae2699019426354b6d<br>SHA256: cce27216b6b3221796af584ecd86b51d4a4e7aff1dd29b5e7e7b3284581f4078</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false)**<br>22.67 MiB (23.77 MB) – 344,470 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4b0f148a3d5ba053a2963d79b0378e55<br>SHA1: 4bebfd0f4c6887b47a08f7a4b958936828df13fe<br>SHA256: 308052f71ce1c170495218957c5cb45f07a68680dcf8385b754bad3e4ba2611e</pre></details></small> |
| | | Full Location | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv4.tsv?inline=false)**<br>205.3 MiB (215.3 MB) – 3,599,291 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 06a344ec1c0b4903dfac4464bf9e2e00<br>SHA1: 57a7b1c4bcac60524bd360dc1c4e3f47640b3fa5<br>SHA256: f62704828dd555ca944ce6f1c92cd1075001961ddfa7c13cf3a8e3983f49f24c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv6.tsv?inline=false)**<br>404.0 MiB (423.6 MB) – 3,924,966 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8809c8cef6650fe61c7c589bc25da0bf<br>SHA1: be1210d4f6f1fef36d467ccb7b66640eefba94e9<br>SHA256: 204329cd00bfdae3bdb39b4b23e4986fa986468872a1b9cec81d769b45553507</pre></details></small> |
| [IP2Location LITE](#ip2location-lite-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Bimonthly<br>IPv4: 2026-11-30<br>IPv6: 2026-11-30 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false)**<br>5.685 MiB (5.961 MB) – 284,601 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 28967ef6ec8c0930163f9b2c1878a52f<br>SHA1: 45e6d86129d80f786b10b81774cc9f63e086ea09<br>SHA256: 938205b5889065998f63830add307f6f9cc429868a8b82674b9bc4b69a86b876</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false)**<br>25.90 MiB (27.16 MB) – 393,587 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 001a9453a7d3c1a854f03963f19d2bbf<br>SHA1: e1fe4d9b7c448b4d2fad4905733cdd051bb3df0e<br>SHA256: 9196d5f7ffc433924ba36fc46cc71dc0a681d053f440e978789f3475132df3de</pre></details></small> |
| | | Full Location | Bimonthly<br>IPv4: 2026-11-30<br>IPv6: 2026-11-30 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv4.tsv?inline=false)**<br>168.2 MiB (176.4 MB) – 2,910,743 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 84f3ff9f9a5cd4c03762e0857c4dec7b<br>SHA1: 9cbb35f0a5a4e60309f64d8647a5d2e6d132c1bf<br>SHA256: 0fe10b62d4da24d066b30ba7a1efe540cf17e1e9f28e747746a03e1c1cb54427</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv6.tsv?inline=false)**<br>321.8 MiB (337.4 MB) – 3,114,501 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ab675515d73cee5ac5b6320354ef2ac2<br>SHA1: bf9d5f5f8213592387277b871153849644a43612<br>SHA256: 2c61b54a8f9ee4a0d732ee675cbd3956899c24b380e8b3ea15f1742f66d9e5b3</pre></details></small> |
| [GeoLite2](#geolite2-databases) | 🅯🄎<br>GeoLite2 EULA | Country | Weekly<br>IPv4: 2026-12-04<br>IPv6: 2026-12-04 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false)**<br>11.48 MiB (12.03 MB) – 574,657 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 0d24a418c568ca2461125c4bac269f75<br>SHA1: 78dc7ab6d68428b78ce1bdb36ea15609ec5824d4<br>SHA256: a4a65cd2d65643ee75d736166e6e2a3071d0d9e3822a85b9b0f05e2c06f867db</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false)**<br>33.37 MiB (34.99 MB) – 507,088 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: bb060efc07cd27b2689d8f39130b058c<br>SHA1: fbed8f50feb5bd3b3b25b6ff0c58860d385be6dc<br>SHA256: a0c9baf0a7bdf778fc907949b45ba8f0aac557afe2c5b57b32c0aa206b651d66</pre></details></small> |
| | | Full Location | Weekly<br>IPv4: 2026-12-04<br>IPv6: 2026-12-04 | ⬇️ **[ipv4-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-de.tsv?inline=false)**<br>185.5 MiB (194.5 MB) – 3,636,140 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: a010747a576155c856652986c41d746e<br>SHA1: eaf59647818d15741cab99c4e2d55542944b9dd8<br>SHA256: 946cca2369fe0dc188c990670e19a36124b4986668bb2965e0e0bb2c800d1a3a</pre></details></small>⬇️ **[ipv4-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-en.tsv?inline=false)**<br>193.8 MiB (203.2 MB) – 3,636,140 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 6157af1eb3f03b0dea8637bd6ed7b34a<br>SHA1: 4dc50422ca2d8dc9d4ba1d7ce8ce9893239ebd92<br>SHA256: bb075dfd20232c151a15363976659a968c9d92ad2fdb2e9936ddacec716b15ac</pre></details></small>⬇️ **[ipv4-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-es.tsv?inline=false)**<br>184.6 MiB (193.6 MB) – 3,636,140 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 3cd3e142b4eb6046d06dec93100bae7f<br>SHA1: 6cb19969058cda705fc7b8cc5b0d6c22c8e16c0b<br>SHA256: ac51294e1e00d1abb2a0df8252f760fed34fcc6264fadeceb3179e15b6ca21a4</pre></details></small>⬇️ **[ipv4-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-fr.tsv?inline=false)**<br>186.1 MiB (195.2 MB) – 3,636,140 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: f5d668b389792d46c3e1d4fc6e22183e<br>SHA1: 4168c7189a8d40711fcefc8a5a72d8aa95f19fd6<br>SHA256: 0aa7f8b849d66425eed584d14c217ce8fe7784e1e975524718290e761b5add69</pre></details></small>⬇️ **[ipv4-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ja.tsv?inline=false)**<br>233.6 MiB (245.0 MB) – 3,636,140 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 15675d70f585212c4fb0db3f76774852<br>SHA1: 41d1d7168056ec8ae7d4d551ecb7fba8f2ab0690<br>SHA256: 200e14d3437a00e12d019e942965f2803aafcda24a9b7be180213a8a282234b0</pre></details></small>⬇️ **[ipv4-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-pt-BR.tsv?inline=false)**<br>184.0 MiB (192.9 MB) – 3,636,140 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 35def08ecee327a0bf56712e5f2129c9<br>SHA1: a360becb4649ab724e088b035890317d1cef2b4b<br>SHA256: e8afcf201dac0cddfb28e04e29972858f588e8bd4a8f36c3429a7e86abab4d42</pre></details></small>⬇️ **[ipv4-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ru.tsv?inline=false)**<br>232.3 MiB (243.6 MB) – 3,636,140 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8238627e36ab80eb48969f85a300264b<br>SHA1: ec5a5d9e762ef8e0b329022dc256226de3b18aea<br>SHA256: 90712b3909642514f9f01b6cf695799b527f8835ba928bdb21efe6c4644f11f3</pre></details></small>⬇️ **[ipv4-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-zh-CN.tsv?inline=false)**<br>198.3 MiB (207.9 MB) – 3,636,140 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: a3105a5e7c6d00d2a04bf6c0213ded25<br>SHA1: 9122a1ba84c9787a4e0e60be612d215908b44928<br>SHA256: 94882d56c47aaee93f9a9d59297ea5008eab995d8bc174cc7efb1587cf5a2b0b</pre></details></small> | ⬇️ **[ipv6-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-de.tsv?inline=false)**<br>193.5 MiB (202.9 MB) – 2,042,027 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 52e39f41d7e7cb9f3811bf5966483200<br>SHA1: a737a7516a6838c036caea7f51c52e8ab6a064cd<br>SHA256: 2174cdb123051695c9127099c6f8b8b61c4bf8c59f70fc53cf9856f4ee662ef1</pre></details></small>⬇️ **[ipv6-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-en.tsv?inline=false)**<br>196.4 MiB (206.0 MB) – 2,042,027 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 5738cc538453265d38ecf9baa61ebea0<br>SHA1: 0ab20856b578a4d4db119a7bbc3e83f1a6087925<br>SHA256: 07fb46c22e55edafc1a2c63c0c44e6b1ba7f0ee2d52b7217d2b7254d0f974426</pre></details></small>⬇️ **[ipv6-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-es.tsv?inline=false)**<br>191.0 MiB (200.3 MB) – 2,042,027 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: b13301bc9e7e4fad047ccee0a91a3940<br>SHA1: 7baeb08f6c9b0e561681d372677d9d261ed74702<br>SHA256: 29aa2d5c1dfd26a5a04d190b854d9df21c2ffbac87cf0144feac11c6f6c6715c</pre></details></small>⬇️ **[ipv6-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-fr.tsv?inline=false)**<br>191.5 MiB (200.8 MB) – 2,042,027 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: e39038804760543021cf9fa334a65e3f<br>SHA1: 7596bd4fe7c95f19cff601cf412e36138b47e89e<br>SHA256: f7bc8a64a00cdcd419370bd87e2c5786a00d4dc655432b62b7136dd6cbae8d62</pre></details></small>⬇️ **[ipv6-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ja.tsv?inline=false)**<br>211.2 MiB (221.5 MB) – 2,042,027 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: fc1861062e5c6507208fe7ce679255d5<br>SHA1: 69969c0a4d47791b8c2873deb5cfc9995c2413f4<br>SHA256: bb457df3a3360439a7fab3c837450415fe5926d4d42d1bcb425f79f42e3481ea</pre></details></small>⬇️ **[ipv6-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-pt-BR.tsv?inline=false)**<br>190.9 MiB (200.2 MB) – 2,042,027 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: da2c48e95b9dfc2241cd23d0882a24f4<br>SHA1: f4266e5a10b91eac87988ca13507f7dde0f37ad4<br>SHA256: a2f12321f8ce2c1d6cb9641a6604de1abfd1a8d49578b0de0fe24ceb70f74685</pre></details></small>⬇️ **[ipv6-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ru.tsv?inline=false)**<br>214.0 MiB (224.4 MB) – 2,042,027 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: fabeede6eb4025c76657ea06091e5729<br>SHA1: b90694756875e062c2427f6c6d7c5755f9c2b65a<br>SHA256: 663f81be3cd47d9192c12a22954e310f7f291008ff93791c1f6839a218c407f7</pre></details></small>⬇️ **[ipv6-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-zh-CN.tsv?inline=false)**<br>197.4 MiB (207.0 MB) – 2,042,027 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c050c1775932a7af643b86bd132a40f9<br>SHA1: 3f7833e3fb1a20d7d6ff031a549c557ee86cd13d<br>SHA256: b401f1aafaa9f276eaf0a5db72f8ed3679e72d8d37eb6a2d90b99860346a2bc0</pre></details></small> |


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
