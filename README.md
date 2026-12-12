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
| [server-country (GeoFeed + Whois + ASN)](#geofeed-whois-asn-database) | 🅭🄍<br>CC0 1.0 | Country | Daily<br>IPv4: 2026-12-11<br>IPv6: 2026-12-11 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false)**<br>5.860 MiB (6.144 MB) – 293,286 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: be59bc78ba0c7e166ef87ca66ad47f8b<br>SHA1: 56cef4b0aa05c73e2c1e123c4b8cb91cab28de3e<br>SHA256: 67188b67350874425198f4897320e86fa7ac03721e83f75fd88850ed15aa69aa</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false)**<br>18.23 MiB (19.12 MB) – 277,095 rows – 253 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 038de32abf25f92e3bc1cf131532fd98<br>SHA1: 8512ed2eb38702b4314952ab9b3cc9e1810ce852<br>SHA256: 18045cd1a7a8375fd371826aa04686f6eb88bb245c3567035b6a6c04082a2f0a</pre></details></small> |
| [iptoasn.com](#iptoasncom-database) | 🄍<br>PDDL v1.0 | Country | Daily<br>IPv4: 2026-11-01<br>IPv6: 2026-11-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false)**<br>9.186 MiB (9.632 MB) – 459,655 rows – 242 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 84167ee008949c7e879c18eaa6df481d<br>SHA1: e998f760da828517741b8a57f76ceac532d2afea<br>SHA256: 03cc8544ec1d65aa3d43c09d4f8db8b5471fb5a48eb435c2e8626cb2c202790e</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false)**<br>7.883 MiB (8.266 MB) – 119,798 rows – 225 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 93720f717969024f48fd382cad72f274<br>SHA1: 5173d179b24a928fce65b1c5c1194626035a37ab<br>SHA256: 645dfd169109e1cda747277411d71f68ca9d428d01b715756c1925f6ae7473f0</pre></details></small> |
| [IPinfo.io](#ipinfoio-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Daily<br>2026-12-11 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false)**<br>13.75 MiB (14.42 MB) – 688,687 rows – 249 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: bf630e84d4b2e4ea1703f7c81be5e383<br>SHA1: b958d6842eefb2f6084c12c2786eb395d4b7d9f5<br>SHA256: a2d97f337d398e4e14e502a0d65482d7c5c09a1b52393ea1135544f9d955067c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false)**<br>40.78 MiB (42.76 MB) – 619,689 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 598f0027839176bd8a2393cbdce191cb<br>SHA1: 82c471ccd65ace80e8084f9bd1a8d02c4b30c749<br>SHA256: ff34ebc427b76350b37ab3c4c1d4fa079d65b2d66678f76b22b907bf11aac64b</pre></details></small> |
| [DB-IP Lite](#db-ip-lite-databases) | 🅭🅯<br>CC BY 4.0 | Country | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false)**<br>7.321 MiB (7.676 MB) – 366,755 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 92b356182b698a247d1cb49c68edba19<br>SHA1: 71c700d343a9e8f65318c0ae2699019426354b6d<br>SHA256: cce27216b6b3221796af584ecd86b51d4a4e7aff1dd29b5e7e7b3284581f4078</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false)**<br>22.67 MiB (23.77 MB) – 344,470 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4b0f148a3d5ba053a2963d79b0378e55<br>SHA1: 4bebfd0f4c6887b47a08f7a4b958936828df13fe<br>SHA256: 308052f71ce1c170495218957c5cb45f07a68680dcf8385b754bad3e4ba2611e</pre></details></small> |
| | | Full Location | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv4.tsv?inline=false)**<br>205.3 MiB (215.3 MB) – 3,599,291 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 06a344ec1c0b4903dfac4464bf9e2e00<br>SHA1: 57a7b1c4bcac60524bd360dc1c4e3f47640b3fa5<br>SHA256: f62704828dd555ca944ce6f1c92cd1075001961ddfa7c13cf3a8e3983f49f24c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv6.tsv?inline=false)**<br>404.0 MiB (423.6 MB) – 3,924,966 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8809c8cef6650fe61c7c589bc25da0bf<br>SHA1: be1210d4f6f1fef36d467ccb7b66640eefba94e9<br>SHA256: 204329cd00bfdae3bdb39b4b23e4986fa986468872a1b9cec81d769b45553507</pre></details></small> |
| [IP2Location LITE](#ip2location-lite-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Bimonthly<br>IPv4: 2026-11-30<br>IPv6: 2026-11-30 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false)**<br>5.685 MiB (5.961 MB) – 284,601 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 28967ef6ec8c0930163f9b2c1878a52f<br>SHA1: 45e6d86129d80f786b10b81774cc9f63e086ea09<br>SHA256: 938205b5889065998f63830add307f6f9cc429868a8b82674b9bc4b69a86b876</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false)**<br>25.90 MiB (27.16 MB) – 393,587 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 001a9453a7d3c1a854f03963f19d2bbf<br>SHA1: e1fe4d9b7c448b4d2fad4905733cdd051bb3df0e<br>SHA256: 9196d5f7ffc433924ba36fc46cc71dc0a681d053f440e978789f3475132df3de</pre></details></small> |
| | | Full Location | Bimonthly<br>IPv4: 2026-11-30<br>IPv6: 2026-11-30 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv4.tsv?inline=false)**<br>168.2 MiB (176.4 MB) – 2,910,743 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 84f3ff9f9a5cd4c03762e0857c4dec7b<br>SHA1: 9cbb35f0a5a4e60309f64d8647a5d2e6d132c1bf<br>SHA256: 0fe10b62d4da24d066b30ba7a1efe540cf17e1e9f28e747746a03e1c1cb54427</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv6.tsv?inline=false)**<br>321.8 MiB (337.4 MB) – 3,114,501 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ab675515d73cee5ac5b6320354ef2ac2<br>SHA1: bf9d5f5f8213592387277b871153849644a43612<br>SHA256: 2c61b54a8f9ee4a0d732ee675cbd3956899c24b380e8b3ea15f1742f66d9e5b3</pre></details></small> |
| [GeoLite2](#geolite2-databases) | 🅯🄎<br>GeoLite2 EULA | Country | Weekly<br>IPv4: 2026-12-11<br>IPv6: 2026-12-11 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false)**<br>11.48 MiB (12.04 MB) – 575,008 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 967ffd74a8b6e22e0875fbffbaa05e6d<br>SHA1: 6c9049f085076cdb1c6829bbccb5bc6116e8070b<br>SHA256: 9c9da05c6ed6cf449b5944f98ec8c5fbf0f5d2798e135c912cf54adfa3d03492</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false)**<br>32.40 MiB (33.97 MB) – 492,337 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ccb28332dba309c8235f9dd629bea12a<br>SHA1: 01f0c7577cc3ab8c3af18a599bdb13ffefa1f7f8<br>SHA256: fe08bf30abea2f5f8c73e1309bbf23abafe588b401143882861c4f26d60c6ec6</pre></details></small> |
| | | Full Location | Weekly<br>IPv4: 2026-12-11<br>IPv6: 2026-12-11 | ⬇️ **[ipv4-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-de.tsv?inline=false)**<br>184.3 MiB (193.3 MB) – 3,614,479 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 653218baaa7b180f1f82fc2501d128bf<br>SHA1: 315bb6ebdf6b20b10746f810ea086ce5c6adcf81<br>SHA256: 33ba42307f47c7405b6f2cceb2cd8fa9b7c2d1985efb8d13f95b3aaa2750f2c8</pre></details></small>⬇️ **[ipv4-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-en.tsv?inline=false)**<br>192.5 MiB (201.9 MB) – 3,614,479 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: d9c0b2b6eb6a2b9403f73d238e2fbaab<br>SHA1: d3ab1c163c9b56b5975d70aeec565b894bce6d9a<br>SHA256: 264dd40e7aaf050d35f97817ce7f60fa69c3ec8656bd519d0717963e338a1aa0</pre></details></small>⬇️ **[ipv4-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-es.tsv?inline=false)**<br>183.5 MiB (192.4 MB) – 3,614,479 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: dc04fa4e07259f890c8f114d10794c93<br>SHA1: edf5fe5342317ab6a4b3a8ff9c9a97540521b8e8<br>SHA256: dd7d37633cddf5d31d16c83fd5a568c64b353bac80de423cf72e9725ef116d63</pre></details></small>⬇️ **[ipv4-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-fr.tsv?inline=false)**<br>184.9 MiB (193.9 MB) – 3,614,479 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 07e98d40500a5094cb4c8d0bc3a6aff5<br>SHA1: 7efbbace5aac068968bfa6123bc864bffc76ef19<br>SHA256: e6cd7e28b7d3a7c713321244c2ddd76f3170accfd00377f874d30aa1ccd1d2bf</pre></details></small>⬇️ **[ipv4-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ja.tsv?inline=false)**<br>231.8 MiB (243.1 MB) – 3,614,479 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 407a3b497ff35f2a435ff273aabd5788<br>SHA1: 6d594d86e597f1f0fbdf021e9c654abb8833d47b<br>SHA256: 6804d5f2ac9a287fd15b1ca382a3b294cfd3d91803ddcc182a08e261f7f468f1</pre></details></small>⬇️ **[ipv4-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-pt-BR.tsv?inline=false)**<br>182.9 MiB (191.7 MB) – 3,614,479 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 459bedd765cc5d1a559bbc1a6e8d5d69<br>SHA1: fcd4e118640172eb01fed4c9c8db59a2be9ad241<br>SHA256: dab8fa060068656cb7106b62cb5fca7c8195110cc861f27bd5a76457f961070a</pre></details></small>⬇️ **[ipv4-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ru.tsv?inline=false)**<br>230.6 MiB (241.8 MB) – 3,614,479 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: be6ecf333ced54fd18712061002a293b<br>SHA1: c906cbf765606a809d4ecbc353951676576b90d1<br>SHA256: c1308acfd03951516ebb0df7db5a8c402240b4aa3c2e571023c08408e40b339a</pre></details></small>⬇️ **[ipv4-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-zh-CN.tsv?inline=false)**<br>196.9 MiB (206.5 MB) – 3,614,479 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 69c1f5e3747f421c70f77d5b597d8558<br>SHA1: 1de9128839b51b1d697a12eba57c32608dde6456<br>SHA256: b909432698565d514777bc89420ea9db62c8b329b905759d8071c5b64e7e2e25</pre></details></small> | ⬇️ **[ipv6-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-de.tsv?inline=false)**<br>195.4 MiB (204.9 MB) – 2,062,220 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8e90cf838fcd96d83f1c660b355eff65<br>SHA1: 148e48a62a2ca9c36161a6715d93341da39991c5<br>SHA256: baace7915cdfee3c6e03f463d4002b33565006a768889dba3b9c26252a87d414</pre></details></small>⬇️ **[ipv6-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-en.tsv?inline=false)**<br>198.4 MiB (208.0 MB) – 2,062,220 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 7de3eb62bdf91908628a78a7500d1117<br>SHA1: 7abb98b9a8163ba8f086a608d4d4d19baa72835b<br>SHA256: f3410efa0caf0b933213903f7d8ac5d06818835dfccf254e7f7aa7b8a206b389</pre></details></small>⬇️ **[ipv6-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-es.tsv?inline=false)**<br>192.9 MiB (202.2 MB) – 2,062,220 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 98647f9976748ae325d633e468c3ea4e<br>SHA1: 618f8d0dfd0e9f0b240088c8aef30977d3e7c467<br>SHA256: cfdc0c9ca39385d0f1b79f7e766b7be6aca5de770d9a0db6618cbd81f9ba27e0</pre></details></small>⬇️ **[ipv6-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-fr.tsv?inline=false)**<br>193.4 MiB (202.8 MB) – 2,062,220 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 14cbd5475e2fbb0fbf3bf9e81e94a2b8<br>SHA1: 55bef25eed2153f9ae37413efc115d4641492051<br>SHA256: 82729dc7d5a78b7dfb4be88977aecf71a3b193efa62bd622c2a737bbacf8000a</pre></details></small>⬇️ **[ipv6-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ja.tsv?inline=false)**<br>213.3 MiB (223.7 MB) – 2,062,220 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: e549a358df86a2c6ea51bbfe2be2c7eb<br>SHA1: 966bf9db211c00eae016fe35967158403f414cb7<br>SHA256: b41b8c03db6a13f659013ca7d215628d96a4f1e8a5d042f112b49b4de66e2cc4</pre></details></small>⬇️ **[ipv6-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-pt-BR.tsv?inline=false)**<br>192.8 MiB (202.1 MB) – 2,062,220 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 5c323494c4290060c2ebc7a31c4a99f3<br>SHA1: dd8964a088e580ae445a6e53fe301bb1267fdef0<br>SHA256: 881429ad98e81881f20171ade3377851c2d7fcd92b5cc53e9d1bb5d73d1f29e1</pre></details></small>⬇️ **[ipv6-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ru.tsv?inline=false)**<br>216.2 MiB (226.7 MB) – 2,062,220 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 592f8db4c59ce515df90d43534c33e92<br>SHA1: a93cdebc491492ee763e330f1648505fb0823709<br>SHA256: 65c41097034bc8ff38e847e04a953ff320f24c730732eec5fd5740cb1f36304a</pre></details></small>⬇️ **[ipv6-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-zh-CN.tsv?inline=false)**<br>199.3 MiB (209.0 MB) – 2,062,220 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 2821ca958ec3ef7eb421810ebdd3b0f3<br>SHA1: 24ddedb480024906c8f30f396da3a1aecf0876bc<br>SHA256: e0633436f7d4db389136724b91129d353da72623df23df66ab664e4acdd1ef51</pre></details></small> |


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
