# はじめに

* 本稿ではAmazon FreeRTOSのテストを実行するために必要な情報をまとめます。
* 以降説明では「ですます調」でなくなります。

# メモを書いている人
* Signed-off-by: SheltyDog <hiroki.ishiguro.fv@renesas.com>

# リファレンス
* RXマイコンのAmazon FreeRTOS のCertificationは[v0.1.6](https://github.com/renesas-rx/amazon-freertos/releases/tag/v0.1.6)で取得
* この環境でテストが全件OKになる方法をまず示す
* RX65N RSK (2MB) のEtherを用いてテストを通している

# ハードウェア環境
## 準備するもの
1. RX65N RSK (2MB) + 電源ACアダプタ
1. インターネット接続可能なルータ
1. PC (go言語が実行可能であること、RX MCUsの開発環境一式が入っていること(e2 studio/CC-RX))
1. Ethernet HUB
1. LANケーブル × 3本
## 接続方法
```
RX65N RSK (2MB) ---+---Ethernet HUB---インターネット接続可能なルータ
                   |
PC-----------------+

RX65N RSK (2MB)とPCは別途以下2接続が成されていること。
・RX65N RSK (2MB)のE1/E2 Liteコネクタ---E1/E2 Liteエミュレータ---PC(USB)
・RX65N RSK (2MB)のG1CUSBコネクタ---PC(USB)
また、RX65N RSK (2MB)は別途ACアダプタで給電されていること。
```

# 手順
1. RXマイコンのAmazon FreeRTOS[v0.1.6](https://github.com/renesas-rx/amazon-freertos/releases/tag/v0.1.6)をダウンロード
1. \amazon-freertos-0.1.6\tests\renesas\rx65n-rsk\ccrx-e2studio をe2 studio でインポート
1. ビルドエラー無しを確認
1. RX65N RSK (2MB) にプログラムダウンロード
1. RX65N RSK (2MB) のG1CUSB端子とPCを繋ぎ、PCでCOMポートを開きターミナルソフト起動
    * ボーレート: 115200 bps
    * データ: 8bit
    * パリティ: none
    * ストップ: 1bit
    * フロー制御: none
    * 改行コード: CRLF
1. e2 studioのデバッガで実行状態にして、少しテストが動くことを確認(この時点では全部は動かない)
```
0 0 [Tmr Svc] data flash(main) hash check...
1 5 [Tmr Svc] OK
2 5 [Tmr Svc] data flash(mirror) hash check...
3 10 [Tmr Svc] OK
4 10 [IP-task] prvIPTask started
5 90 [Tmr Svc] Write code signing certificate...
6 90 [Tmr Svc] Key provisioning done...
7 8249 [IP-task] prvInitialiseDHCP: start after 250 ticks
8 8249 [IP-task] vDHCPProcess: discover
9 13509 [IP-task] vDHCPProcess: discover
10 13509 [IP-task] vDHCPProcess: timeout 10000 ticks
11 14017 [IP-task] vDHCPProcess: offer c0a80204ip
12 14017 [IP-task] vDHCPProcess: reply c0a80204ip
13 14022 [IP-task] vDHCPProcess: offer c0a80204ip
14 14022 [IP-task] vDHCPProcess: acked c0a80204ip
15 14022 [IP-task] IP Address: 192.168.2.4
16 14022 [IP-task] Subnet Mask: 255.255.255.0
17 14022 [IP-task] Gateway Address: 192.168.2.1
18 14022 [IP-task] DNS Server Address: 192.168.2.1
---------STARTING TESTS---------
TEST(Full_TCP, AFQP_SOCKETS_CloseInvalidParams) PASS
19 15800 [RunTests_task] FreeRTOS_connect: 40164 to 22da19c5ip:8883
20 15800 [RunTests_task] Socket 40164 -> 22da19c5ip:8883 State eCLOSED->eCONNECT_SYN
```
1. aiueo

