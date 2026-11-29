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
| [server-country (GeoFeed + Whois + ASN)](#geofeed-whois-asn-database) | 🅭🄍<br>CC0 1.0 | Country | Daily<br>IPv4: 2026-11-29<br>IPv6: 2026-11-29 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false)**<br>5.825 MiB (6.108 MB) – 291,543 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 87f0e3f7933b74cfb7fd4cd56e568a8a<br>SHA1: ac6565e782b043a5e2e82fdeb43bd6c8d6011971<br>SHA256: acb4e1ab6133660d65029322a8e45a38d79ce49a512e3c83094cbb43136905e2</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false)**<br>18.16 MiB (19.05 MB) – 276,034 rows – 253 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 252a980014e26c4ffbf37199fb05ca96<br>SHA1: 571df15e882e3f73da6b6e4bf496842bd9af67ad<br>SHA256: 23d0afeffd812c19332025c643d0171dac11ef52c600eabf7ff5a07877a96765</pre></details></small> |
| [iptoasn.com](#iptoasncom-database) | 🄍<br>PDDL v1.0 | Country | Daily<br>IPv4: 2026-11-01<br>IPv6: 2026-11-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false)**<br>9.186 MiB (9.632 MB) – 459,655 rows – 242 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 84167ee008949c7e879c18eaa6df481d<br>SHA1: e998f760da828517741b8a57f76ceac532d2afea<br>SHA256: 03cc8544ec1d65aa3d43c09d4f8db8b5471fb5a48eb435c2e8626cb2c202790e</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false)**<br>7.883 MiB (8.266 MB) – 119,798 rows – 225 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 93720f717969024f48fd382cad72f274<br>SHA1: 5173d179b24a928fce65b1c5c1194626035a37ab<br>SHA256: 645dfd169109e1cda747277411d71f68ca9d428d01b715756c1925f6ae7473f0</pre></details></small> |
| [IPinfo.io](#ipinfoio-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Daily<br>2026-11-29 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false)**<br>12.90 MiB (13.53 MB) – 646,005 rows – 249 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 42114f5b1a5d4567e0e7b8557fb11f4d<br>SHA1: 8312c577db0d95a3e55c3ddd1e2a45be57d21653<br>SHA256: 6e9bed40661fb49b17b23acad0d573b158f7077c9824274d6d5dbf5fefc0bb3b</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false)**<br>58.34 MiB (61.17 MB) – 886,565 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: b650cb2c736c1a4105a07eb221036a5c<br>SHA1: 9fd911a4833ad2f321ab0df83b6847431dd9b8a0<br>SHA256: fb9b0bd9a266d18c1fdcd2f46994d9f3574d7358682c9a7b41e5c0b91261df8a</pre></details></small> |
| [DB-IP Lite](#db-ip-lite-databases) | 🅭🅯<br>CC BY 4.0 | Country | Monthly<br>2026-11-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false)**<br>7.244 MiB (7.596 MB) – 362,984 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 1896a3d70d9c776ebbbc51174d2dff7a<br>SHA1: 6b153e2b071d13e45ab9795a9d41e7fcbf0b910a<br>SHA256: fb52bd209b940b70d4fa6772242238a7238e3fdf267f7232a326a283a172da63</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false)**<br>24.33 MiB (25.52 MB) – 369,794 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 90147b4da0ef46e810078a3ca7e5aa0b<br>SHA1: 9df64ba895edf447da29fd2c604e9ff223a49471<br>SHA256: d30738d906d231b000d8994f7a07aee2550e5ba72a4d6ed8b60712ef87862557</pre></details></small> |
| | | Full Location | Monthly<br>2026-11-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv4.tsv?inline=false)**<br>205.3 MiB (215.2 MB) – 3,598,802 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: a48535424fbcaaabbc7dfc056e39f5a3<br>SHA1: 4394336d775415fe1a653bacbda7921ede4fd2c4<br>SHA256: a320a6ae6f82cb61d2d9b36a2baf9ed6a69c127627aabc98a1c598893700a202</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv6.tsv?inline=false)**<br>430.4 MiB (451.3 MB) – 4,178,996 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: b774537c14ceaf921dbde58aa6fb3f09<br>SHA1: 7695b1a6e7b8783b8331d8935d87fb6691eb8b0f<br>SHA256: cee773355d5c7bcb515c4efd0abc0daeb0b545de5e714601f54daa4c6c03e77c</pre></details></small> |
| [IP2Location LITE](#ip2location-lite-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Bimonthly<br>IPv4: 2026-11-14<br>IPv6: 2026-11-14 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false)**<br>5.657 MiB (5.932 MB) – 283,201 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: f559d3d04d0b023ee00044c37313155f<br>SHA1: f2851744febf1ec81c0fb7678ea93c854509da1f<br>SHA256: 9f2d57ba5bd15600148ec8af11bb5d1c73c5df8d92d43a7b8a2f04b570234a71</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false)**<br>25.36 MiB (26.59 MB) – 385,339 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: cdf132961e4276d4847e99f3e8a11394<br>SHA1: d6d8d534b0c26e7d9435a5baf39b738f96ae35b9<br>SHA256: 5d4536a256517e52942cc5cbdae8d65712adad9f30f5d40bc77a31a922337bbd</pre></details></small> |
| | | Full Location | Bimonthly<br>IPv4: 2026-11-14<br>IPv6: 2026-11-14 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv4.tsv?inline=false)**<br>168.3 MiB (176.5 MB) – 2,912,900 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 172467e52d3011a3e293a609cebc0b99<br>SHA1: 0d251ec08fa282eabfa086b49c7435c45f6ba71f<br>SHA256: c92d9b5f9f80250491431f7cc1993e1e07425841790dab124810a2868f53ee98</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv6.tsv?inline=false)**<br>318.0 MiB (333.5 MB) – 3,079,222 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 71bfec8cda51cd5a447bb2f7d9a32287<br>SHA1: 1e76c265df3cb7a6db6a8e501ddd8bd0fbbc498b<br>SHA256: 71ad483d60ebeb8e24249a5f0ca2595d67654b77b66044c6d204581783aa8d62</pre></details></small> |
| [GeoLite2](#geolite2-databases) | 🅯🄎<br>GeoLite2 EULA | Country | Weekly<br>IPv4: 2026-11-27<br>IPv6: 2026-11-27 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false)**<br>11.47 MiB (12.02 MB) – 574,158 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 035fa573e5f102c9aec266444a612ff8<br>SHA1: 3375b14f159f4c39a7bccf4e390de62ddeac079a<br>SHA256: ea07053080afbe0d32b09141879e832b68f5b7f9fbaeb4f8249293b67c832f9b</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false)**<br>33.36 MiB (34.98 MB) – 506,965 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d1600fc0543393dffffa5598ddb07bab<br>SHA1: fa2a53b4d5b58de81c5f71c849807924d494e669<br>SHA256: 9d1fe7f339676c52b75c6d0a6f6e20ebb842b8d0f16e36a93156dde318419cc3</pre></details></small> |
| | | Full Location | Weekly<br>IPv4: 2026-11-27<br>IPv6: 2026-11-27 | ⬇️ **[ipv4-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-de.tsv?inline=false)**<br>186.3 MiB (195.3 MB) – 3,650,514 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: b70966b4585aa83f14b1054ffd33a9ee<br>SHA1: 83838c782f3d6f0135b6a9b302707eab7ab3bcfe<br>SHA256: 1e7970b3e0fd05d783f542534debfc1f2516685cef6ba69cefb54049acc3a696</pre></details></small>⬇️ **[ipv4-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-en.tsv?inline=false)**<br>194.7 MiB (204.2 MB) – 3,650,514 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d69beacc4d854e5557fcdd30c7157f9e<br>SHA1: 7385ba7c1ca916bba6d9c27402a2132332339a30<br>SHA256: 10539fe56e31582b6dff66d0454049a5e8a494ebe80e870c5338d5b4a6165310</pre></details></small>⬇️ **[ipv4-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-es.tsv?inline=false)**<br>185.4 MiB (194.4 MB) – 3,650,514 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 64e005823a28d597d5d313df5d620e42<br>SHA1: b6de44c0545a0a0ae140d06d57cbd146d76db9c3<br>SHA256: bce6165875795f7b3f0962ee2d226b67619b33686f1a91fb240ceb7a3b2d118b</pre></details></small>⬇️ **[ipv4-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-fr.tsv?inline=false)**<br>186.9 MiB (196.0 MB) – 3,650,514 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8d0a91fccb162ef1bfc460d122af7358<br>SHA1: a182bdd9e48443e6d33b082033d1a89752930c1b<br>SHA256: 4f6edbf0539c6262ca5d0e197bb419cfea4afb1c5994b1b0807c8597621831f8</pre></details></small>⬇️ **[ipv4-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ja.tsv?inline=false)**<br>234.6 MiB (246.0 MB) – 3,650,514 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 31e9fe0ff5086bfdef5ae7b1f63a6957<br>SHA1: c55b789bd5104502543cbabe4c40d7248d171af5<br>SHA256: 66bcf3aefe1ed6257bd5c8386b2e2dc11ae794811504bb1d4f626509e0d6dc5e</pre></details></small>⬇️ **[ipv4-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-pt-BR.tsv?inline=false)**<br>184.8 MiB (193.8 MB) – 3,650,514 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 7f5b38e65251ccdb6bf1e67de2f52d16<br>SHA1: 1bf7b23ff934e4776e8ef2771c0fd476ceef07c2<br>SHA256: 84f9082f2bec04f2720e7fe0d2481e4cc78f57778dfb33fa66d7eaa8ff86e73c</pre></details></small>⬇️ **[ipv4-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ru.tsv?inline=false)**<br>233.3 MiB (244.6 MB) – 3,650,514 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: e34e6d959d56e2ac6726053bbebabad6<br>SHA1: 5a03136559c0b8287d031ea5adc2352602952779<br>SHA256: c1173feefd64699baf306d192b34d9896872f957e5b6b08215a9dae7202d7cb0</pre></details></small>⬇️ **[ipv4-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-zh-CN.tsv?inline=false)**<br>199.1 MiB (208.8 MB) – 3,650,514 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 01d0bef8fe3fb6a369f4d9f7d499f309<br>SHA1: ca2d64fb39fab7e662db019d0a28e68105151e91<br>SHA256: 708eca190b318ab170d2e31b4acbec18f26e390c1ce09740fdf8c25e3ca1d20e</pre></details></small> | ⬇️ **[ipv6-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-de.tsv?inline=false)**<br>194.8 MiB (204.2 MB) – 2,054,411 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 1ea22756669b04d57ac805072eb34649<br>SHA1: 3070307f9b5da2e43b38687c22e04d52a79df176<br>SHA256: 20db4e902fdffd072ec3b0e3ebfa16fe726b55d56b5e04fb4b62a252e8ceb0a0</pre></details></small>⬇️ **[ipv6-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-en.tsv?inline=false)**<br>197.8 MiB (207.4 MB) – 2,054,411 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: f69137e5185013652224eb16385d1f87<br>SHA1: bda10e6709f2bf2adc25dc63df34ef7c471542d4<br>SHA256: 20affac6e95fa239cac70a8c4f1d3af6e4ef5fba28530a767d468196e08a72b2</pre></details></small>⬇️ **[ipv6-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-es.tsv?inline=false)**<br>192.3 MiB (201.7 MB) – 2,054,411 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: badce4f4f6ac58ef809eb0e7400c74fa<br>SHA1: 94b3e4b68bf8049c5f2eb798f2724f7bfc061bf2<br>SHA256: b473323c62d769179d30d768129cc89ce5839c5055fdbfd13b2415e4a1c02630</pre></details></small>⬇️ **[ipv6-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-fr.tsv?inline=false)**<br>192.7 MiB (202.1 MB) – 2,054,411 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d143bee42685011a641aac7a2ddc454f<br>SHA1: 006a02e02d2fc4cd7242bbb3613910006f70d8f3<br>SHA256: 064d81aed2c8064d119ced302686b73759894411e98c54bcd3d41e37c008e8c7</pre></details></small>⬇️ **[ipv6-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ja.tsv?inline=false)**<br>212.8 MiB (223.1 MB) – 2,054,411 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 68ee55c49e7d3122f09ae34c18600556<br>SHA1: b6f29bead8d1d8bd110b8700489b630d73dedbe1<br>SHA256: 44cab2d186e13f70fd45ef008c27d723e54a63ff8fb4c34e1b795c01bf74ab68</pre></details></small>⬇️ **[ipv6-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-pt-BR.tsv?inline=false)**<br>192.2 MiB (201.5 MB) – 2,054,411 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: be6fa542c4d70bdfd29fff7d970f2d20<br>SHA1: 74a92920013f18161af6525a711d52c1fa4d4294<br>SHA256: d38bdbffd569ef85a22b9cc77afbbda995269e4cc7d17db0f990f0dc8824eb35</pre></details></small>⬇️ **[ipv6-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ru.tsv?inline=false)**<br>215.6 MiB (226.0 MB) – 2,054,411 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: eaedfb03f350c599972821586df8458d<br>SHA1: 1f9bf561ea2224004cf7d4298264f58ff42fe626<br>SHA256: 764b111d951227257c78a17f7c43f96ce59ca072e24c62c485a622d16dccfc66</pre></details></small>⬇️ **[ipv6-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-zh-CN.tsv?inline=false)**<br>198.7 MiB (208.4 MB) – 2,054,411 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 9f4287b40cef76ff7f6dce28ee4de2a3<br>SHA1: 9385e58f0f6a509bfc10705b250c030b53000ca2<br>SHA256: 88e54321d4e54a6b61f954ea31bc3a893f9c635d539d55e436825835b83d9cb7</pre></details></small> |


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
