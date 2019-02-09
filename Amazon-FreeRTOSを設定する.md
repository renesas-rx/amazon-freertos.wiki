# はじめに

* RX MCUs Amazon FreeRTOS は様々な環境に対応しています。
* 本項では、e2 studio/GCC/GR-ROSE の環境を例に説明します。
* 図中や説明中にある環境特有の言葉はご利用の環境の言葉に適宜読み替えてください

# ベースフォルダの定義

* ダウンロード後解凍またはgitでクローンした Amazon FreeRTOS のルートフォルダを ${base_folder} と表記します
* ${base_folder} には demos や lib や tests フォルダが存在します

# e2 studio 起動 / プロジェクトインポート

* e2 studio のアイコンをダブルクリックして起動

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2_studio.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2_studio.png" width="320px" target="_blank"></a>

* ワークスペースを指定

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2_studio2.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2_studio2.png" width="320px" target="_blank"></a>

* e2 studio起動確認

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2_studio3.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2_studio3.png" width="320px" target="_blank"></a>

* プロジェクトインポート

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2_studio4.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2_studio4.png" width="320px" target="_blank"></a>

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2_studio5.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2_studio5.png" width="320px" target="_blank"></a>

* 参照ボタンで ${base_folder}\demos\renesas\rx65n-gr-rose\gnurx-e2studio を指定
	* ただしくインポートできると、「プロジェクト」にインポートしたプロジェクトが表示されます。

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2_studio6.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/e2_studio6.png" width="320px" target="_blank"></a>

# AWSデバイス証明書、パブリックキー、プライベートキーの取り込み

* [デバイスをAWS IoTに登録する](https://github.com/renesas-rx/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B#%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%83%A2%E3%83%8E%E3%82%92aws-iot%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B) で生成したAWSデバイス証明書、パブリックキー、プライベートキーをソースコードに取り込みます
