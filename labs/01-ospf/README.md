# 01-ospf

## 目的
OSPFがどのような流れで動作するのか？

## 構成
4台を四角形（r1–r2–r3–r4）につなぎ、対角線（r1–r3）を1本足す。r1 から r3 へは「r2 経由」「r4 経由」「対角線」の3つの道がある。リンクのコストに差をつけて、最短の道が1つに決まるようにした。r1 と r3 には、00-static と同じくダミーの LAN を付ける。

```mermaid
graph TD
  lan1(["192.168.1.0/24"]) ---|"lan 192.168.1.1/24"| r1["r1<br/>lo 10.255.255.1"]
  r1 ---|"eth1 10.0.12.1 ── 10.0.12.2 eth1<br/>cost 10"| r2["r2<br/>lo 10.255.255.2"]
  r1 ---|"eth2 10.0.13.1 ── 10.0.13.3 eth1<br/>cost 25（対角線）"| r3["r3<br/>lo 10.255.255.3"]
  r1 ---|"eth3 10.0.14.1 ── 10.0.14.4 eth1<br/>cost 20"| r4["r4<br/>lo 10.255.255.4"]
  r2 ---|"eth2 10.0.23.2 ── 10.0.23.3 eth2<br/>cost 10"| r3
  r4 ---|"eth2 10.0.34.4 ── 10.0.34.3 eth3<br/>cost 10"| r3
  r3 ---|"lan 192.168.3.1/24"| lan3(["192.168.3.0/24"])
```

インターフェースの番号は、接続相手のルータ番号が小さい順に eth1、eth2、eth3 とした。

| ノード | インターフェース | アドレス | 接続先 | コスト |
|---|---|---|---|---|
| r1 | lo | 10.255.255.1/32 | （ルータID） | — |
| r1 | lan（ダミー） | 192.168.1.1/24 | r1 の LAN | — |
| r1 | eth1 | 10.0.12.1/24 | r2 | 10 |
| r1 | eth2 | 10.0.13.1/24 | r3（対角線） | 25 |
| r1 | eth3 | 10.0.14.1/24 | r4 | 20 |
| r2 | lo | 10.255.255.2/32 | （ルータID） | — |
| r2 | eth1 | 10.0.12.2/24 | r1 | 10 |
| r2 | eth2 | 10.0.23.2/24 | r3 | 10 |
| r3 | lo | 10.255.255.3/32 | （ルータID） | — |
| r3 | lan（ダミー） | 192.168.3.1/24 | r3 の LAN | — |
| r3 | eth1 | 10.0.13.3/24 | r1（対角線） | 25 |
| r3 | eth2 | 10.0.23.3/24 | r2 | 10 |
| r3 | eth3 | 10.0.34.3/24 | r4 | 10 |
| r4 | lo | 10.255.255.4/32 | （ルータID） | — |
| r4 | eth1 | 10.0.14.4/24 | r1 | 20 |
| r4 | eth2 | 10.0.34.4/24 | r3 | 10 |

- lo（ループバック）のアドレスを、OSPF のルータIDに使う。
- コストはリンクの両端で同じ値にする。

## 予想
1. 経路の数→入らない。2本は手で入れる必要がある。  
2. 最短の道→r1→r2→r3が総cost20で最小  
3. リンクを切った時→次にcostが少ない対角線(r1→r3)となる。それも切ったときはr1→r4→r3となる。
4. 2秒程度
5. 一定時間経過後に元に戻るとおもう。
6. TTLが切れるごとにやり取りをしている


## 手順
ターミナルを2つ使う（T1・T2）。

