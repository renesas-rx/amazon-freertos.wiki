# チュートリアルを完了する
1. [[デバイスをAWS IoTに登録する]]
1. [[Amazon FreeRTOSをダウンロードする]]
1. [[Amazon FreeRTOSを設定する]]
1. [[Amazon FreeRTOSを実行し、RX65NをAWS IoTに接続する]]

# シャドウのサンプルプログラムの動作確認を行う

- シャドウのサンプルプログラムは Renesas RX65N Cloud Kit で動作確認を行います
    - [Renesas RX65N Cloud Kit の詳細はこちら](https://www.renesas.com/jp/ja/products/software-tools/boards-and-kits/eval-kits/rx65n-cloud-kit.html)

## 動作させるサンプルプログラムの変更

- e2 studio のプロジェクトエクスプローラーから、aws_demos -> application_code -> common_demos -> source -> aws_demo_runner.cを開く

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_1.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_1.png" width="480px" target="_blank"></a>

- aws_demo_runner.cの以下のソースコードを変更する

```c
// aws_demo_runner.c[変更前]
/* extern void vStartDeviceDefenderDemo( void ); */
/* extern void vStartGreenGrassDiscoveryTask( void ); */
extern void vStartMQTTEchoDemo( void );
/* extern void vStartOTAUpdateDemoTask( void ); */
/* extern void vStartShadowDemoTasks( void ); */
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
    vStartMQTTEchoDemo();
    /* vStartOTAUpdateDemoTask(); */
    /* vStartShadowDemoTasks(); */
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

- 下記ファイルを解凍して ${base_folder}\demos\common\shadowaws_shadow_lightbulb_on_off.c に上書き

[rx65n_cloud_kit_shadow_demo.zip](https://github.com/renesas-rx/amazon-freertos/wiki/data/rx65n_cloud_kit_shadow_demo.zip)

## プロジェクトのビルド

- プロジェクト -> すべてをビルド -> 0 errors を確認

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_2.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_2.png" width="480px" target="_blank"></a>

## IoT Core コントロールパネルで RX65N からのシャドウステータスのアップデートを待ち受ける

- IoT Core コントロールパネルで シャドウステータスのアップデートを待ち受ける 
    - [IoT Core のコントロールパネルに移動](https://github.com/renesas-rx/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B#iot-core-%E3%81%AE%E3%82%B3%E3%83%B3%E3%83%88%E3%83%AD%E3%83%BC%E3%83%AB%E3%83%91%E3%83%8D%E3%83%AB%E3%81%AB%E7%A7%BB%E5%8B%95)
    - 管理 -> モノ -> (作成したモノの名前) -> シャドウ

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_3.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_3.png" width="480px" target="_blank"></a>

## RX65N に Amazon FreeRTOS をダウンロード

- e2 studio 画面左上の虫アイコンを押す

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_4.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_4.png" width="480px" target="_blank"></a>

- パースペクティブの切り替えの確認は「はい」を選択

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_5.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_5.png" width="480px" target="_blank"></a>

- PowerON_Reset_PC の下側に緑色の帯(プログラムカウンタの現在位置)が表示されることを確認

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_14.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_14.png" width="480px" target="_blank"></a>

## RX65N で Amazon FreeRTOSを実行

- Restart ボタンを押す

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_6.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_6.png" width="480px" target="_blank"></a>

- main() にブレークすることを確認

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_7.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_7.png" width="480px" target="_blank"></a>

- Restart ボタンを押す

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_6.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_6.png" width="480px" target="_blank"></a>

## IoT Core コントロールパネル で RX65N からの シャドウステータスを確認する

- シャドウステータスがアップデートされていることを確認

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_8.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_8.png" width="480px" target="_blank"></a>

- Renesas RX65N Cloud Kit 上のLED1が点灯することを確認

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_9.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_9.png" width="480px" target="_blank"></a>

## IoT Core コントロールパネル から RX65N を制御する
---

- シャドウドキュメント の 編集 を押す

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_10.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_10.png" width="480px" target="_blank"></a>

- シャドウステータス の編集画面で以下のように シャドウステータス を変更する

シャドウステータス(変更前)

```json
{
  "reported": {
    "Shd-IOT-0": "red"
  }
}
```

シャドウステータス(変更後)

```json
{
  "desired": {
    "Shd-IOT-0": "green"
  },
  "reported": {
    "Shd-IOT-0": "red"
  }
}
```

- 保存 を押す

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_11.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_11.png" width="480px" target="_blank"></a>

- シャドウステータス の reported がアップデートされていることを確認

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_12.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_12.png" width="480px" target="_blank"></a>

- RX65N Cloud Kit 上の LED1 が消灯し LED2 が点灯することを確認

<a href="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_13.png" target="_blank"><img src="https://github.com/renesas-rx/amazon-freertos/wiki/data/AWS_Shadow_demo_13.png" width="480px" target="_blank"></a>

# 参考
[AWS IoT 用の Device Shadow サービス](https://docs.aws.amazon.com/ja_jp/iot/latest/developerguide/iot-device-shadows.html)