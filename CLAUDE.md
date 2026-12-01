# CLAUDE.md — routing-lab

このリポジトリは、Yuiki が **セキュリティ・キャンプ2027コネクト ネットワーククラス** の応募課題に答えるための検証環境です。containerlab と FRR で静的経路・OSPF・BGP・経路ハイジャックを自分の手で組んで観察し、その記録を答案の材料にします。

## 0. 最重要ルール（必ず守ること）

1. **答案の本文を代筆しない。** 答案は Yuiki が自分の言葉で書く。Claude が手伝うのは、環境構築、トポロジーと設定ファイルの作成、コマンドの説明、観察結果の解釈の手伝い、事実確認まで。文章は Yuiki の初稿に対する言い回しの推敲だけ行う。
2. **大学のインシデントの情報をリポジトリに書かない。** Yuiki は大学の情報基盤課でサイバー攻撃後の復旧作業に関わったが、その構成・時系列・内部のIPやホスト名・判断内容は、コード、README、notes、コミットメッセージのどこにも書かない。答案での扱いは本人が情報基盤課に確認したうえで決める。
3. **リポジトリは提出時まで非公開。** 提出日（12/9）に公開する予定。公開して困るものを入れない。
4. **説明は日本語で、段階を追って丁寧に。** Yuiki は L3（経路制御）を組むのは初めて。Docker で DNS サーバを立てて他のサーバと連携させた経験、Ubuntu を自分で入れた経験はある。Linux の知識は広くはないので、新しいコマンドは「何をするか」「出力のどこを見るか」を添えて説明する。

## 1. 課題と締切

- 課題（問1のみ）：BGP/OSPF等の経路交換プロトコルの動作概要について事前に調査し、動作のイメージを回答する。テキストでの回答とファイル添付のどちらでもよい。
- エントリー：完了済み
- **提出締切：2026年12月9日（水）23:59 JST。** 締切直前はアクセスが集中するので、当日の日中に提出する。
- 提出形式の方針：テキスト欄に要点（1,500〜3,000字程度）、詳細は図入りPDFを添付。ラボのリポジトリへのリンクを付ける。
- クラスの紹介文：小規模なAS（自律システム）の構築・運用を通じて、インターネットの物理・論理的な構造や、インターネット基盤そのものへの攻撃と防御の理解を深めるゼミ。定員4〜5名程度。
- 応募要件の一つ：一般的な Linux のコマンドライン操作と、シリアルコンソール経由での機器操作に習熟していること。

## 2. 答案で示したいこと

| 求められる素質 | 答案で示すもの |
|---|---|
| 他分野からセキュリティへ橋をかける力 | 自分の経験（バックエンド開発、情報基盤課での復旧作業）とネットワークの接点から書き始める |
| インターネットを構造として捉える力 | OSPF と BGP の動作を、自分で描いた図と自分の言葉で説明する |
| 実機を触れる手の速さ | このリポジトリのラボで実際に観察した結果（コマンド出力、pcap）を載せる |
| 考察の過程 | 予想と観察のずれ、分からなかったことを正直に書く |

答案の骨格（Yuiki と合意済みの方向性）：
1. 攻撃で止まった基盤を、臨時の仮想化基盤の上で繋ぎ直した（詳細は書かない）。
2. 理解していたのはサービスや DNS の層までで、その下の L3 の経路制御は分かっていなかったと気づいた。
3. だから静的経路 → OSPF → BGP と自分で組み上げて確かめた。
4. 経路そのものも攻撃されうる。その仕組みと防御をキャンプで学びたい。

答案の構成案：はじめに / OSPFの動作イメージ（図＋観察） / BGPの動作イメージ（図＋観察） / 二つの連携（NEXT_HOPがOSPFで解決される） / セキュリティの視点（ハイジャックの再現と最新動向） / 考察（予想と違ったこと、分からなかったこと） / 付録（実験環境）。

## 3. 実行環境

- ホスト：macOS（チップは未記録。最初に `uname -m` を実行し、`arm64` か `x86_64` かを notes に記録する）
- Docker Desktop：CPU 10、メモリ 8GB、スワップ 1GB に設定済み
- containerlab は **Devcontainer（Docker in Docker）** の中で動かす。設定は `.devcontainer/devcontainer.json`：
  ```json
  { "image": "ghcr.io/srl-labs/containerlab/devcontainer-dind-slim:0.60.0" }
  ```
  - コンテナ内に専用の Docker が立つので、ホストのコンテナとは混ざらない。
  - VS Code の Dev Containers 拡張で「Reopen in Container」して使う。containerlab のコマンドは、この devcontainer のターミナルで実行する。