```
# 1. 起動と隣接の確認
cd labs/01-ospf
sudo clab deploy -t ospf.clab.yml
docker exec clab-ospf-r1 vtysh -c "show ip ospf neighbor"

# 2. 経路表と疎通（予想1・2）
docker exec clab-ospf-r1 vtysh -c "show ip route"
docker exec clab-ospf-r1 ip route
docker exec clab-ospf-r1 ping -c 3 -I 192.168.1.1 192.168.3.1
docker exec clab-ospf-r1 traceroute -s 192.168.1.1 192.168.3.1
docker exec clab-ospf-r1 vtysh -c "show ip ospf database router 10.255.255.3"

# 3. リンクを1本ずつ切る・戻す（予想3〜5）
T1: docker exec -it clab-ospf-r1 ping -I 192.168.1.1 192.168.3.1
T2: docker exec clab-ospf-r1 ip link set eth1 down        # r1–r2 を切る
T2: docker exec clab-ospf-r1 ip link set eth2 down        # 対角線 r1–r3 も切る
T2: docker exec clab-ospf-r1 ip link set eth1 up          # r1–r2 を戻す
T2: docker exec clab-ospf-r1 ip link set eth2 up          # 対角線を戻す
（各操作の後に `vtysh -c "show ip route 192.168.3.0/24"` と traceroute で道を確認）

# 4. 隣接ができるまでのキャプチャ（予想6）
T1: sudo ip netns exec clab-ospf-r1 tcpdump -ni eth1 -w captures/01-ospf_20261203_adjacency.pcap
T2: docker exec clab-ospf-r1 ip link set eth1 down
T2: docker exec clab-ospf-r1 ip link set eth1 up          # 約15秒後
（up の後 30秒ほど待って Ctrl+C）
tcpdump -nr captures/01-ospf_20261203_adjacency.pcap -v ip proto 89
```

## 観察

### 1. 隣接関係（r1）
```
Neighbor ID     Pri State    Up Time   Dead Time Address    Interface
10.255.255.2      1 Full/-   14.879s   35.121s   10.0.12.2  eth1:10.0.12.1
10.255.255.3      1 Full/-   4.878s    35.165s   10.0.13.3  eth2:10.0.13.1
10.255.255.4      1 Full/-   14.879s   35.121s   10.0.14.4  eth3:10.0.14.1
```
- 隣の3台とも `Full`。`Full/-` の `-` は DR/BDR の役割なし（point-to-point）。

### 2. 経路表（r1）
手で入れた経路は0本。OSPF で覚えた経路（`O`）の抜粋：
```
O>* 10.0.23.0/24 [110/20] via 10.0.12.2, eth1
O>* 10.0.34.0/24 [110/30] via 10.0.12.2, eth1
  *                       via 10.0.14.4, eth3
O>* 10.255.255.2/32 [110/10] via 10.0.12.2, eth1
O>* 10.255.255.3/32 [110/20] via 10.0.12.2, eth1
O>* 10.255.255.4/32 [110/20] via 10.0.14.4, eth3
O   192.168.1.0/24 [110/10] is directly connected, lan
O>* 192.168.3.0/24 [110/30] via 10.0.12.2, eth1
```
- 192.168.3.0/24 は合計コスト **30**、次は r2（10.0.12.2）。r3 のループバック（10.255.255.3/32）は同じ道で **20**。
- 10.0.34.0/24 は r2 経由・r4 経由がともに 30 で、**2つの次の相手が同時に入った**（ECMP）。
- カーネル側（`ip route`）では `proto ospf metric 20` と表示された（どの OSPF 経路も metric 20）。

### 3. 疎通と道筋
```
$ docker exec clab-ospf-r1 ping -c 3 -I 192.168.1.1 192.168.3.1
3 packets transmitted, 3 packets received, 0% packet loss   （ttl=63）

$ docker exec clab-ospf-r1 traceroute -s 192.168.1.1 192.168.3.1
 1  10.0.12.2 (10.0.12.2)
 2  192.168.3.1 (192.168.3.1)
```

### 4. r3 の Router LSA（r1 のデータベースの中）
`Advertising Router: 10.255.255.3`、`LS Seq Number: 8000000a`、`Number of Links: 8`。
| 種類 | 中身 | Metric |
|---|---|---|
| Stub Network | 10.255.255.3/32（ループバック） | 0 |
| Stub Network | 192.168.3.0/24（LAN） | 10 |
| another Router (point-to-point) | 10.255.255.1（r1） | 25 |
| Stub Network | 10.0.13.0/24 | 25 |
| another Router (point-to-point) | 10.255.255.2（r2） | 10 |
| Stub Network | 10.0.23.0/24 | 10 |
| another Router (point-to-point) | 10.255.255.4（r4） | 10 |
| Stub Network | 10.0.34.0/24 | 10 |
- r3 の lan には `ip ospf cost` を設定していないが、Metric 10 で広告されていた。192.168.3.0/24 の 30 は、10（r1–r2）＋10（r2–r3）＋10（r3 の lan）。

### 5. リンクを切る・戻す
1回目の ping（r1–r2 を切る）：54 送信、54 受信、0% loss。

