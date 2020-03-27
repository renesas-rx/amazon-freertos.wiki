# チュートリアルを完了する
1. [[デバイスをAWS IoTに登録する]]
1. [[Amazon FreeRTOSをダウンロードする]]
1. [[Amazon FreeRTOSを設定する]]
1. [[Amazon FreeRTOSを実行し、RX65NをAWS IoTに接続する]]

# シャドウのサンプルプログラムの動作確認を完了する
1. [[シャドウを使用しAWSからRX65Nを制御]]

# センサデータアップロードのサンプルプログラムの動作確認を行う

- センサデータアップロードのサンプルプログラムは Renesas RX65N Cloud Kit で動作確認を行います
    - [Renesas RX65N Cloud Kit の詳細はこちら](https://www.renesas.com/jp/ja/products/software-tools/boards-and-kits/eval-kits/rx65n-cloud-kit.html)

- Renesas RX65N Cloud Kit には以下の3種類のセンサが実装されているので、これらのセンサから取得したデータをAWSにアップロードします。
    - Light Sensor (ISL29035)
    - Environmental Sensor (BME680)
    - Inertial Sensor(BMI160)

## 動作させるサンプルプログラムの変更

- e2 studio のプロジェクトエクスプローラーから、aws_demos -> application_code -> common_demos -> source -> aws_demo_runner.c を開く

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_1.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_1.png" width="480px" target="_blank"></a>

- `aws_demo_runner.c` の以下のソースコードを変更する
  - `vStartRenesasSensorDataUploadDemoTask()` を新規に作成する

```c
// aws_demo_runner.c[変更前]
/* extern void vStartDeviceDefenderDemo( void ); */
/* extern void vStartGreenGrassDiscoveryTask( void ); */
/* extern void vStartMQTTEchoDemo( void ); */
/* extern void vStartOTAUpdateDemoTask( void ); */
extern void vStartShadowDemoTasks( void );
/* extern void vStartSimpleTCPServerTasks( void ); */
/* extern void vStartSubpubDemoTasks( void ); */
/* extern void vStartTCPEchoClientTasks_SeparateTasks( void ); */
/* extern void vStartTCPEchoClientTasks_SingleTasks( void ); */

/*-----------------------------------------------------------*/

/**
 * @brief Runs demos in the system.
 */
void DEMO_RUNNER_RunDemos( void )
{
    /* vStartDeviceDefenderDemo(); */
    /* vStartGreenGrassDiscoveryTask(); */
    /* vStartMQTTEchoDemo(); */
    /* vStartOTAUpdateDemoTask(); */
    vStartShadowDemoTasks();
    /* vStartSimpleTCPServerTasks(); */
    /* vStartSubpubDemoTasks(); */
    /* vStartTCPEchoClientTasks_SeparateTasks(); */
    /* vStartTCPEchoClientTasks_SingleTasks(); */
}
```

```c
// aws_demo_runner.c[変更後]
/* extern void vStartDeviceDefenderDemo( void ); */
/* extern void vStartGreenGrassDiscoveryTask( void ); */
/* extern void vStartMQTTEchoDemo( void ); */
/* extern void vStartOTAUpdateDemoTask( void ); */
/* extern void vStartShadowDemoTasks( void ); */
/* extern void vStartSimpleTCPServerTasks( void ); */
/* extern void vStartSubpubDemoTasks( void ); */
/* extern void vStartTCPEchoClientTasks_SeparateTasks( void ); */
/* extern void vStartTCPEchoClientTasks_SingleTasks( void ); */
extern void vStartRenesasSensorDataUploadDemoTask( void );

/*-----------------------------------------------------------*/

/**
 * @brief Runs demos in the system.
 */
void DEMO_RUNNER_RunDemos( void )
{
    /* vStartDeviceDefenderDemo(); */
    /* vStartGreenGrassDiscoveryTask(); */
    /* vStartMQTTEchoDemo(); */
    /* vStartOTAUpdateDemoTask(); */
    /* vStartShadowDemoTasks(); */
    /* vStartSimpleTCPServerTasks(); */
    /* vStartSubpubDemoTasks(); */
    /* vStartTCPEchoClientTasks_SeparateTasks(); */
    /* vStartTCPEchoClientTasks_SingleTasks(); */
    vStartRenesasSensorDataUploadDemoTask();
}
```

- 下記ファイルを解凍して `${base_folder}\demos\renesas\rx65n-cloud-kit-uart-sx-ulpgn\common\application_code` に格納

[rx65n_cloud_kit_sensor_upload_demo.zip](https://github.com/renesas-rx/amazon-freertos/wiki/data/rx65n_cloud_kit_sensor_upload_demo.zip)

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_2.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_2.png" width="480px" target="_blank"></a>

- e2 studio 上でプロジェクトエクスプローラーの aws_demos を右クリックしてから、プロパティを開く

- 表示される画面から、C/C++ビルド -> 設定 -> Compiler -> ソース を開く

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_3.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_3.png" width="480px" target="_blank"></a>

- インクルード・ファイルを検索するフォルダの追加ボタンを押す

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_4.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_4.png" width="480px" target="_blank"></a>

- 表示される画面で、ディレクトリーに `"${workspace_loc:/${ProjName}/application_code}"` を入力して OK をクリックし、Apply and Close をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_5.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_5.png" width="480px" target="_blank"></a>

## RIIC FITモジュールのインストール

- e2 studio のプロジェクトエクスプローラーから、aws_demos.scfg をダブルクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_6.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_6.png" width="480px" target="_blank"></a>

- スマートコンフィグレータの画面下部から、コンポーネントを選択

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_7.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_7.png" width="480px" target="_blank"></a>

- コンポーネントの追加をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_8.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_8.png" width="480px" target="_blank"></a>

- 他のソフトウェアコンポーネントをダウンロードするをクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_9.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_9.png" width="480px" target="_blank"></a>

- すべて選択をクリックして、ダウンロードをクリックするこにより、最新版のRDPをダウンロード

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_10.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_10.png" width="480px" target="_blank"></a>

- r_riic_rx を選択して終了をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_11.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_11.png" width="480px" target="_blank"></a>

- コンポーネントで r_riic_rx を選択してから、右のプロパティで RIIC0 にチェックを入れてから、SCL0端子とSDA0端子にチェックを入れる

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_12.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_12.png" width="480px" target="_blank"></a>

- 端子タブをクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_13.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_13.png" width="480px" target="_blank"></a>

- ハードウェアリソースで RIIC0 をクリックしてから、右の端子機能で SCL0 に P12、SDA0 に P13が割り当てられていることを確認

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_14.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_14.png" width="480px" target="_blank"></a>

- 右上のコードの生成をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_15.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_15.png" width="480px" target="_blank"></a>

- src -> smc_gen 以下に r_riic_rx が生成されていることを確認

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_16.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_16.png" width="480px" target="_blank"></a>

## 標準ライブラリの追加

- e2 studio 上でプロジェクトエクスプローラーの aws_demos を右クリックしてから、プロパティを開く
- 表示される画面から、C/C++ビルド -> 設定 -> Library Generator -> 構成 を開いて、`math.h` にチェックを入れて Apply and Close をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_17.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_17.png" width="480px" target="_blank"></a>

## プロジェクトのビルド

- プロジェクト -> すべてをビルド -> 0 errors を確認

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_18.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_18.png" width="480px" target="_blank"></a>

## Amazon Elasticsearch Service のドメインを作成する

- AWS マネジメントコンソールから、すべてのサービス -> 分析 -> Elasticsearch Service をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_19.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_19.png" width="480px" target="_blank"></a>

- 新しいドメインの作成をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_20.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_20.png" width="480px" target="_blank"></a>

- 開発およびテストにチェックを入れて、Elasticsearch のバージョンを 7.1 に設定する。その後、次へをクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_21.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_21.png" width="480px" target="_blank"></a>

- Elasticsearch ドメイン名を入力してから、インスタンスタイプを t2.small.elasticsearch に変更して下へスクロール

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_22.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_22.png" width="480px" target="_blank"></a>

- 次へをクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_23.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_23.png" width="480px" target="_blank"></a>

- パブリックアクセスを選択してから、下へスクロール

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_24.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_24.png" width="480px" target="_blank"></a>

- ドメインアクセスポリシーをカスタムアクセスポリシーに設定、IPv4アドレスを選択、自身のPCのグローバルIPアドレスを入力してから、許可に設定する(グローバルIPアドレスはインターネットで「グローバルIPアドレス 確認方法」でサーチして確認する)

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_61.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_61.png" width="480px" target="_blank"></a>

- 次へをクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_27.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_27.png" width="480px" target="_blank"></a>

- 確認画面で内容を確認してから、確認をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_28.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_28.png" width="480px" target="_blank"></a>

- Elasticsearch のドメインが作成されます。ドメインのステータスがアクティブになるまで10分程度かかります。

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_29.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_29.png" width="480px" target="_blank"></a>

## Kibana を設定する

- ドメインのステータスがアクティブになったら、Kibana のURLにアクセス

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_30.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_30.png" width="480px" target="_blank"></a>

- 以下のような画面が表示されたら、Explore on my own をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_31.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_31.png" width="480px" target="_blank"></a>

- 左側のメニューから、Dev Tools をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_32.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_32.png" width="480px" target="_blank"></a>

- Get to work をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_33.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_33.png" width="480px" target="_blank"></a>

- 左側のコンソールに以下のコードを入力

```json
PUT /sensor?include_type_name=true
{
  "mappings": {
    "sensor": {
      "properties": {
        "timestamp": {
          "type": "long",
          "copy_to": "datetime"
        },
        "datetime": {
          "type": "date",
          "store": true
        },
        "temperature": {
          "type": "long"
        },
        "light": {
          "type": "long"
        },
        "humidity": {
          "type": "long"
        },
        "pressure": {
          "type": "long"
        },
        "accel": {
          "properties": {
            "x": {
              "type": "long"
            },
            "y": {
              "type": "long"
            },
            "z": {
              "type": "long"
            }
          }
        },
        "gyro": {
          "properties": {
            "x": {
              "type": "long"
            },
            "y": {
              "type": "long"
            },
            "z": {
              "type": "long"
            }
          }
        }
      }
    }
  }
}
```

- コンソール右上の click to send request をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_34.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_34.png" width="480px" target="_blank"></a>

- 以下のレスポンスが返却されることを確認

```json
{
  "acknowledged" : true,
  "shards_acknowledged" : true,
  "index" : "sensor"
}
```

## IoT Rule を設定する

- IoT Core コントロールパネルに移動して、ACT -> ルール -> ルールの作成 をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_35.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_35.png" width="480px" target="_blank"></a>

- ルールの名前を入力してから、ルールクエリステートメントに以下のコードを入力

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_36.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_36.png" width="480px" target="_blank"></a>

```sql
SELECT *, timestamp() as timestamp FROM 'freertos/demos/sensor'
```

- アクションの追加をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_37.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_37.png" width="480px" target="_blank"></a>

- Amazon Elasticsearch Service にメッセージを送信するを選択してアクションの設定をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_38.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_38.png" width="480px" target="_blank"></a>

- ドメイン名に Amazon Elasticsearch Service で作成したドメイン名を入力して、ID に`${newuuid()}`、索引に`sensor`、タイプに`sensor`を入力する

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_39.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_39.png" width="480px" target="_blank"></a>

- ロールの作成をクリックしてから、ロールの名前を入力してロールの作成をクリックする

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_40.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_40.png" width="480px" target="_blank"></a>

- 作成したロールが選択されていることを確認してから、アクションの追加をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_41.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_41.png" width="480px" target="_blank"></a>

- アクションが追加されたことを確認してから、ルールの作成をクリック

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_42.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_42.png" width="480px" target="_blank"></a>

## RX65N に Amazon FreeRTOS をダウンロード

- e2 studio 画面右上の虫アイコンを押す

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_43.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_43.png" width="480px" target="_blank"></a>

- パースペクティブの切り替えの確認は「はい」を選択

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_44.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_44.png" width="480px" target="_blank"></a>

- PowerON_Reset_PC の下側に緑色の帯(プログラムカウンタの現在位置)が表示されることを確認

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_45.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_45.png" width="480px" target="_blank"></a>

## RX65N で Amazon FreeRTOS を実行

- Restart ボタンを押す

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_46.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_46.png" width="480px" target="_blank"></a>

- main() にブレークすることを確認する

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_47.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_47.png" width="480px" target="_blank"></a>

- Restart ボタンを押す

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_46.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_46.png" width="480px" target="_blank"></a>

## Kibana でセンサデータを可視化

- Kibana に移動して、左のメニューから Management をクリックする

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_48.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_48.png" width="480px" target="_blank"></a>

- Index Patterns をクリックしてから、Index pattern に sensor と入力して、> Next step をクリックする

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_49.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_49.png" width="480px" target="_blank"></a>

- Time Filter field name に datetime を選択してから、Create index pattern をクリックする

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_50.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_50.png" width="480px" target="_blank"></a>

- 左のメニューから Visualize をクリックする

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_51.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_51.png" width="480px" target="_blank"></a>

- Create a visualization をクリックする

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_52.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_52.png" width="480px" target="_blank"></a>

- Line をクリックする

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_53.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_53.png" width="480px" target="_blank"></a>

- sensor* をクリックする

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_54.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_54.png" width="480px" target="_blank"></a>

- 右上のカレンダーマークから、Refresh every を 5 seconds に設定して Start をクリックする

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_55.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_55.png" width="480px" target="_blank"></a>

- Metrics で Y-Axis の Aggregation を Average、Field を light に設定する

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_56.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_56.png" width="480px" target="_blank"></a>

- Buckets で X-Axis の Aggregation を Date Histogram、Field を datetime、Interval を Second に設定する

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_57.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_57.png" width="480px" target="_blank"></a>

- Apply changes をクリックする

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_58.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_58.png" width="480px" target="_blank"></a>

- センサデータのグラフを確認する。Renesas RX65N Cloud Kit に手をかざすことで光センサの値が小さくなることを確認する

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_59.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_59.png" width="480px" target="_blank"></a>

# Amazon Elasticsearch Service について

- Amazon Elasticsearch Service は起動していると課金されるので、使用しない場合は忘れずに削除してください

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_60.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Sensor_demo_60.png" width="480px" target="_blank"></a>