- ルータのイメージ：`quay.io/frrouting/frr:10.4.4`（マルチアーキテクチャ対応で、M系 Mac でもエミュレーションなしで動く）
- 時間の計測（経路の切り替わり時間など）は仮想環境の誤差を含む。答案では「この環境での実測値」として扱い、絶対値より比較に使う。

## 4. 進捗

- [x] 1. GitHub リポジトリ作成（非公開）
- [x] 2. `.devcontainer/devcontainer.json` を配置
- [ ] 3. Reopen in Container して `clab version` が通るか確認 ← **次はここから**
- [ ] 4. `labs/00-hello`：FRR 2台を直結して ping（トポロジーは下記）
- [ ] 5. `.gitignore` に `clab-*/` を追加し、notes を書いて push

## 5. スケジュール

| 日付 | 内容 | 終わりの目安 |
|---|---|---|
| 12/1（火） | 環境構築、00-hello | `clab deploy` と ping が通る |
| 12/2（水） | 00-static（3台を静的経路でつなぐ）、tcpdump の練習、答案の骨子1ページ。余裕があれば UWB モジュールにターミナル（picocom）からシリアル接続して記録 | 静的経路の限界を README に書けている |
| 12/3（木） | 01-ospf | キャプチャと考察 |
| 12/4（金） | 02-bgp（余力があれば OSPF＋iBGP） | 同上 |
| 12/5（土） | 03-hijack（偽の /24 と /25、prefix-list での防御。RPKI は余力があれば） | 乗っ取り前後の経路表の比較 |
| 12/6（日） | Yuiki が本文の初稿を自分で書く（この日は LLM を使わない） | 初稿 |
| 12/7（月） | 図の清書、PDF化、README 整備。Claude は言い回しの推敲のみ | PDF第1版 |
| 12/8（火） | 読み直し、RFC での事実確認、インシデント記述の確認（本人が情報基盤課に） | 修正版 |
| 12/9（水） | 最終確認、リポジトリ公開、日中に提出 | 提出完了 |

12/5 が重ければ乗っ取りの観察だけで止め、12/6 以降の執筆時間を優先する。

## 6. リポジトリ構成

```
routing-lab/
├── .devcontainer/devcontainer.json
├── labs/
│   ├── 00-hello/      # FRR 2台の疎通確認
│   ├── 00-static/     # 静的経路
│   ├── 01-ospf/
│   ├── 02-bgp/
│   └── 03-hijack/
├── captures/          # pcap（ラボ名_日付_内容.pcap）
└── notes/             # 学習ログ（YYYY-MM-DD.md）
```

- 各ラボは `<name>.clab.yml`、`configs/<node>/`（frr.conf、daemons）、`README.md` を持つ。
- `.gitignore` に `clab-*/`（containerlab が起動時に作る作業フォルダ）を入れる。
- 答案の下書きはこのリポジトリに置かない（別の非公開の場所で管理する）。

### 各ラボの README の型

```
# <ラボ名>
## 目的        何を確かめたいか（問いの形で）
## 構成        トポロジー図（Mermaid）とアドレス表
## 予想        実行する前に、何が起きると思うか
## 手順        実行したコマンド
## 観察        出力・キャプチャの抜粋（事実だけ）
## 予想とのずれ
## 考察        なぜそうなったか、分からなかったこと
```

「予想」は必ず実行前に Yuiki 自身に書いてもらう。答案の「考察の過程」の材料になる。

### notes の型（notes/YYYY-MM-DD.md）

実行環境（チップ、Docker／containerlab のバージョン）、実行したコマンドと出力の抜粋、疑問に思ったこと。

## 7. アドレスと番号の規則

- ルータ間リンク：rX と rY の間は `10.0.XY.0/24`（X<Y）。rX 側が `.X`、rY 側が `.Y`。例：r1–r2 は 10.0.12.1/24 と 10.0.12.2/24。
- ループバック：rX は `10.255.255.X/32`（OSPF のルータID・BGP のルータIDにも使う）。
- 各ルータの配下の LAN を模す場合：`192.168.X.0/24`。
- AS 番号：ドキュメント用の `64496–64511` を使う（例：AS64501〜64505、攻撃者は AS64510）。
- ハイジャック実験の対象プレフィックス：ドキュメント用の `203.0.113.0/24`（/25 も使う）。
- インターフェース：containerlab の慣例で eth1 以降をデータ用に使う（eth0 は管理用）。

## 8. 各ラボの仕様

### 00-hello（作成済みの内容を配置する）

```yaml
name: hello
topology:
  nodes:
    r1:
      kind: linux
      image: quay.io/frrouting/frr:10.4.4
      exec:
        - ip addr add 10.0.12.1/24 dev eth1
    r2:
      kind: linux
      image: quay.io/frrouting/frr:10.4.4
      exec:
        - ip addr add 10.0.12.2/24 dev eth1
  links:
    - endpoints: ["r1:eth1", "r2:eth1"]
```

