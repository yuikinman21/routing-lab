# 00-static
## 目的
直列で作成した静的ネットワークを構築し、tracerouteを用いて通信経路上の確認を行うことで、ネットワークの通信の様子や切断時の挙動を確認する。

## 構成
| ノード | インターフェース | アドレス | 役割 |
|---|---|---|---|
| r1 | eth1 | 10.0.12.1/24 | r2 へのリンク |
| r1 | lan(ダミー) | 192.168.1.1/24 | r1配下のLANを模す |
| r2 | eth1 | 10.0.12.2/24 | r1へのリンク |
| r2 | eth2 | 10.0.23.2/24 | r3へのリンク |
| r3 | eth1 | 10.0.23.3/24 | r2へのリンク |
| r3 | lan(ダミー) | 192.168.3.1/24 | r3配下のLANを模す |

```mermaid
graph LR
  r1 ---|"eth1 10.0.12.1/24 ── 10.0.12.2/24 eth1"| r2
  r2 ---|"eth2 10.0.23.2/24 ── 10.0.23.3/24 eth1"| r3
  lan1(["192.168.1.0/24"]) ---|"lan 192.168.1.1/24"| r1
  r3 ---|"lan 192.168.3.1/24"| lan3(["192.168.3.0/24"])
```
## 予想
1. 3台をつないでアドレスを付けただけの状態で、r1 の LAN（192.168.1.1）から r3 の LAN（192.168.3.1）へ ping は届くか。届かないなら、どこで、なぜ止まるか
経路情報を持たないため、r1で止まった状態になる。

2. 届くようにするには、どのルータに、どの宛先への静的経路を入れる必要があるか。何本必要か。

r1→r2とr2→r3で2本必要

3. r2 は自分宛てではないパケットを受け取ったとき、それを転送するか。
転送すると思う
4. 経路を入れた後で r2–r3 のリンクを切ったら、何が起きるか。
タイムアウトエラーとなる。

## 手順
1回目（12/1 午前）は記録漏れや操作ミスがあったため、12/1 午後に最初から検証し直した。以下は2回目の手順と結果。ターミナルを2つ使う（T1・T2）。

```
# 0. まっさらな状態から起動
sudo clab destroy -t static.clab.yml --cleanup
sudo clab deploy -t static.clab.yml

# A. 起動直後の状態
docker exec clab-static-r{1,2,3} ip -br addr        # 3台それぞれで実行
docker exec clab-static-r2 sysctl net.ipv4.ip_forward
docker exec clab-static-r1 ping -c 2 10.0.12.2
docker exec clab-static-r2 ping -c 2 10.0.23.3

# B. 経路なしで LAN → LAN（予想1）
T1: sudo ip netns exec clab-static-r1 tcpdump -ni any icmp
T2: docker exec clab-static-r1 ping -c 3 -I 192.168.1.1 192.168.3.1
T2: docker exec clab-static-r1 ip route get 192.168.3.1 from 192.168.1.1

# C. 行きの経路を1本ずつ（予想2・3）
T2: docker exec clab-static-r1 ip route add 192.168.3.0/24 via 10.0.12.2    # C-1
T1: sudo ip netns exec clab-static-r2 tcpdump -ni any icmp
T2: docker exec clab-static-r2 ip route add 192.168.3.0/24 via 10.0.23.3    # C-2
T1: sudo ip netns exec clab-static-r3 tcpdump -ni any icmp

# D. 帰りの経路を1本ずつ
T2: docker exec clab-static-r3 ip route add 192.168.1.0/24 via 10.0.23.2    # D-1
T1: sudo ip netns exec clab-static-r2 tcpdump -ni any icmp
T2: docker exec clab-static-r2 ip route add 192.168.1.0/24 via 10.0.12.1    # D-2
T2: docker exec clab-static-r1 traceroute -s 192.168.1.1 192.168.3.1
docker exec clab-static-r{1,2,3} ip route                                     # D-3

# E. リンクを切る・戻す・入れ直す（予想4）
T1: docker exec -it clab-static-r1 ping -I 192.168.1.1 192.168.3.1          # E-1 打ち続ける
T2: docker exec clab-static-r2 ip link set eth2 down                         # E-2
T2: sudo ip netns exec clab-static-r2 tcpdump -ni any icmp                   # E-3
T2: docker exec clab-static-r2 ip link set eth2 up                           # E-4
T2: docker exec clab-static-r2 ip route add 192.168.3.0/24 via 10.0.23.3    # E-5
（T1 の ping は E-5 の後まで止めずに動かし、最後に Ctrl+C）
```
各 ping は、特に書いていなければ `docker exec clab-static-r1 ping -c 3 -I 192.168.1.1 192.168.3.1`。

## 観察

