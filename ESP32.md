# はじめに

* 本項ではESP32のクライアント認証機能を使ってAWSへ接続する方法を紹介します。
* ESP32のクライアント認証機能を使うことでチップのRAMの消費量が大幅に削減できます。

# 事前準備（ハードウェア）
* PmodUSBUART（シリアル ⇔ USB の変換モジュール）:[link](http://akizukidenshi.com/catalog/g/gM-11565/)

# 事前準備（ソフトウェア）
* python: [link](https://www.python.org/downloads/)
* AT application for ESP32: [link](https://github.com/espressif/esp32-at)
* Flash Download Tools: [link](https://www.espressif.com/en/support/download/other-tools?keys=&field_type_tid%5B%5D=13)
* AWSクライアント証明書、秘密鍵: [デバイスをAWS IoTに登録する](https://github.com/renesas-rx/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B)を参考に入手してください。

# 各ツールのインストール
### Pythonのインストール
お使いのPCの環境に合わせてインストールしてください。

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/gr-rose_with_python_download.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_download.png" width="480px" target="_blank"></a>

### AT application for ESP32のインストール
ダウンロードもしくはCloneしてください。

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AT_application_for_ESP32_download.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AT_application_for_ESP32_download.png" width="480px" target="_blank"></a>

### Flash Download Toolsのインストール

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/flash_download_tools_download.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/flash_download_tools_download.png" width="480px" target="_blank"></a>

# AWSクライアント証明書、秘密鍵情報binデータの作成

### 環境変数PATHの設定（Windows10環境）
任意のディレクトリからpython.exeを実行するには、python.exeが保存されているディレクトリへPATHを設定しておきます。

* スタートメニュー -> Windowsシステムツール -> コントロールパネル

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_path_setting.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_path_setting.png" width="480px" target="_blank"></a>

* システムとセキュリティ -> システム

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_system_setting.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_system_setting.png" width="480px" target="_blank"></a>

* システムの詳細設定 -> 環境変数(N)...

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_system_parameter.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_system_parameter.png" width="480px" target="_blank"></a>

* システム環境変数(S)の Path をクリック -> 編集(I)...

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_parameter_path.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_parameter_path.png" width="480px" target="_blank"></a>

* 新規(N) -> Pythinをインストールしたディレクトリを入力 -> OK

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_parameter_setting1.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_parameter_setting1.png" width="480px" target="_blank"></a>

* 新規(N) -> Pythinをインストールしたディレクトリの中でScriptsディレクトリを入力 -> OK

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_parameter_setting2.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_parameter_setting2.png" width="480px" target="_blank"></a>

### pythonの使用

* 事前準備（ソフトウェア）でダウンロードしたAT application for ESP32のzipフォルダを展開