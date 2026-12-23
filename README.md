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
| [server-country (GeoFeed + Whois + ASN)](#geofeed-whois-asn-database) | 🅭🄍<br>CC0 1.0 | Country | Daily<br>IPv4: 2026-12-23<br>IPv6: 2026-12-23 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false)**<br>5.904 MiB (6.191 MB) – 295,514 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 074da45b5976b15d883cbcfd7a30cf32<br>SHA1: 32eea11f841bb182405f705c481529f8bed8ba45<br>SHA256: e8dd58fda9db9fc7cb2453ecf372af0992906d83eb26411141661e90ab371338</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false)**<br>18.42 MiB (19.32 MB) – 279,943 rows – 253 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 2b4dab0084820ee0b24b7d2a2e2faad1<br>SHA1: 86615f6e1edd5a263f62dfd4b6e7e5d9c4a48981<br>SHA256: b3d21b0364ad29e1d9fb64528f685aada71abd1d6d8b195191b297bac2f33902</pre></details></small> |
| [iptoasn.com](#iptoasncom-database) | 🄍<br>PDDL v1.0 | Country | Daily<br>IPv4: 2026-11-01<br>IPv6: 2026-11-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false)**<br>9.186 MiB (9.632 MB) – 459,655 rows – 242 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 84167ee008949c7e879c18eaa6df481d<br>SHA1: e998f760da828517741b8a57f76ceac532d2afea<br>SHA256: 03cc8544ec1d65aa3d43c09d4f8db8b5471fb5a48eb435c2e8626cb2c202790e</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false)**<br>7.883 MiB (8.266 MB) – 119,798 rows – 225 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 93720f717969024f48fd382cad72f274<br>SHA1: 5173d179b24a928fce65b1c5c1194626035a37ab<br>SHA256: 645dfd169109e1cda747277411d71f68ca9d428d01b715756c1925f6ae7473f0</pre></details></small> |
| [IPinfo.io](#ipinfoio-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Daily<br>2026-12-23 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false)**<br>13.85 MiB (14.52 MB) – 693,332 rows – 249 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 2ef6603d0e950860f59163a5ad8f72ca<br>SHA1: d730fe8738d79037dc125c88ab71faa574e27205<br>SHA256: f2a3796e827ea484e6132f791fcd12a4371823e55f0a4a2278014177464023d8</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false)**<br>57.63 MiB (60.42 MB) – 875,720 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 5e2ad2fe613c243312ea30d868e25eae<br>SHA1: 86aa92df6f591a3bdced9ee38759f7fedd1fac4c<br>SHA256: fd1649b640faaa8aa51cc964e88f76dabcb7904fdef33778640c54c58dc4e91b</pre></details></small> |
| [DB-IP Lite](#db-ip-lite-databases) | 🅭🅯<br>CC BY 4.0 | Country | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false)**<br>7.321 MiB (7.676 MB) – 366,755 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 92b356182b698a247d1cb49c68edba19<br>SHA1: 71c700d343a9e8f65318c0ae2699019426354b6d<br>SHA256: cce27216b6b3221796af584ecd86b51d4a4e7aff1dd29b5e7e7b3284581f4078</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false)**<br>22.67 MiB (23.77 MB) – 344,470 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4b0f148a3d5ba053a2963d79b0378e55<br>SHA1: 4bebfd0f4c6887b47a08f7a4b958936828df13fe<br>SHA256: 308052f71ce1c170495218957c5cb45f07a68680dcf8385b754bad3e4ba2611e</pre></details></small> |
| | | Full Location | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv4.tsv?inline=false)**<br>205.3 MiB (215.3 MB) – 3,599,291 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 06a344ec1c0b4903dfac4464bf9e2e00<br>SHA1: 57a7b1c4bcac60524bd360dc1c4e3f47640b3fa5<br>SHA256: f62704828dd555ca944ce6f1c92cd1075001961ddfa7c13cf3a8e3983f49f24c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv6.tsv?inline=false)**<br>404.0 MiB (423.6 MB) – 3,924,966 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8809c8cef6650fe61c7c589bc25da0bf<br>SHA1: be1210d4f6f1fef36d467ccb7b66640eefba94e9<br>SHA256: 204329cd00bfdae3bdb39b4b23e4986fa986468872a1b9cec81d769b45553507</pre></details></small> |
| [IP2Location LITE](#ip2location-lite-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Bimonthly<br>IPv4: 2026-12-14<br>IPv6: 2026-12-14 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false)**<br>5.825 MiB (6.108 MB) – 291,638 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c546add3604640f38002697c5ea44cb4<br>SHA1: 79f116bf886b8898f53b4ceb2a7a3583a872d976<br>SHA256: ba5b8988deebda515a4b9ceb99cc7ca83b409e152a31d53337543260ca4ebe5c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false)**<br>26.04 MiB (27.30 MB) – 395,648 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 1008511f161b09b5482a9036d3950619<br>SHA1: d9ed40a78d48fe3a6c02b9a048ff835706a8605c<br>SHA256: 71d51c85e3772d99c6267b76d9b2a883b030239392db5ca203130a1633fc04e8</pre></details></small> |
| | | Full Location | Bimonthly<br>IPv4: 2026-12-14<br>IPv6: 2026-12-14 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv4.tsv?inline=false)**<br>168.8 MiB (177.0 MB) – 2,918,714 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4dadfda234856d72cbc91d7904c8e605<br>SHA1: d34a7d9e4fa62841fac75900b51133052414777d<br>SHA256: 659eed38284a97724e51c10ac4fe6f7fd1802e0882ade6982b89d87c247cc685</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv6.tsv?inline=false)**<br>325.2 MiB (341.0 MB) – 3,148,813 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4fe0fdf604cbab81cc5e6fab3a5a13e3<br>SHA1: 2e444ce9b76992bed184f8d89aba0907994423ce<br>SHA256: 102f797879364ce75b6bd437951b66e6d2399bad2b9bc2ca41cd01d29a66aeae</pre></details></small> |
| [GeoLite2](#geolite2-databases) | 🅯🄎<br>GeoLite2 EULA | Country | Weekly<br>IPv4: 2026-12-22<br>IPv6: 2026-12-22 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false)**<br>11.57 MiB (12.13 MB) – 579,420 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d4477428cebf7e7d32a5353c3300faed<br>SHA1: c8e9f278c85787b57c9953e48cb16b735ab335d3<br>SHA256: b971bee1ddf6502258f64a68e586d0aaa11c3186782f7b02358090802cea5ee0</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false)**<br>32.94 MiB (34.54 MB) – 500,583 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d2b222c0ab7272341d1ff04984bac12c<br>SHA1: a431c13f116e60a9fb59682e6c10a0d1d105b9d0<br>SHA256: 1a811a5ef3fe611db54127ed0e7c33ac84c73131fd58fdbef7e15fe2d9ad08dd</pre></details></small> |
| | | Full Location | Weekly<br>IPv4: 2026-12-22<br>IPv6: 2026-12-22 | ⬇️ **[ipv4-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-de.tsv?inline=false)**<br>184.0 MiB (193.0 MB) – 3,606,410 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 172b91de198279472fc5b5e93907eb40<br>SHA1: 18cadf53252b206eef48fcbf10c794489cac5dff<br>SHA256: 1b9e9d2a710f4f279944a9b7bcbddf2931e5eae1310bd1b6b07fc05fb0311f2f</pre></details></small>⬇️ **[ipv4-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-en.tsv?inline=false)**<br>192.1 MiB (201.4 MB) – 3,606,410 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 6d5b8f9b22635cfad94b0f04b79f0693<br>SHA1: cd2e21b32da7eeed2ebbe8e86738466172b1b682<br>SHA256: b149e1ff02530d1cc3a1925661cabfc1cf1341d5367ee3bfd305463dc1788c28</pre></details></small>⬇️ **[ipv4-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-es.tsv?inline=false)**<br>183.1 MiB (192.0 MB) – 3,606,410 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 62839b29781d4fc21c6cbc45dd0d6e05<br>SHA1: 3f081c7a3aff31ecb606d7e3bca69462bbcc7f10<br>SHA256: f769f3c1790aed9e3d0618f49b827d4b88b86419744f914f7f32be625c9909fd</pre></details></small>⬇️ **[ipv4-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-fr.tsv?inline=false)**<br>184.6 MiB (193.5 MB) – 3,606,410 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 012280caa2863aa99bcd345737a1b2dd<br>SHA1: 9cb0cf2ab37df3a601da70041bb884b94ce84922<br>SHA256: 2fa0f696b4cdd2ad26ccaf5ac5d0b10c3bfc6404194fb9630a3d2acecda77496</pre></details></small>⬇️ **[ipv4-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ja.tsv?inline=false)**<br>231.4 MiB (242.7 MB) – 3,606,410 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 30fe87dd82a757120ac5c8b4bf44e076<br>SHA1: dc04d2e9fe2ef19be276ca461f4f8fa7d4c1c166<br>SHA256: 647f92e532b7f9b68bb2e60a8141d4cec5bbd23544f4582fb7cea3d59c9de02a</pre></details></small>⬇️ **[ipv4-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-pt-BR.tsv?inline=false)**<br>182.5 MiB (191.3 MB) – 3,606,410 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 23491abe73ac8970e7f19b8654da8871<br>SHA1: e1c9505df40360e34b70367d8d640e22e3bac28e<br>SHA256: 919ef2ec036161eb673f60788679b2e7d2f5928cb48831bbde3a79dd5fc71eb6</pre></details></small>⬇️ **[ipv4-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ru.tsv?inline=false)**<br>230.2 MiB (241.4 MB) – 3,606,410 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 06fa43c10eefb7637566b05b10734e13<br>SHA1: ae2ecff672c6588d12ecbbdd6c88b92397151d99<br>SHA256: 033564f71c371e09915b053f8a56819b0b784d6253eff163ef283711fa1cd5d5</pre></details></small>⬇️ **[ipv4-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-zh-CN.tsv?inline=false)**<br>196.5 MiB (206.0 MB) – 3,606,410 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 90df1b8f9e6c3e3c36f2119306d7a4c7<br>SHA1: 3b24d6e217ec7182d2d8ecc6bb06485f3a36de9d<br>SHA256: cfb8e8f49dae2011c38099cfd5920de5a399aba27a2a5e08b298dd087b620429</pre></details></small> | ⬇️ **[ipv6-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-de.tsv?inline=false)**<br>194.8 MiB (204.3 MB) – 2,056,806 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4164dd0a635310135be11c71b25310c1<br>SHA1: cd812bbe92eab4d0753c2d66fc9e79b2bebeda2a<br>SHA256: 27ea06b83bc03d0793c304f84f0b9aa78cf8296aa2238e7b14fb3ac6c73e612f</pre></details></small>⬇️ **[ipv6-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-en.tsv?inline=false)**<br>197.8 MiB (207.5 MB) – 2,056,806 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 9478ee43511fdb79cce79e5e03f41b1d<br>SHA1: d679c39ceb5c8e12fad4f5c893a5a6227e0028bf<br>SHA256: 29b78976c804cbea2a3c0c43cdf8e78a4a9babd50cdf99f2951e0f35a0cba4b8</pre></details></small>⬇️ **[ipv6-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-es.tsv?inline=false)**<br>192.3 MiB (201.7 MB) – 2,056,806 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 69598308e45fac106d30c526260c20f7<br>SHA1: 7f8028743ab067294e76cb1e60ea265badbe8386<br>SHA256: 031d13b92ae5b74523be86ed1ab547bda32e29598774ce9b7fd3862f886aafbd</pre></details></small>⬇️ **[ipv6-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-fr.tsv?inline=false)**<br>192.8 MiB (202.2 MB) – 2,056,806 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 223fb1bf234a37201d8a35a2c67d3b4c<br>SHA1: 0bec243330dedee1b3722d644370cabe722dd9b3<br>SHA256: 8acf6583da4d20ef6a3ac68b93e41e94030ec1e79cee44852f33cc3f6c082857</pre></details></small>⬇️ **[ipv6-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ja.tsv?inline=false)**<br>212.8 MiB (223.1 MB) – 2,056,806 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 777e4e3f8d66a8f53f08c53f9230e7a4<br>SHA1: 4b9383ce338428e9aa1d61ad69e310f5270df503<br>SHA256: 0a2aa9051c1aa2d20d38999b952bba0d913f55729ba9273ce8193e2d3543fe5c</pre></details></small>⬇️ **[ipv6-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-pt-BR.tsv?inline=false)**<br>192.2 MiB (201.6 MB) – 2,056,806 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8c6ce6cf4db25e03621d0136918077e0<br>SHA1: 050c991240b830a02bfbded493eef819057b7e01<br>SHA256: 50c885ec2dcc5bf1456f2d104c15688d73633fb18bdce6593e583ef60bd12044</pre></details></small>⬇️ **[ipv6-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ru.tsv?inline=false)**<br>215.5 MiB (226.0 MB) – 2,056,806 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c26a56de170fcb31d3066a04cea26734<br>SHA1: b281a6bac627ede4305de8b7ad0f35aad30fad71<br>SHA256: 77327e903a9b1881a644d2d45322701cc73801fe3959541294690d0365be5e95</pre></details></small>⬇️ **[ipv6-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-zh-CN.tsv?inline=false)**<br>198.7 MiB (208.4 MB) – 2,056,806 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8430e0f7dba4aa93b96b2f4791c24e42<br>SHA1: cbc2a7ed0dda291e5bbe1ddf40c52ef39ed1953d<br>SHA256: 30f6157b1becb4b4bb0f05ffaa9bdb6bf71389a9e3acec7e2e5f4016b69b2e63</pre></details></small> |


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
