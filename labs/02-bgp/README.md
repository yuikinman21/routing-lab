# 02-bgp

## 目的
BGPの経路選択の挙動を知る

## 構成
3つの AS（AS64501・AS64502・AS64503）に、ルータを1台ずつ置く。3台を三角形につなぎ、隣どうしで eBGP を張る。各 AS は自分の LAN（192.168.X.0/24）を1つずつ BGP で広告する。r1 から AS64503 の LAN へは、「直接（AS64503）」と「AS64502 経由（AS64502 → AS64503）」の2つの道がある。

```mermaid
graph TD
  subgraph AS64501
    r1["r1<br/>lo 10.255.255.1"]
    lan1(["192.168.1.0/24"])
  end
  subgraph AS64502
    r2["r2<br/>lo 10.255.255.2"]
    lan2(["192.168.2.0/24"])
  end
  subgraph AS64503
    r3["r3<br/>lo 10.255.255.3"]
    lan3(["192.168.3.0/24"])
  end
  lan1 ---|"lan 192.168.1.1/24"| r1
  lan2 ---|"lan 192.168.2.1/24"| r2
  lan3 ---|"lan 192.168.3.1/24"| r3
  r1 ---|"eth1 10.0.12.1 ── 10.0.12.2 eth1<br/>eBGP"| r2
  r1 ---|"eth2 10.0.13.1 ── 10.0.13.3 eth1<br/>eBGP"| r3
  r2 ---|"eth2 10.0.23.2 ── 10.0.23.3 eth2<br/>eBGP"| r3
```

インターフェースの番号は、01-ospf と同じく、接続相手のルータ番号が小さい順に eth1、eth2 とした。

| ノード | AS | インターフェース | アドレス | 接続先 |
|---|---|---|---|---|
| r1 | 64501 | lo | 10.255.255.1/32 | （ルータID） |
| r1 | 64501 | lan（ダミー） | 192.168.1.1/24 | AS64501 の LAN（広告する） |
| r1 | 64501 | eth1 | 10.0.12.1/24 | r2（AS64502） |
| r1 | 64501 | eth2 | 10.0.13.1/24 | r3（AS64503） |
| r2 | 64502 | lo | 10.255.255.2/32 | （ルータID） |
| r2 | 64502 | lan（ダミー） | 192.168.2.1/24 | AS64502 の LAN（広告する） |
| r2 | 64502 | eth1 | 10.0.12.2/24 | r1（AS64501） |
| r2 | 64502 | eth2 | 10.0.23.2/24 | r3（AS64503） |
| r3 | 64503 | lo | 10.255.255.3/32 | （ルータID） |
| r3 | 64503 | lan（ダミー） | 192.168.3.1/24 | AS64503 の LAN（広告する） |
| r3 | 64503 | eth1 | 10.0.13.3/24 | r1（AS64501） |
| r3 | 64503 | eth2 | 10.0.23.3/24 | r2（AS64502） |

BGP の隣（ネイバー）の一覧：

| ルータ | 相手のアドレス | 相手の AS |
|---|---|---|
| r1 | 10.0.12.2 | 64502 |
| r1 | 10.0.13.3 | 64503 |
| r2 | 10.0.12.1 | 64501 |
| r2 | 10.0.23.3 | 64503 |
| r3 | 10.0.13.1 | 64501 |
| r3 | 10.0.23.2 | 64502 |

- BGP のセッションは、直接つながったリンクのアドレスどうしで張る（eBGP）。
- lo（ループバック）のアドレスを、BGP のルータIDに使う。ループバック自体は広告しない。
- AS 番号は、ドキュメント用の範囲（64496〜64511）から選んだ。

## 予想
1. 経路の選び方
   2つあり、そのうち直接繋がれている経路を選択する。
2. ループ防止
   自分自身の広告を検知すると破棄する
3. リンクを切ったとき
   OSPFと異なり、全体でLSAを持っておらず、再度広告を発信し、経路を構築し直すため、すぐには切り替わらないとおもう。
4. パケット
   生存確認を行なっているとおもう
5. OSPFとの比較
   BGPはコストを見ないため、選ぶと思う

## 手順
ターミナルを最大3つ使う（T1〜T3）。

