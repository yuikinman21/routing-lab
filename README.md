# routing-lab

セキュリティ・キャンプ2027コネクト ネットワーククラスの応募課題（BGP／OSPF などの経路交換プロトコルの動作イメージ）のために作った検証環境です。containerlab と FRRouting で、静的経路 → OSPF → BGP → 経路ハイジャックと順に組み、観察した結果を記録しています。

現在は、キャンプ（2027年3月）に向けた学習の記録にも使っています。進捗は [PROGRESS.md](PROGRESS.md) にあります。

## ラボ

| ラボ | 内容 |
|---|---|
| [labs/00-hello](labs/00-hello/) | FRR 2台を直結して疎通を確認する |
| [labs/00-static](labs/00-static/) | 3台を静的経路でつなぎ、リンク断で通信が途絶えることを確かめる |
| [labs/01-ospf](labs/01-ospf/) | 4台の OSPF。隣接・LSDB・経路表、リンク断からの切り替わり |
| [labs/02-bgp](labs/02-bgp/) | 3 AS の eBGP。AS_PATH による経路選択、ループ防止、WITHDRAW |
| [labs/03-hijack](labs/03-hijack/) | 経路ハイジャック（同じ /24 と、より細かい /25）と prefix-list による防御 |

各ラボの README は「目的 / 構成 / 予想 / 手順 / 観察 / 予想とのずれ / 考察」の順に書いています。パケットキャプチャは [captures/](captures/)、日々の作業記録は [notes/](notes/) にあります。

## 実行環境

- macOS（arm64）＋ Docker Desktop
- containerlab 0.60.0（VS Code の Dev Containers で `.devcontainer/devcontainer.json` を開いて使う）
- FRRouting `quay.io/frrouting/frr:10.4.4`

```bash
cd labs/01-ospf
sudo clab deploy -t ospf.clab.yml
sudo clab destroy -t ospf.clab.yml --cleanup
```

アドレスと AS 番号は、プライベートアドレス（10.0.0.0/8、192.168.0.0/16）とドキュメント用の範囲（203.0.113.0/24、AS64496–64511）だけを使っています。
