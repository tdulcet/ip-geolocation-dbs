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
| [server-country (GeoFeed + Whois + ASN)](#geofeed-whois-asn-database) | 🅭🄍<br>CC0 1.0 | Country | Daily<br>IPv4: 2026-12-10<br>IPv6: 2026-12-10 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv4.tsv?inline=false)**<br>5.859 MiB (6.144 MB) – 293,282 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 27847eff9158e0c1b08a8b00ac2a4b2f<br>SHA1: f164d3474172f34f9c76049f70a3a80dd5bee213<br>SHA256: a5c9a295e1ce2ba3f4941e49bd40639ef5fc5ca575cf91259f4b25aaeb9f813d</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geo-whois-asn-country/ipv6.tsv?inline=false)**<br>18.23 MiB (19.11 MB) – 277,015 rows – 253 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: cd95100348c1a9411a8317789ea7165c<br>SHA1: 2048730cbeadeefd107e4813c28461ff32248edc<br>SHA256: 7eb08058c751a6bca838d0db1d9de7376f1e465967558f4f6bf076a5f003b845</pre></details></small> |
| [iptoasn.com](#iptoasncom-database) | 🄍<br>PDDL v1.0 | Country | Daily<br>IPv4: 2026-11-01<br>IPv6: 2026-11-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv4.tsv?inline=false)**<br>9.186 MiB (9.632 MB) – 459,655 rows – 242 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 84167ee008949c7e879c18eaa6df481d<br>SHA1: e998f760da828517741b8a57f76ceac532d2afea<br>SHA256: 03cc8544ec1d65aa3d43c09d4f8db8b5471fb5a48eb435c2e8626cb2c202790e</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/iptoasn-country/ipv6.tsv?inline=false)**<br>7.883 MiB (8.266 MB) – 119,798 rows – 225 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 93720f717969024f48fd382cad72f274<br>SHA1: 5173d179b24a928fce65b1c5c1194626035a37ab<br>SHA256: 645dfd169109e1cda747277411d71f68ca9d428d01b715756c1925f6ae7473f0</pre></details></small> |
| [IPinfo.io](#ipinfoio-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Daily<br>2026-12-10 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv4.tsv?inline=false)**<br>13.75 MiB (14.42 MB) – 688,562 rows – 249 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 39f84e2082e35615144213ada37a9a4a<br>SHA1: 629b3063350adac357b90a1bae5d285fa21551c5<br>SHA256: 593c1482df18199c50bf66aaddba2b895e1a769b5e0d449328e892d54d4361d7</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ipinfo-country/ipv6.tsv?inline=false)**<br>40.77 MiB (42.75 MB) – 619,541 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8f8ccba660bf6b14708a244735c7fd9a<br>SHA1: e9cafe960f128ea89ad2e94d5f44f9028f31def5<br>SHA256: b02c17091cc9bfdea9cc035ad199a86cca0237cb115b8e64b5a1ef752c3713d2</pre></details></small> |
| [DB-IP Lite](#db-ip-lite-databases) | 🅭🅯<br>CC BY 4.0 | Country | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv4.tsv?inline=false)**<br>7.321 MiB (7.676 MB) – 366,755 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 92b356182b698a247d1cb49c68edba19<br>SHA1: 71c700d343a9e8f65318c0ae2699019426354b6d<br>SHA256: cce27216b6b3221796af584ecd86b51d4a4e7aff1dd29b5e7e7b3284581f4078</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-country/ipv6.tsv?inline=false)**<br>22.67 MiB (23.77 MB) – 344,470 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4b0f148a3d5ba053a2963d79b0378e55<br>SHA1: 4bebfd0f4c6887b47a08f7a4b958936828df13fe<br>SHA256: 308052f71ce1c170495218957c5cb45f07a68680dcf8385b754bad3e4ba2611e</pre></details></small> |
| | | Full Location | Monthly<br>2026-12-01 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv4.tsv?inline=false)**<br>205.3 MiB (215.3 MB) – 3,599,291 rows – 246 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 06a344ec1c0b4903dfac4464bf9e2e00<br>SHA1: 57a7b1c4bcac60524bd360dc1c4e3f47640b3fa5<br>SHA256: f62704828dd555ca944ce6f1c92cd1075001961ddfa7c13cf3a8e3983f49f24c</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/dbip-city/ipv6.tsv?inline=false)**<br>404.0 MiB (423.6 MB) – 3,924,966 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8809c8cef6650fe61c7c589bc25da0bf<br>SHA1: be1210d4f6f1fef36d467ccb7b66640eefba94e9<br>SHA256: 204329cd00bfdae3bdb39b4b23e4986fa986468872a1b9cec81d769b45553507</pre></details></small> |
| [IP2Location LITE](#ip2location-lite-databases) | 🅭🅯🄎<br>CC BY-SA 4.0 | Country | Bimonthly<br>IPv4: 2026-11-30<br>IPv6: 2026-11-30 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv4.tsv?inline=false)**<br>5.685 MiB (5.961 MB) – 284,601 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 28967ef6ec8c0930163f9b2c1878a52f<br>SHA1: 45e6d86129d80f786b10b81774cc9f63e086ea09<br>SHA256: 938205b5889065998f63830add307f6f9cc429868a8b82674b9bc4b69a86b876</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-country/ipv6.tsv?inline=false)**<br>25.90 MiB (27.16 MB) – 393,587 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 001a9453a7d3c1a854f03963f19d2bbf<br>SHA1: e1fe4d9b7c448b4d2fad4905733cdd051bb3df0e<br>SHA256: 9196d5f7ffc433924ba36fc46cc71dc0a681d053f440e978789f3475132df3de</pre></details></small> |
| | | Full Location | Bimonthly<br>IPv4: 2026-11-30<br>IPv6: 2026-11-30 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv4.tsv?inline=false)**<br>168.2 MiB (176.4 MB) – 2,910,743 rows – 245 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 84f3ff9f9a5cd4c03762e0857c4dec7b<br>SHA1: 9cbb35f0a5a4e60309f64d8647a5d2e6d132c1bf<br>SHA256: 0fe10b62d4da24d066b30ba7a1efe540cf17e1e9f28e747746a03e1c1cb54427</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/ip2location-city/ipv6.tsv?inline=false)**<br>321.8 MiB (337.4 MB) – 3,114,501 rows – 248 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: ab675515d73cee5ac5b6320354ef2ac2<br>SHA1: bf9d5f5f8213592387277b871153849644a43612<br>SHA256: 2c61b54a8f9ee4a0d732ee675cbd3956899c24b380e8b3ea15f1742f66d9e5b3</pre></details></small> |
| [GeoLite2](#geolite2-databases) | 🅯🄎<br>GeoLite2 EULA | Country | Weekly<br>IPv4: 2026-12-08<br>IPv6: 2026-12-08 | ⬇️ **[ipv4.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv4.tsv?inline=false)**<br>11.47 MiB (12.02 MB) – 574,160 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: f0a4c97d1630a6960a923a70a436cdd6<br>SHA1: 8d8537dfdedb6f9a5c2231f9ede25f4c941e8194<br>SHA256: eb97f19b39b4514db7acf2ed5921e2c26e9aa9c5ff5a2f1bded8f529d37d05bd</pre></details></small> | ⬇️ **[ipv6.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-country/ipv6.tsv?inline=false)**<br>32.44 MiB (34.02 MB) – 492,984 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 1ea4cd574331c0b4e8f2f35a6256534c<br>SHA1: 732aa090ccb229cdd1146e6e32a2107e6c652d6d<br>SHA256: ca76ed0918219f41f3ddc7ab0e7dd867d5007caa26274d03654d949207701fa7</pre></details></small> |
| | | Full Location | Weekly<br>IPv4: 2026-12-08<br>IPv6: 2026-12-08 | ⬇️ **[ipv4-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-de.tsv?inline=false)**<br>184.3 MiB (193.3 MB) – 3,614,712 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: b4835723afca4e89bf4bf5a8195eb8f5<br>SHA1: 435375d1c766d059a568735c40c1883b102e9c0e<br>SHA256: b984d967f98794b1723b1fd30fe7ecde26e96b363140445b231b24afe9f813cb</pre></details></small>⬇️ **[ipv4-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-en.tsv?inline=false)**<br>192.5 MiB (201.9 MB) – 3,614,712 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: a00243e37bf86192fad4536f6fa6eea6<br>SHA1: 42fefcbb9f0e1e0e547448e9faef19194e32f202<br>SHA256: 20180ab3fb6a1379aeb026253c18f0cbd020fd0d9743d5418b33bd337e87d935</pre></details></small>⬇️ **[ipv4-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-es.tsv?inline=false)**<br>183.5 MiB (192.4 MB) – 3,614,712 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: c02a39b43ea140752e2b2d4069610019<br>SHA1: 20f70ce5e9937e076a889b0595fd5f81801e0385<br>SHA256: dd5f1c9509e50b0b9dedce9b6b9804b699719ef6d18b74b7b55038006f868fde</pre></details></small>⬇️ **[ipv4-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-fr.tsv?inline=false)**<br>184.9 MiB (193.9 MB) – 3,614,712 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8177e55a38b0173df58104db7f9aa536<br>SHA1: 24ea7996c2c4926544012695135bff7639f86606<br>SHA256: 1ea939062a13a79bc74584cf47f0f24c52a931c3e0d38babc783a742c45b0afd</pre></details></small>⬇️ **[ipv4-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ja.tsv?inline=false)**<br>231.9 MiB (243.1 MB) – 3,614,712 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 39e5af9fcb6b3848357c335d027a1aa5<br>SHA1: 8bc033a7c1bb6170a032dbc3c88b5aafb2e616c2<br>SHA256: 53a8eced91db4afd017ef4791d754f12de054b5d0ae4d7027194b054bdee8c83</pre></details></small>⬇️ **[ipv4-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-pt-BR.tsv?inline=false)**<br>182.9 MiB (191.8 MB) – 3,614,712 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 2364bd24e755f8c6a3d4a65c4d31b2a8<br>SHA1: 34b8cb33c732010d1040c1f1b9e4f72816158304<br>SHA256: 2c5b5db5c2f5e2c2c4d31d76085830511d1015e3b88ef17569ca23b9dc8199e2</pre></details></small>⬇️ **[ipv4-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-ru.tsv?inline=false)**<br>230.7 MiB (241.9 MB) – 3,614,712 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 8c8d5fdfc90f941810819da651dbdb27<br>SHA1: 6730b0dd92e1c62adc3f6c5bc380f8fd3eb5cbfd<br>SHA256: e795e20fc4374e2961726d0e6571e8c2440efb938e79ec199c6d6a2b6bdf36f3</pre></details></small>⬇️ **[ipv4-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv4-zh-CN.tsv?inline=false)**<br>196.9 MiB (206.5 MB) – 3,614,712 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 4ece9e1a38ab64143ea6919256b93421<br>SHA1: ae9fbd203408865bd442b89890f255df7fd9dbfd<br>SHA256: 3675925739958acbe997a9950c41d1baec2af5eafbb43e99a487ce42c7e489ca</pre></details></small> | ⬇️ **[ipv6-de.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-de.tsv?inline=false)**<br>195.3 MiB (204.7 MB) – 2,060,984 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: bd579f2377b9008326c56f863fc9118b<br>SHA1: 8ccbf1d17cfa4751905d52c3c3a7a2c8b6735144<br>SHA256: 2390909b0c5fb56efc45ce7bce5c6e7bbe103dc270ee0464864ba2bb94a2554a</pre></details></small>⬇️ **[ipv6-en.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-en.tsv?inline=false)**<br>198.3 MiB (207.9 MB) – 2,060,984 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 98cee7f2072f8aaf36223c94208ed349<br>SHA1: e768c680821ece4e2237ffc51771d7fb3da9e7ea<br>SHA256: 923d1b874d3b0209ef76128f95b88e7c6bfc51eadbbfd357012ec65ffb43713a</pre></details></small>⬇️ **[ipv6-es.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-es.tsv?inline=false)**<br>192.8 MiB (202.1 MB) – 2,060,984 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: b2cfc37cc6e6f02aee11d9c4c6061e3f<br>SHA1: 77a607695bf0a6fa68ab15c4f2d8f34d25156cb2<br>SHA256: a4d01f70c2ec0b0ecd4cf0571355ef271f1e7f836d2d4897a891c09ba8a4b468</pre></details></small>⬇️ **[ipv6-fr.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-fr.tsv?inline=false)**<br>193.2 MiB (202.6 MB) – 2,060,984 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: e13acdfaaa149a092e68d1d8341d8c98<br>SHA1: 8ca3017e4c333f5f85173cafc776ab79e825213d<br>SHA256: 3363977bb6b16554c9c9541dda9ddb8ff931b77f6fbcdd19ebf3ad0f3c5bee57</pre></details></small>⬇️ **[ipv6-ja.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ja.tsv?inline=false)**<br>213.2 MiB (223.5 MB) – 2,060,984 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 1e15f8554a9d3500db7c51bbe7f17132<br>SHA1: fd6f1ae323c684e14bd5ae0e510b2f3c582a7167<br>SHA256: 70dbadc37e9d166bfaedcc5e894cab92fce7add93bc95f070be0132c80a1f78e</pre></details></small>⬇️ **[ipv6-pt-BR.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-pt-BR.tsv?inline=false)**<br>192.6 MiB (202.0 MB) – 2,060,984 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: e0d7c173b5656c65ad05c4fa91ac7773<br>SHA1: 6302bbbd9694ac4e74a6761cbc6d2e21c3b9cb41<br>SHA256: cf8183211387917d7ce5359ed6d02dee54d689e36a2b58f479b32422a941b26d</pre></details></small>⬇️ **[ipv6-ru.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-ru.tsv?inline=false)**<br>216.1 MiB (226.6 MB) – 2,060,984 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 90caad2e3c905755aa0c6f9f391f24db<br>SHA1: 10daec6f6ad85133d3135011717af24a15ba5ad9<br>SHA256: dc4de922ce5fd806db61784d4c5078c55672730a9939d9c475e392c62d6ea8d7</pre></details></small>⬇️ **[ipv6-zh-CN.tsv](https://gitlab.com/tdulcet/ip-geolocation-dbs/-/raw/main/geolite2-city/ipv6-zh-CN.tsv?inline=false)**<br>199.2 MiB (208.8 MB) – 2,060,984 rows – 250 unique countries<br><small><details><summary>Checksums (click to show)</summary><pre>MD5: 144d10974eba994f3f55555ea1d893fb<br>SHA1: 25d14f4dce39ad808a5ca691c6a1279e0335922a<br>SHA256: b1b642284e8423b09e0edbe4c80188c27d31ec5011fa099075a18fc44cce50e6</pre></details></small> |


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