```
# 1. 起動とセッションの確認
cd labs/02-bgp
sudo clab deploy -t bgp.clab.yml
docker exec clab-bgp-r1 vtysh -c "show bgp summary"

# 2. BGP の表・経路表・疎通（予想1・5）
docker exec clab-bgp-r1 vtysh -c "show bgp ipv4 unicast"
docker exec clab-bgp-r1 vtysh -c "show ip route bgp"
docker exec clab-bgp-r1 ping -c 3 -I 192.168.1.1 192.168.3.1
docker exec clab-bgp-r1 traceroute -s 192.168.1.1 192.168.3.1

# 3. セッションの張り直しをキャプチャ（予想2・4）
T1: sudo ip netns exec clab-bgp-r1 tcpdump -ni any tcp port 179 -w captures/02-bgp_20261203_session.pcap
T2: docker exec clab-bgp-r1 vtysh -c "clear bgp *"
（90秒待って Ctrl+C）

# 4. r1–r3 を切る・戻す（予想3）
T1: docker exec -it clab-bgp-r1 ping -I 192.168.1.1 192.168.3.1
T3: sudo ip netns exec clab-bgp-r2 tcpdump -ni any tcp port 179 -w captures/02-bgp_20261203_linkdown.pcap
T2: docker exec clab-bgp-r1 ip link set eth2 down
T2: docker exec clab-bgp-r1 vtysh -c "show bgp ipv4 unicast 192.168.3.0/24"
T2: docker exec clab-bgp-r1 traceroute -s 192.168.1.1 192.168.3.1
T2: docker exec clab-bgp-r1 ip link set eth2 up
T2: docker exec clab-bgp-r1 vtysh -c "show bgp summary"
T2: docker exec clab-bgp-r1 vtysh -c "show bgp ipv4 unicast 192.168.3.0/24"
T2: docker exec clab-bgp-r1 traceroute -s 192.168.1.1 192.168.3.1

# 5. r3 の LAN を消して WITHDRAW を見る
T3: sudo ip netns exec clab-bgp-r1 tcpdump -ni any tcp port 179 -w captures/02-bgp_20261203_withdraw.pcap
T2: docker exec clab-bgp-r3 ip link set lan down
T2: docker exec clab-bgp-r1 vtysh -c "show bgp ipv4 unicast"
T2: docker exec clab-bgp-r3 ip link set lan up
T2: docker exec clab-bgp-r1 vtysh -c "show bgp ipv4 unicast"
```

## 観察

### 1. セッション（r1）
```
Neighbor        V    AS   MsgRcvd MsgSent  Up/Down  State/PfxRcd  PfxSnt
10.0.12.2       4 64502         8       9 00:02:32             2       3
10.0.13.3       4 64503         8      10 00:02:32             2       3
```
- 2台ともセッションが張れた（State/PfxRcd が数字）。受け取りは2つずつ、送りは3つずつ。

### 2. BGP の表と経路表（r1）
```
     Network          Next Hop   Metric Weight Path
 *>  192.168.1.0/24   0.0.0.0         0  32768 i
 *>  192.168.2.0/24   10.0.12.2       0      0 64502 i
 *                    10.0.13.3              0 64503 64502 i
 *>  192.168.3.0/24   10.0.13.3       0      0 64503 i
 *                    10.0.12.2              0 64502 64503 i
```
- 192.168.3.0/24 には候補が2つあり、AS_PATH が短い `64503` が best（`>`）。選ばれなかった候補も表に残っている。
- 経路表には `B>* 192.168.3.0/24 [20/0] via 10.0.13.3, eth2` として入った（20 は eBGP の管理距離）。
- ping：3/3 受信、ttl=64。traceroute：1行のみ（r1 → r3 の直結）。

### 3. セッションの張り直し（captures/02-bgp_20261203_session.pcap、r1 の全インターフェース）
| 時刻 | やり取り | 中身 |
|---|---|---|
| 08:31:11.226 | r1 → r2・r3：NOTIFICATION | `Cease`。続けて TCP を閉じた |
| 08:31:13.238 | r2・r3 → r1：TCP 接続（SYN / SYN-ACK / ACK） | 相手から r1 の 179番ポートへ接続 |
| 08:31:13.238 | 双方：OPEN | 例：`Version 4, my AS 64502, Holdtime 180s, ID 10.255.255.2` |
| 08:31:13.239 | 双方：KEEPALIVE | OPEN の受け入れ |
| 08:31:14.34〜14.49 | 双方：UPDATE | 下の表 |
| 08:32:13.240 | 双方：KEEPALIVE | 前の KEEPALIVE からちょうど60秒後 |