確認：`sudo clab deploy -t hello.clab.yml` → `docker exec -it clab-hello-r1 ping -c 3 10.0.12.2` → `ip route` と `vtysh -c "show ip route"` を見比べる → `sudo clab destroy -t hello.clab.yml --cleanup`。

### 00-static
- r1–r2–r3 の直列。r1 と r3 にそれぞれ LAN（192.168.1.0/24、192.168.3.0/24）を模したアドレス。
- 静的経路を手で入れて、r1 の LAN から r3 の LAN へ通す。`traceroute` で道筋を確認。
- リンクを1本切って、通信が途絶えることを確認する（＝動的経路制御が必要な理由）。
- 学ぶこと：`ip addr` / `ip link` / `ip route`、ip_forward、tcpdump。

### 01-ospf
- 4台（四角形＋対角1本程度。コストに差をつけて、最短路が一意に決まるようにする）。
- 観察：隣接状態（`show ip ospf neighbor`）、LSDB（`show ip ospf database`）、Hello／DBD／LSU のキャプチャ、経路表。
- リンク断から経路が切り替わるまでの時間を測る。Hello／Dead タイマを変えて比較してもよい。

### 02-bgp
- 3 AS（例：AS64501–AS64502–AS64503、余力があれば三角形にして迂回路を作る）を eBGP で接続。
- 観察：OPEN／KEEPALIVE／UPDATE のキャプチャ、`show bgp ipv4 unicast` での AS_PATH の伸び方、ループ防止、リンク断時の WITHDRAW。
- 余力：AS 内に OSPF＋iBGP を組み、NEXT_HOP が OSPF で解決される様子を見る。

### 03-hijack
- 正規の持ち主（AS64501）が 203.0.113.0/24 を広告している状態で、攻撃者（AS64510）が同じ /24 を広告した場合と、/25 を広告した場合で、乗っ取られる範囲がどう違うかを比べる。
- 防御：prefix-list／route-map で受け入れを制限する。
- 余力：RPKI ROV（FRR の rpki 機能＋検証サーバ）。first-AS 検査（FRR は `bgp enforce-first-as` が既定で有効）。

### FRR の設定についての注意
- FRR の公式イメージは、`/etc/frr/daemons` で起動するデーモンを決める。OSPF・BGP を使うラボでは `ospfd=yes` / `bgpd=yes` にした daemons ファイルと `frr.conf` を、トポロジーの `binds` で各ノードにマウントする。
- 設定は `vtysh` から確認する（`show running-config`）。

### パケットキャプチャ
- コンテナ内に tcpdump がない場合は、containerlab が作る network namespace 経由で取る（例：`ip netns exec clab-<lab>-r1 tcpdump -i eth1 -w ...`）。どちらの方法が使えるかを最初に確認して notes に書く。
- pcap はホスト（Mac）側にコピーして Wireshark で開く。

## 9. 関連する背景知識（答案の6章「セキュリティの視点」用）

調査済みの論点（2026年11月時点）。答案に書く前に一次情報で確認すること。
- RPKI の ROV は起点AS（AS_PATH の右端）とプレフィックス長しか検証しない。起点を偽装されると Valid になる。
- 2026年8月28〜30日：Hetzner 上の Softaculous のアドレス（162.55.80.0/24）が約33時間ハイジャックされ、Virtualizor の偽アップデートが配られた。起点に本物の Hetzner の AS 番号が置かれ、ROA が /24 まで許していたため RPKI Valid だった。
- 2026年6月：Cloudflare の測定で、Tier 1 ネットワークの約半数が first-AS 検査をしていなかった。
- ASPA（経路の上流関係の検証）は IETF でまだドラフト段階。登録ネットワークは増えているが、検証できる範囲はまだ小さい。
- 2026年4月：FRRouting の OSPF 実装の脆弱性 CVE-2026-28532（細工した Opaque LSA でエリア内のルータを停止できる、10.5.3 で修正）。リンクステート型の「全員に配る」性質が攻撃の増幅になる例。
- 主な情報源：Kentik のブログ（Softaculous 事件）、IPinfo のブログ（RPKI の普及状況）、Cloudflare のブログ（first-AS）、IETF の draft-ietf-sidrops-aspa-verification、NVD（CVE-2026-28532）。

## 10. 参考

- containerlab on macOS：https://containerlab.dev/macos/
- 応募ページ：https://www.ipa.go.jp/jinzai/security-camp/connect/network.html
- 公開されている過去の通過者の回答（他クラス）の傾向：です・ます調が主流（分析的な部分はだ・である調も可）、見出しと番号付き手順で整理、末尾に参考文献、自分の経験との接続、手を動かした検証、原案→改善の過程、分からないことの明示。文量そのものは合否を決めない。
