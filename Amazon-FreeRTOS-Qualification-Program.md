# はじめに

* 本稿ではAmazon FreeRTOSのテストを実行するために必要な情報をまとめます。
* 以降説明では「ですます調」でなくなります。

# メモを書いている人
* hiroki.ishiguro.fv@renesas.com

# ハードウェア環境
## 準備するもの
1. RX65N RSK (2MB) + 電源ACアダプタ
1. インターネット接続可能なルータ
1. Windows PC (RX MCUsの開発環境一式が入っていること(e2 studio/CC-RX/Renesas Flash Programmer))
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

# ソフトウェア環境@RX65N RSK (2MB)
* gitでRXマイコン用のAmazon FreeRTOSリポジトリをクローンする: https://github.com/renesas-rx/amazon-freertos
    * 動作確認済みのコミット: xxxxxxxxxxxxxxxxxxxxx

# ソフトウェア環境@Windows PC
* Amazon Web Services の doc サイトから、[Amazon FreeRTOS の以前の IDT バージョン](https://docs.aws.amazon.com/freertos/latest/userguide/idt-prev-versions-afr.html) を入手
    * 動作確認済みのバージョン: DT v1.1 for Amazon FreeRTOS v1.4.7
        * IDT for Amazon FreeRTOS: Windows

* [AWS CLI](https://aws.amazon.com/cli/) を入手しインストール

# 手順
1. aaa
 