r1 が受け取った UPDATE：
| 送り手 | プレフィックス | AS Path | Next Hop |
|---|---|---|---|
| r2 | 192.168.2.0/24 | 64502 | 10.0.12.2 |
| r2 | 192.168.3.0/24 | 64502 64503 | 10.0.12.2 |
| r3 | 192.168.2.0/24 | 64503 64502 | 10.0.13.3 |
| r3 | 192.168.3.0/24 | 64503 | 10.0.13.3 |
| r2 | **192.168.1.0/24（r1 自身の LAN）** | **64502 64501** | 10.0.12.2 |
| r3 | **192.168.1.0/24（r1 自身の LAN）** | **64503 64501** | 10.0.13.3 |

- r1 自身の LAN が、AS_PATH に 64501 を含んだ形で戻ってきた。BGP の表には載っていない（1. の PfxRcd が 2 なのもこのため）。
- r1 は r2・r3 にそれぞれ3つ送った（192.168.1.0/24 は `64501`、ほかは `64501 64502`・`64501 64503`）。
- 中身のない UPDATE（length 23）が区切りとして送られた（End-of-RIB）。
- BGP のパケットの IP の TTL は 1。

### 4. r1–r3 を切る・戻す
ping：209 送信、209 受信、0% loss。

| 時刻 | 操作 | ping | r1 の 192.168.3.0/24 |
|---|---|---|---|
| 08:46:43 | ping 開始 | seq 0〜33：ttl=64 | best `64503`（直結） |
| 08:47:17 | r1 eth2 down | seq 34〜：**ttl=63**、落ちたパケットなし | 候補は `64502 64503` の1つだけ（Last update 08:31:14 のまま）。traceroute の1行目 10.0.12.2 |
| 08:48:23 | r1 eth2 up | | |
| 08:48:25 | （r3 とのセッションが戻る。08:49:55 時点で Up/Down 00:01:31） | seq 102〜：**ttl=64** | best `64503`、理由 `best (AS Path)`、Last update 08:48:25。traceroute は1行のみ |

r2 で見た UPDATE（captures/02-bgp_20261203_linkdown.pcap）：
| 時刻 | 送り手 | プレフィックス | AS Path |
|---|---|---|---|
| 08:47:17.20 | r3 | 192.168.1.0/24 | 64503 64502 64501（以前は 64503 64501） |
| 08:47:17.20 | r1 | 192.168.3.0/24 | 64501 64502 64503（以前は 64501 64503） |
| 08:48:25.13 | r1 | 192.168.3.0/24 | 64501 64503 |
| 08:48:25.14 | r3 | 192.168.1.0/24 | 64503 64501 |
- このとき WITHDRAW は送られなかった。KEEPALIVE は各セッションで60秒ごと。

### 5. r3 の LAN を消す（captures/02-bgp_20261203_withdraw.pcap、r1 の全インターフェース）
| 時刻 | 向き | UPDATE の中身 |
|---|---|---|
| 08:53:40.317 | r3 → r1 | **Withdrawn routes: 192.168.3.0/24** |
| 08:53:40.369 | r1 → r2 | 192.168.3.0/24、AS Path 64501 64502 64503 |
| 08:53:40.369 | r2 → r1 | 192.168.3.0/24、AS Path 64502 64501 64503 |
| 08:53:40.369 | r1 → r3 | 192.168.3.0/24、AS Path 64501 64502 64503 |
| 08:53:40.420 | r1 → r2・r3、r2 → r1 | **Withdrawn routes: 192.168.3.0/24** |
| 08:53:59.709 | r3 → r1 | 192.168.3.0/24、AS Path 64503（lan を up にした後） |
| 08:53:59.764 | r2 → r1 | 192.168.3.0/24、AS Path 64502 64503 |
| 08:53:59.764 | r1 → r2・r3 | 192.168.3.0/24、AS Path 64501 64503 |

- lan を down にした後、r1 の BGP の表から 192.168.3.0/24 が2つの候補ごと消えた（`Displayed 2 routes and 3 total paths`）。
- r3 の取り消しから全員の取り消しまでの間（約0.1秒）に、r1 と r2 がお互いを経由する道を伝え合った（path hunting）。
- lan を up にすると、元の2候補に戻った（`Displayed 3 routes and 5 total paths`）。

## 予想とのずれ
1. 経路の選び方
   →予想があっていた。PATHが短い方が選択されていた。
2. ループ防止
   →自分自身に届いた広告を次に渡していないことを確認できた。
3. リンクを切ったとき
   OSPF同様すぐに切り替わりpingが飛ぶことはなかった。
4. パケット
   60秒ごとに生存確認を行なっていた。
5. OSPFとの比較
   コストは見ていないということは確認できた。
## 考察
BGPがコストを見ていないという点で、何が利点なのかよくわからないと感じた。