# ACCURACY — OpenIPGeo 2027.01.02

> 自动生成 / Generated automatically. 基于 RIPE Atlas 的误差基准测试会在第 3 阶段加入，这里先给覆盖率。
> The RIPE Atlas error benchmark arrives in phase 3; this file currently reports coverage only.

「有城市」只表示记录里写了城市，不代表一定准确。
"With city" only means the record names a city; it says nothing about correctness.

## 中国 IPv6 覆盖率 / China IPv6 coverage

分母 / Denominator: APNIC 分配给 CN 的地址空间 / space delegated to CN = 6.37G /48

| 指标 / Metric | 占比 / Share |
|---|---|
| 数据库里有记录 / has a record | 100.00% |
| 国家为 CN / country is CN | 99.98% |
| CN：有城市 / with city | 99.73% |
| CN：只有省 / subdivision only | 0.25% |
| CN：只有国家 / country only | 0.00% |
| CN：位置来自 DB-IP / located by DB-IP | 99.73% |
| CN：位置来自省公司 ASN 层 / located by provincial ASN layer | 0.25% |
| CN：位置来自人工修正 / located by overrides | 0.00% |
| ASN 层与 DB-IP 省份一致（保留 DB-IP）/ ASN layer agrees with DB-IP | 0.45% |
| ASN 层纠正了 DB-IP 的省份（DB-IP 给的是北京）/ ASN layer corrected the province (DB-IP said Beijing) | 0.25% |
| ASN 层补上了缺失的省份 / ASN layer filled a missing province | 0.00% |
| DB-IP 给了别的省，保留 DB-IP / DB-IP names another province, kept | 0.00% |

这部分地址在库里的国家分布 / Countries of this space in the database: CN 99.98%, HK 0.01%, US 0.00%, JP 0.00%, AU 0.00%

## 中国 IPv4 覆盖率 / China IPv4 coverage

分母 / Denominator: APNIC 分配给 CN 的地址空间 / space delegated to CN = 342.94M addresses

| 指标 / Metric | 占比 / Share |
|---|---|
| 数据库里有记录 / has a record | 100.00% |
| 国家为 CN / country is CN | 99.31% |
| CN：有城市 / with city | 98.29% |
| CN：只有省 / subdivision only | 1.02% |
| CN：只有国家 / country only | 0.00% |
| CN：位置来自 DB-IP / located by DB-IP | 98.29% |
| CN：位置来自省公司 ASN 层 / located by provincial ASN layer | 1.02% |
| CN：位置来自人工修正 / located by overrides | 0.00% |
| ASN 层与 DB-IP 省份一致（保留 DB-IP）/ ASN layer agrees with DB-IP | 14.66% |
| ASN 层纠正了 DB-IP 的省份（DB-IP 给的是北京）/ ASN layer corrected the province (DB-IP said Beijing) | 1.02% |
| ASN 层补上了缺失的省份 / ASN layer filled a missing province | 0.00% |
| DB-IP 给了别的省，保留 DB-IP / DB-IP names another province, kept | 0.28% |

这部分地址在库里的国家分布 / Countries of this space in the database: CN 99.31%, DE 0.18%, HK 0.13%, SG 0.12%, US 0.10%

## 全库各层占比 / Layer shares of the whole database

### IPv4

总量 / Total: 3.70G addresses, 3682796 ranges

| 指标 / Metric | 占比 / Share |
|---|---|
| source = bgp-asn | 0.10% |
| source = dbip | 99.88% |
| source = geofeed | 0.00% |
| source = whois | 0.02% |
| 有 ASN / with ASN | 84.67% |
| 任播 / anycast | 0.05% |
| CDN | 0.40% |
| cloud = aws | 2.76% |
| cloud = azure | 1.77% |
| cloud = gcp | 0.52% |
| cloud = oracle | 0.13% |

### IPv6

总量 / Total: 35180.04G /48, 3773309 ranges

| 指标 / Metric | 占比 / Share |
|---|---|
| source = bgp-asn | 0.00% |
| source = dbip | 100.00% |
| source = geofeed | 0.00% |
| source = whois | 0.00% |
| 有 ASN / with ASN | 0.03% |
| 任播 / anycast | 0.00% |
| CDN | 0.00% |
| cloud = aws | 0.00% |
| cloud = azure | 0.00% |
| cloud = gcp | 0.00% |

## 地区层 / Regional layer

依据从强到弱：运营商自己发布的 geofeed、只服务一个地区的网络的 ASN（中国的省公司、俄罗斯的地区运营商）、RIPE 数据库对象里写明的地名（目前只用于俄罗斯）。DB-IP 给出运营商总部所在地（北京 / 莫斯科）或没有给地区时改成依据给的地区；DB-IP 给了别的地区就保留 DB-IP。从不改国家。
Evidence, strongest first: the operator's own geofeed, an ASN that serves a single region (Chinese provincial networks, Russian regional operators), a place name in the RIPE Database object (Russia only for now). Where DB-IP puts the space at the carriers' headquarters (Beijing / Moscow) or in no region, the region is replaced; where DB-IP names another region, DB-IP is kept. Countries never change.

| 地址族 / Family | 国家 / Country | 依据 / Evidence | 一致 / agree | 纠正 / corrected | 补上 / filled | 保留 DB-IP / kept |
|---|---|---|---|---|---|---|
| IPv4 | CN | ASN | 50.28M | 3.49M | 256 | 954.62K |
| IPv4 | RU | ASN | 3.30M | 153.69K | 0 | 776.49K |
| IPv4 | RU | geofeed | 3.43M | 21.24K | 0 | 644.95K |
| IPv4 | RU | whois | 7.24M | 830.69K | 0 | 1.48M |
| IPv6 | CN | ASN | 28.77M | 15.71M | 2 | 13 |
| IPv6 | RU | ASN | 2.73M | 525.08K | 0 | 1.45M |
| IPv6 | RU | geofeed | 12.44M | 4.45K | 0 | 1.18M |
| IPv6 | RU | whois | 3.83M | 929.37K | 0 | 74.81K |

单位：IPv4 为地址数，IPv6 为 /48 个数。/ Units: addresses for IPv4, /48s for IPv6.

RIPE 数据库：5751310 个 inetnum / inet6num 对象；RU 192541 个，其中写明地名的 46346 个。
RIPE Database: 5751310 inetnum / inet6num objects; RU: 192541, 46346 of them name a place.

geofeed：引用 474 个，读到 384 个；68530 行里 9533 行定位到地区，87 行只有国家，1645 行在别的国家，57259 行超出引用它的对象（不用）。
Geofeeds: 474 referenced, 384 read; of 68530 entries 9533 name a region, 87 only the country, 1645 another country, 57259 lie outside the object that references them (ignored).

## Lite 版的合并 / Lite aggregation

Lite 版把被切碎的小块合并成一个位置：取覆盖地址最多的那个，精度半径放大到能盖住这个块三分之二的地址。国家或网络类型不同的块、有空洞的块都原样保留。Full 版不做这种合并。
The Lite edition gives each split block the location that covers most of it and widens the accuracy radius until it covers two thirds of the block. Blocks whose parts differ in country or network flags, or that have gaps, are left as they are. The full edition is not aggregated.

| 地址族 / Family | 块大小 / Block | 合并的块 / Merged blocks | 原样保留的碎块 / Split blocks kept | 位置变了的地址 / Addresses moved |
|---|---|---|---|---|
| IPv4 | /24 | 231548 | 14693 | 0.31% |
| IPv6 | /40 | 216176 | 15673 | 0.00% |

## 基准测试 / Benchmark

第 3 阶段加入 / Coming in phase 3.