### A. 起動直後
| 確かめたこと | 結果 |
|---|---|
| アドレス | eth1・eth2・lan はアドレス表どおり。eth は `UP`、lan（ダミー）は `UNKNOWN` |
| r2 の `net.ipv4.ip_forward` | `1` |
| r1 → r2（10.0.12.2） | 2/2 受信、ttl=64 |
| r2 → r3（10.0.23.3） | 2/2 受信、ttl=64 |

### B〜D. 経路を1本ずつ足したときのパケットの動き
| 段階 | 入れた経路（累計） | 見張った場所 | 起きたこと | ping |
|---|---|---|---|---|
| B | なし | r1 | request が **eth0（管理用）から Out** | 100% loss |
| C-1 | r1：192.168.3.0/24 via 10.0.12.2 | r1 / r2 | r1 では request が eth1 から Out。r2 では eth1 In → **eth0 Out** | 100% loss |
| C-2 | ＋ r2：192.168.3.0/24 via 10.0.23.3 | r3 | request が eth1 In。reply を返したが **eth0 Out** | 100% loss |
| D-1 | ＋ r3：192.168.1.0/24 via 10.0.23.2 | r2 | request は eth1 In → eth2 Out。reply は eth2 In → **eth0 Out** | （統計未記録） |
| D-2 | ＋ r2：192.168.1.0/24 via 10.0.12.1 | r2 | reply が eth2 In → **eth1 Out** | 3/3 受信、0% loss、ttl=63 |

- B：`ip route get 192.168.3.1 from 192.168.1.1` → `via 172.20.20.1 dev eth0`（default の行）。エラーメッセージは出ず、100% loss で終わった。
- 打ち間違えた `ip route add 192.168.3.0/24 from 10.0.12.2` は `RTNETLINK answers: No such device` で拒否された（`from` は送信元の条件で、次に渡す相手ではない）。

D-1 と D-2 の r2 のキャプチャ（同じ r2 の reply の出口が eth0 → eth1 に変わった）：
```
15:48:32.962805 eth1  In  IP 192.168.1.1 > 192.168.3.1: ICMP echo request, id 112, seq 0
15:48:32.962831 eth2  Out IP 192.168.1.1 > 192.168.3.1: ICMP echo request, id 112, seq 0
15:48:32.962899 eth2  In  IP 192.168.3.1 > 192.168.1.1: ICMP echo reply, id 112, seq 0
15:48:32.962901 eth0  Out IP 192.168.3.1 > 192.168.1.1: ICMP echo reply, id 112, seq 0     ← D-1
...
16:03:57.888508 eth1  In  IP 192.168.1.1 > 192.168.3.1: ICMP echo request, id 118, seq 0
16:03:57.888532 eth2  Out IP 192.168.1.1 > 192.168.3.1: ICMP echo request, id 118, seq 0
16:03:57.888598 eth2  In  IP 192.168.3.1 > 192.168.1.1: ICMP echo reply, id 118, seq 0
16:03:57.888601 eth1  Out IP 192.168.3.1 > 192.168.1.1: ICMP echo reply, id 118, seq 0     ← D-2
```

### D. traceroute
```
$ docker exec clab-static-r1 traceroute -s 192.168.1.1 192.168.3.1
 1  10.0.12.2 (10.0.12.2)  0.007 ms  0.005 ms  0.003 ms
 2  192.168.3.1 (192.168.3.1)  0.003 ms  0.005 ms  0.004 ms
```
同じ時刻の r2 のキャプチャ：
```
16:04:04.514025 eth1  Out IP 10.0.12.2 > 192.168.1.1: ICMP time exceeded in-transit, length 54
16:04:04.670050 eth1  Out IP 10.0.12.2 > 192.168.1.1: ICMP time exceeded in-transit, length 54
16:04:04.671546 eth1  Out IP 10.0.12.2 > 192.168.1.1: ICMP time exceeded in-transit, length 54
16:04:04.671667 eth2  In  IP 192.168.3.1 > 192.168.1.1: ICMP 192.168.3.1 udp port 33438 unreachable, length 54
16:04:04.704211 eth2  In  IP 192.168.3.1 > 192.168.1.1: ICMP 192.168.3.1 udp port 33439 unreachable, length 54
16:04:04.705162 eth2  In  IP 192.168.3.1 > 192.168.1.1: ICMP 192.168.3.1 udp port 33440 unreachable, length 54
```
- 1行目の 10.0.12.2 は、r2 自身が送った `time exceeded`（送信元は r2 の eth1）。
- 2行目の 192.168.3.1 は、r3 が返した `udp port ... unreachable`。

