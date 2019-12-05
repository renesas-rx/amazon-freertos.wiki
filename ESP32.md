# はじめに

* 本項ではESP32のクライアント認証機能を使ってAWSへ接続する方法を紹介します。
* ESP32のクライアント認証機能を使うことでチップのRAMの消費量が大幅に削減できます。

# 事前準備（ハードウェア）
* PmodUSBUART（シリアル ⇔ USB の変換モジュール）:[link](http://akizukidenshi.com/catalog/g/gM-11565/)

# 事前準備（ソフトウェア）
* python: [link](https://www.python.org/downloads/)
* AT application for ESP32: [link](https://github.com/espressif/esp32-at)
* Flash Download Tools: [link](https://www.espressif.com/en/support/download/other-tools)
* AWSクライアント証明書、秘密鍵: [デバイスをAWS IoTに登録する](https://github.com/renesas-rx/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B)を参考に入手してください。

# 各ツールのインストール
### Pythonのインストール
Python 2.xをインストールしてください。  
https://www.python.org/downloads/release/python-2716/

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

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_path_setting.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_path_setting.png" width="300px" target="_blank"></a>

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

* スタートメニュー -> Windowsシステムツール -> コマンドプロンプト

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/command2.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/command2.png" width="300px" target="_blank"></a>

* 事前準備（ソフトウェア）でダウンロードしたAT application for ESP32のzipファイルを右クリック -> すべて展開

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/ESP32_AT_Vx.x.x_zip.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/ESP32_AT_Vx.x.x_zip.png" width="300px" target="_blank"></a>

* "python"と入力しEnter -> "exit()"と入力しEnter

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_wakeup.PNG" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_wakeup.PNG" width="480px" target="_blank"></a>

* "cd AT application for ESP32をインストールしたディレクトリ\esp32-at-master\tools"と入力しEnter

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_work.PNG" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/python_work.PNG" width="480px" target="_blank"></a>

* AWSクライアント証明書(xxx-certificate.pem.crt)、秘密鍵(xxx-private.pem.key)をAT application for ESP32をインストールしたディレクトリ中のtoolsフォルダ内に保存

* https://docs.aws.amazon.com/ja_jp/iot/latest/developerguide/managing-device-certs.html
にアクセス後、Amazon ルートCA1  (AmazonRootCA1.pem)をダウンロードし,toolフォルダ内に保存してください

* コマンドプロンプトで"python AtPKI.py generate_bin -b at_cert.bin cert xxx-certificate.pem.crt"と入力しEnter -> "python AtPKI.py generate_bin -b at_key.bin key xxx-private.pem.key"と入力しEnter -> 
"python AtPKI.py generate_bin -b at_ca.bin ca AmazonRootCA1.pem"と入力しEnter  
※xxxはユーザにより異なります

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/bin_create_command.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/bin_create_command.png" width="600px" target="_blank"></a>

* コマンドが正しく実行されると、toolsフォルダ内にat_cert.binとat_key.binとat_ca.binが生成されます

### Flash Download Toolsとbinデータの移動

* 事前準備（ソフトウェア）でダウンロードしたFlash Download Toolsのzipファイルを展開

* 展開したFlash Download Toolsと作成したat_cert.binとat_key.binとat_ca.binをCドライブ直下などパスに2バイト文字や空白が入らない場所に移動  
※パスに2バイト文字や空白が入っているとFlash Download Toolsが起動できなかったり、うまくデータの書き込みが出来ないことがあります

### PCとESP32の接続

* ESP32へbinを書き込むためには以下のようにPCとESP32を接続します。

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/pc-esp32.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/pc-esp32.png" width="450px" target="_blank"></a>

* PmodUSBUARTはESP32へ給電を行うため VCC <-> SYS をジャンパーで接続します

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/pmodusbuart_setting.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/pmodusbuart_setting.png" width="450px" target="_blank"></a>

* PmodUSBUARTは以下の端子を使用します

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/pmodusbuart_pin.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/pmodusbuart_pin.png" width="350px" target="_blank"></a>

* ESP32のBOOTのディップスイッチをONにします

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/esp32_setting.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/esp32_setting.png" width="350px" target="_blank"></a>

* ESP32は以下の端子を使用します

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/esp32_pin.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/esp32_pin.png" width="350px" target="_blank"></a>

* PmodUSBUART / ESP32 配線表  

    PmodUSBUART    ----- ESP32  
    pin2(RxD)      ----- J2 Pin1(TxD)  
    pin3(TxD)      ----- J2 Pin2(RxD)  
    pin5(GND)      ----- Pmod Pin6(GND)  
    pin6(Vcc)      ----- Pmod Pin7(Vcc)

### ESP32へbinを書き込む

* 先ほど移動したFlash Download Toolsフォルダにある実行ファイル（flash_download_tools_vx.x.x.exe）を起動するとCLIが立ち上がります -> ESP32 DownloadToolを選択

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/flash_download_wakeup.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/flash_download_wakeup.png" width="450px" target="_blank"></a>

* Flash Download Toolを以下のように設定します  
① SPIDownload を選択  
② at_cert.bin の保存フォルダを指定  
③ メモリアドレスを 0x2a000 と記入  
④ at_key.bin の保存フォルダを指定  
⑤ メモリアドレスを 0x2c000 と記入  
⑥ at_ca.bin の保存フォルダを指定  
⑦ メモリアドレスを 0x2e000 と記入  
⑧ SPIのコンフィグを図のように設定  
⑨ COM を選択  
⑩ BAUD を 1152000 に設定  
⑪ ESP32のRSTボタンを押す  
⑫ START を選択  

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/flash_download_start.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/flash_download_start.png" width="450px" target="_blank"></a>

* Flash Download Toolに"FINISH"と表示されれば書込み完了です。

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/flash_download_finish.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/flash_download_finish.png" width="450px" target="_blank"></a>