| 時刻 | 操作 | ping | 192.168.3.0/24 の経路 | traceroute の1行目 |
|---|---|---|---|---|
| 06:54:59 | ping 開始 | seq 0〜15：ttl=63 | metric 30 via r2 | 10.0.12.2（r2） |
| 06:55:14 | r1 eth1（r1–r2）down | seq 16〜：**ttl=64**。返事が途切れず | **metric 35 via 10.0.13.3（対角線）**、`Last update 00:00:04 ago`（06:55:19 時点） | 1行のみ（192.168.3.1） |

2回目の ping（対角線を切る → r1–r2 を戻す）：87 送信、86 受信、1% loss。

| 時刻 | 操作 | ping | 192.168.3.0/24 の経路 | traceroute の1行目 |
|---|---|---|---|---|
| 06:56:34 | ping 開始 | seq 0〜8：ttl=64 | metric 35 via 対角線 | — |
| 06:56:43 | r1 eth2（対角線）down | seq 9〜：**ttl=63**。返事が途切れず | **metric 40 via 10.0.14.4（r4）** | 10.0.14.4（r4） |
| 06:57:26 | r1 eth1（r1–r2）up | | 06:57:35 時点で**まだ metric 40 via r4**（`Last update 00:00:52 ago`） | — |
| 06:57:36 ごろ | （r2 と Full。06:57:43 時点で Up Time 7.057s） | **seq 62 のみ返事なし** | | |
| 06:57:50 | | | | **10.0.12.2（r2）**。手を出さずに戻った |
| 06:57:55 | r1 eth2（対角線）up | | | |

- 切ったときは、どちらも ping が1つも落ちずに切り替わった（ping の間隔は1秒）。
- 戻したときは、up から r2 との `Full` まで約10秒かかり、その間は r4 経由のままだった。
- r2 経由と r4 経由はどちらも ttl=63 で、TTL では区別できない（traceroute で区別した）。

### 6. 隣接ができるまでのパケット（captures/01-ospf_20261203_adjacency.pcap、r1 の eth1）
| 時刻 | パケット | 中身 |
|---|---|---|
| 07:02:26.97 | Hello（r1・r2） | Neighbor List に相手のルータIDあり |
| 07:02:42.72 | Hello（r1・r2） | eth1 を up にした直後。**Neighbor List が空**（44バイト） |
| 07:02:52.72 | Hello（r1・r2） | ちょうど10秒後。**Neighbor List に相手のルータIDあり**（48バイト） |
| 07:02:52.72 | DB Description ×5 | 最初は2台とも `Master` を名乗り、ルータIDの大きい r2 が Master、r1 は r2 の Sequence（0x129da2e9）に合わせた。r1 の DBD には4台分の Router LSA の見出し（作者と seq）だけが載っている |
| 07:02:52.72 | LS Update ×2 | r1 の Router LSA が seq 0x80000015 → **0x80000016**、r2 の Router LSA が 0x8000000d → **0x8000000e** に上がって送られた。r1 の新しい LSA に r2 とのつながり（metric 10）が戻っている |
| 07:02:53.72 | LS Acknowledge ×2 | それぞれの新しい LSA への受け取りの返事 |
| 07:03:02.72〜 | Hello | 以降 10.00秒ごと |

Hello の中身：
```
10.0.12.1 > 224.0.0.5: OSPFv2, Hello, length 48   （IP の ttl 1、proto OSPF (89)）
  Router-ID 10.255.255.1, Backbone Area
  Hello Timer 10s, Dead Timer 40s, Mask 255.255.255.0, Priority 1
  Neighbor List: 10.255.255.2
```
- OSPF 以外に、ARP、IGMPv3（224.0.0.5 への参加）、ICMPv6（IPv6 の自動処理）が流れていた。

## 予想とのずれ
1. 経路の数→手で入れた経路は0本で、全ての経路が自動で入った
2. 最短の道→r1→r2→r3はあっていたが、最後にLANに出るところで10のコストがかかるため、結果は30であった 
3. リンクを切った時→予想通り自動的に切り替わった
4. リンクを切ったときはpingがきれなかったが、リンクを戻してから元の道に戻るまで10秒ほどかかった
5. 予想通りだった。
6. Hello が10秒ごとに送られていた。Hello には Dead Timer 40秒という設定値が載っていた。

## 考察
OSPFによって自動的に経路が選択され、また、経路が途切れた場合も自動的に別の経路に切り替わることが確認できた。ただ、途切れたときはすでにLSAが構築されているために瞬時に切り替わったが、再度繋ぎ直したときはHelloの間隔分少し時間がかかることがわかった。