### D-3. 4本入れた後の経路表
```
r1:
default via 172.20.20.1 dev eth0
10.0.12.0/24 dev eth1 proto kernel scope link src 10.0.12.1
172.20.20.0/24 dev eth0 proto kernel scope link src 172.20.20.4
192.168.1.0/24 dev lan proto kernel scope link src 192.168.1.1
192.168.3.0/24 via 10.0.12.2 dev eth1

r2:
default via 172.20.20.1 dev eth0
10.0.12.0/24 dev eth1 proto kernel scope link src 10.0.12.2
10.0.23.0/24 dev eth2 proto kernel scope link src 10.0.23.2
172.20.20.0/24 dev eth0 proto kernel scope link src 172.20.20.3
192.168.1.0/24 via 10.0.12.1 dev eth1
192.168.3.0/24 via 10.0.23.3 dev eth2

r3:
default via 172.20.20.1 dev eth0
10.0.23.0/24 dev eth1 proto kernel scope link src 10.0.23.3
172.20.20.0/24 dev eth0 proto kernel scope link src 172.20.20.2
192.168.1.0/24 via 10.0.23.2 dev eth1
192.168.3.0/24 dev lan proto kernel scope link src 192.168.3.1
```

### E. リンクを切る・戻す・入れ直す
打ち続けた ping（T1）と操作の対応（seq は1秒ごと。seq=40 が 16:23:39.9 だったことから逆算）：

| 時刻 | 操作 | ping |
|---|---|---|
| 16:22:59 | ping 開始 | seq 0〜16 返事あり |
| 16:23:16 ごろ | r2 で eth2 を down | seq 17 から返事なし。エラー表示なし |
| 16:23:58 ごろ | r2 で eth2 を up | 返事なしのまま |
| 16:24:16 ごろ | r2 に 192.168.3.0/24 via 10.0.23.3 を入れ直す | seq 77 から返事あり |

```
94 packets transmitted, 34 packets received, 63% packet loss
```
（返事あり：seq 0〜16 と 77〜93 の 34個。返事なし：seq 17〜76 の 60個）

down 後の経路表：r2 から直結の 10.0.23.0/24 と静的経路 192.168.3.0/24 が消えた。r3 は消えずに `linkdown` が付いた。
```
r2:
default via 172.20.20.1 dev eth0
10.0.12.0/24 dev eth1 proto kernel scope link src 10.0.12.2
172.20.20.0/24 dev eth0 proto kernel scope link src 172.20.20.3
192.168.1.0/24 via 10.0.12.1 dev eth1

r3:
default via 172.20.20.1 dev eth0
10.0.23.0/24 dev eth1 proto kernel scope link src 10.0.23.3 linkdown
172.20.20.0/24 dev eth0 proto kernel scope link src 172.20.20.2
192.168.1.0/24 via 10.0.23.2 dev eth1 linkdown
192.168.3.0/24 dev lan proto kernel scope link src 192.168.3.1
```
down 中の r2 のキャプチャ（request は管理用の eth0 へ）：
```
16:23:39.914473 eth1  In  IP 192.168.1.1 > 192.168.3.1: ICMP echo request, id 136, seq 40
16:23:39.914499 eth0  Out IP 192.168.1.1 > 192.168.3.1: ICMP echo request, id 136, seq 40
```
up 後の r2 の経路表：直結の 10.0.23.0/24 は戻ったが、**静的経路 192.168.3.0/24 は戻らなかった**。
```
default via 172.20.20.1 dev eth0
10.0.12.0/24 dev eth1 proto kernel scope link src 10.0.12.2
10.0.23.0/24 dev eth2 proto kernel scope link src 10.0.23.2
172.20.20.0/24 dev eth0 proto kernel scope link src 172.20.20.3
192.168.1.0/24 via 10.0.12.1 dev eth1
```
入れ直した後：`3 packets transmitted, 3 packets received, 0% packet loss`。

### 1回目との違い
- 結果はすべて1回目と同じ。違ったのは管理用 eth0 のアドレス（deploy のたびに割り振り直される）だけ。
- 1回目に確かめていなかった D-1（帰りの1本目だけのときの r2）と E-3（down 中の r2）を、2回目で確かめた。

## 予想とのずれ
1. 「届かない」は一致したが止まった場所が異なっていた。実際には、パケットは r1 で止まらず、r1 から管理用ネットワークに送信されたことにより、届かなかった。

2. 予想では2本だったが、実際に必要だったのは 4本（行き2本＋帰り2本）だった

3. ズレはなし

4. 通信が途絶えた点は一致したが、ping はタイムアウトやエラーを表示せず、何も出ない状態で止まった

## 考察
通信が届かない原因は、ただ単に繋がれていないだけでなく、別の領域に届けてしまっているということもあると学べた。そのため、原因を特定しないと、障害時にうまく対応できないと感じた。各AP間には通信経路が2本必要ということは学んだが、自明だったので特に驚きはなかった。