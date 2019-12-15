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
 |(*)              |
PC-----------------+
 |(ACアダプタ)
電源

(*)RX65N RSK (2MB)とPCは別途以下2接続が成されていること。
・RX65N RSK (2MB)のE1/E2 Liteコネクタ---E1/E2 Liteエミュレータ---PC(USB)
・RX65N RSK (2MB)のG1CUSBコネクタ---PC(USB)
```

# ソフトウェア環境@RX65N RSK (2MB)
* gitでRXマイコン用のAmazon FreeRTOSリポジトリをクローンする: https://github.com/renesas-rx/amazon-freertos
    * 動作確認済みのコミット: xxxxxxxxxxxxxxxxxxxxx

# ソフトウェア環境@Windows PC
* Amazon Web Services の doc サイトから、[Amazon FreeRTOS の以前の IDT バージョン](https://docs.aws.amazon.com/freertos/latest/userguide/idt-prev-versions-afr.html) を入手
    * 動作確認済みのバージョン: IDT v1.1 for Amazon FreeRTOS v1.4.7
        * IDT for Amazon FreeRTOS: Windows
        * IDT = IoT Device Tester (以下『デバイステスタ』と呼称)

* [AWS CLI](https://aws.amazon.com/cli/) を入手しインストール

# 手順
1. デバイステスタをダウンロードし解凍。解凍後のフォルダをCドライブ直下にコピーする
    * C:\devicetester_afreertos_win
        * このフォルダを「デバイステスタのルートフォルダ」とする
        * もしこのフォルダを変更したい場合は、デバイステスタのファイル群を全文"devicetester_afreertos_win"でgrep検索し、パスを書き換えること
1. gitでRXマイコン用のAmazon FreeRTOSリポジトリをクローンする。クローン後のフォルダをデバイステスタのルートフォルダにコピーする
    * C:\devicetester_afreertos_win\amazon-freertos
1. デバイステスタのコンフィグファイルを変更する
    * C:\devicetester_afreertos_win\configs\config.json

# config.json の例
* "awsRegion" を使用しているリージョンに変更
```
{
  "log": {
    "location": "../logs/"
  },
  "configFiles": {
    "root": "../configs",
    "device": "../configs/device.json"
  },
  "testPath": "../tests/",
  "reportPath": "../results/",
  "certificatePath": "../certificates/",
  "awsRegion": "ap-northeast-1",
  "auth": {
    "method": "environment"
  }
}
```
