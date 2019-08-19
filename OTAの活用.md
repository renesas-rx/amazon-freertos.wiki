# はじめに

* 本稿ではAmazon FreeRTOSのOTA機能を活用するために必要な情報をまとめます。
* 2019/05/18時点でRX65N RSKを土台に開発中であり、不確実な内容を含むため、内容の取扱いはご注意ください。
* まずはメモとして本稿を書き連ねていき、最後に整理して編集しなおす予定です。
* 2019年6月末あたりには編集しなおしたいと考えています。
* 以降説明では「ですます調」でなくなります。

# メモを書いている人
* Signed-off-by: SheltyDog <hiroki.ishiguro.fv@renesas.com>

# ブートローダの構築
## ブートローダとは？
* システム起動時に以下機能を提供するもの
    1. システムのファームウェアが破損していないかをチェックする機構
    1. システムのファームウェアが破損していた場合それを自動的に復旧する機構
    1. システムのファームウェアが正しい状態であることを確認し、選択的にシステムのファームウェアを起動する機構

* Amazon FreeRTOS Qualification Developer Guideにブートローダが備えるべき要件がまとめられている
    * [Amazon FreeRTOS Qualification Developer Guide Bootloader要件](https://github.com/aws/amazon-freertos/blob/master/tests/Amazon%20FreeRTOS%20Qualification%20Developer%20Guide.pdf)
        * Appendix J: Bootloader 参照

## ブートローダに求められる要件(Amazon FreeRTOS Qualification Developer Guideより)
1. The bootloader shall be stored in non-volatile memory so it cannot be overwritten.
1. The bootloader shall verify the cryptographic signature of the downloaded application image. Signature verification must be consistent with the OTA image signer. See Appendix I: OTA Updates for supported signatures.
1. The bootloader shall not allow rolling back to a previously installed application image.
1. The bootloader shall maintain at least one image that can be booted.
1. If the MCU contains more than one image then the image that is executed shall be the latest (newest). The newest version can be determined based on implementation, for example a user defined sequence number, application version etc. As per other requirements, this can only be the case until a newer version has been verified and proven functional.
1. If the MCU cannot verify any images then it shall place itself into a controlled benign state. In this state it prevents itself from being taken over by ensuring no actions are performed.
1. These requirements shall not be breached even in the presence of an accidental or malicious write to any MCU memory location (key store, program memory, RAM, etc.)
1. The bootloader shall support self-test of a new OTA image. If test execution fails, the bootloader shall roll back to the previous valid image. If test execution succeeds, the image shall be marked valid and the previous version erased.

## 要約
1. ブートローダは不揮発性メモリに格納され、上書きできてはいけない
1. ブートローダはダウンロードしたアプリケーションイメージに対して電子署名を用いて検証しなければならない。電子署名はOTA image signerと互換である必要がある。詳しくはAppendix I: OTA Updatesを参照。
1. ブートローダは直前にインストールされていたアプリケーションにロールバックできてはいけない
1. ブートローダは少なくとも1個のイメージでブートできるようシステムを維持できなければならない
1. もしMCUが1個以上のイメージを持つ場合、起動できるイメージは最新のものでなければならない。バージョン選択は実装依存であり、それはたとえばユーザ定義のシーケンス番号であったりアプリバージョンであったりする。ただし、バージョン選択できるのは、最新のイメージが確定するまでの間である。
1. もしMCUがイメージの検証に失敗する場合、検証に成功するイメージを選択する状態に戻らなければならない。イメージの検証に失敗する状態が継続されてはならない。
1. これらの要件は事故や悪意のあるコードなどによる不正ROM書き換えによって妨げられてはならない。
1. ブートローダは新しいOTAイメージに対しセルフテストを行えなければならない。このセルフテストが失敗するならば、ブートローダは直前の正常なイメージにロールバックできなければならない。もしセルフテストに成功するならば、ブートローダは直前の正常なイメージを削除し、新しいOTAイメージを正常なイメージと認識するようマークすることができる。

## RX65Nでの実装方針(前提)
### フラッシュメモリの仕様おさらい
* RX65N世代以降は、フラッシュメモリのコードフラッシュ領域はデュアルバンク機構を備えており、物理メモリ量2MB(max)を2分割できる
    * 以降の例では物理メモリ量は2MBを前提に説明する(実際はROM容量1.5MB版などもあるので自分が使用するマイコンのROM容量を正しく認識すること)
* RX65Nではこのモードを「デュアルモード」と呼称している
* 「デュアルモード」では、「バンクスワップ」と呼ばれる機能を使うことができる
* 本稿では、以下のようにバンク面を定義する。bank0は実行面(execute area)、bank1はバッファ面(temporary area)である。

```
 +---------------------------------+ 0xFFE00000 +
 |                                 |            |
 |       temporary area            |            | bank1
 |                                 |            |
 +---------------------------------+ 0xFFF00000 +
 |                                 |            |
 |       execute area              |            | bank0
 |                                 |            |
 +---------------------------------+ 0xFFFFFFFF +
```

* バンクスワップを実行すると(具体的にはフラッシュAPIのR_FLASH_Control()でバンクスワップコマンドを発行した後にリセット)、bank0にあるコードとbank1にあるコードがスワップ(入れ替わる)する。
* これにより、execute areaでファームアップデート動作（インターネット経由でのイメージのダウンロードなど）を行い、temporary areaにイメージを書き込み、仕上がったらバンクスワップすることで、ファームウェアアップデート動作が実現できる
* temporary areaへの新しいファームウェアイメージのダウンロード後にイメージの正当性検証を行い正しければソフトウェアリセットを実行、その後ブートローダが起動しブートローダがexecute areaにスワップされてきた新しいファームウェアイメージを検証し、正しければ起動する。（古いイメージがtemporary areaに残っているので削除する)

### フラッシュメモリの仕様おさらい: 補足①
* このスワップ動作がない場合は、bank0用のファームウェア、bank1用のファームウェアといった形でコンパイル時にどちらのバンク用のファームウェアなのかを識別して管理する必要があった
* 常にexecute area面で実行することを制限にすることで、この管理が不要となる
* デュアルバンク機構は、1チップでファームウェアアップデートを実現するための常套手段である
* 1チップでファームアップデートを実現する場合、新しいイメージを格納しておくためのバッファ領域がチップ内で必要となり、多くの場合はこれまでに説明した通り、「物理メモリ容量の半分をバッファとして使用する」
    * RX65Nは最大2MBのROM容量があるが、ユーザが使用できる量は1MBであることに注意
    * ファームウェアアップデート機能を実現する場合は、この点を最初に認識する必要がある

### フラッシュメモリの仕様おさらい: 補足②
* 従来のフラッシュメモリ内蔵マイコンは、フラッシュメモリ書換時にはRAMにファームウェア書換動作を行うプログラムを配置し、RAMにプログラムカウンタを飛ばし、RAM上からフラッシュメモリ書換コマンドを実行しなければならなかった
* このため、システム動作を維持したままフラッシュメモリを書き換えることは非常に難しかった
* RX65Nのようにバンク構造を持つフラッシュメモリ内蔵マイコンでは、BGO(バックグラウンドオペレーション)機能により、この問題を回避できる製品が存在する
* BGO機能を使うことで、例えばbank0にbank1に対するファームウェア書換動作を行うプログラムを配置し実行することが可能となる
* このとき、割り込みベクタもすべてbank0に配置しておけば、システム動作を維持したままフラッシュメモリを書き換えることが非常に容易となる

### ブートローダとファームウェアアップデート機構
* ファームウェアアップデート機構には以下2大処理が必要である
    1. ブートローダ機構(起動時のファームウェア正当性確認など)
    1. ファームウェアダウンロード&書換機構
* ブートローダ動作は、ユーザアプリ起動前に行われる
* ファームウェアダウンロード&書換動作は、ユーザアプリ起動中に行われる
* ブートローダとユーザアプリはそれぞれ独立していなければならない（依存関係があってはならない）
* ブートローダ用のプロジェクトと、ユーザアプリ用のプロジェクトを分割して作る必要がある
* 依存関係は、ブートローダ動作完了時にユーザアプリにジャンプする命令とその引数であるユーザアプリのエントリポイント（疑似リセットベクタ）にのみ存在する
    * この依存関係も、絶対アドレス指定で固定とし、これ以外のプロジェクト間の依存関係は排除しておく
* ここまではブートローダは「ブート時」の動作を規定する説明をしてきたが、もうひとつ、ブートローダは初期ファームウェアの「ロード時」の動作も担う

### メモリマップ定義
* ファームウェアアップデート機構を実現するためのRX65Nのメモリマップを以下のように定義する
* contents は初期状態(ブランクチップ)ではblankとし、以降説明時に何かを書き込んだ場合、contents部分が新しいデータ名に置き換わる

```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  contents            | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  contents            | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  contents            | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  contents            | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```

* ブートローダ用の256KBはブート時に実行したい処理に依存するため、ユーザ依存である
* 256KBは相当余裕のある数値であるが、ネットワーク経由の初期ファームロードを考える場合はAmazon FreeRTOSなどのネットワークスタックをブートローダに入れなければならずその場合は不足するかもしれない
* 逆にネットワークロードが不要で、初期ファームウェアのロード時にUARTを使う場合は少ない容量(16KB等)で済む場合もある
* 本稿ではUSBメモリを用いた初期ファームウェアのロードを実現するため、その動作に十分な256KBとした
* この場合、ユーザアプリが使用できるROM容量は768KBとなる。Amazon FreeRTOSはこの768KB側に格納される
* Bootloader(mirror)というのは、バンクスワップ後にbank0とbank1の内容が入れ替わったあとでも、まったく同じBootloaderが動作するようにするために必要な部分である
    * マイコンとしてのリセットベクタが0xFFFFFFFCであるため、バンクスワップ動作に備えてbank0とbank1の下位エリアには同じBootloaderを仕込んでおく必要がある

### ファームウェア書き込み順序
1. ブランクチップを用意する
1. BootloaderをROMライタで書き込む
1. Bootloaderを実行し、Bootloader(mirror)をセルフプログラミングでコピー
1. Bootloaderのロード機能を使用し、temporary areaにinitial firmwareを書き込む
1. Bootloaderがtemporary areaのinitial firmwareが正しいことを検証する
1. ソフトウェアリセットを発行し、バンクスワップする
1. bank0に再配置されたBootloader(mirror)がbank0に再配置されたtemporary areaにあるinitial firmwareが正しいことを検証する
1. FAWとFSPRによって、Bootloader(mirror), user application, Bootloaderにロックをかける。フラッシュAPIのR_FLASH_Control()でできる。
1. Bootloader(mirror)がinitial firmwareにジャンプする（initial firmwareが起動する）
1. initial firmwareがtemporary areaにnext firmwareを書き込む
1. initial firmwareがtemporary areaのnext firmwareが正しいことを検証する
1. ソフトウェアリセットを発行し、バンクスワップする
1. bank0に再配置されたBootloaderがbank0に再配置されたnext firmwareが正しいことを検証し、bank1に残っているinitial firmwareを消去する <ロールバック禁止はセキュリティ要件であるので、セキュリティを気にしない場合は古いファームウェアを残しておいてもよいが非推奨>
1. Bootloaderが次期ファームウェアにジャンプする（next firmwareが起動する）
1. 以下繰り返し

### ファームウェア書き込み順序(図解)
1. ブランクチップを用意する
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  blank               | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  blank               | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  blank               | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
2. BootloaderをROMライタで書き込む
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  blank               | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  blank               | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
3. Bootloaderを実行し、Bootloader(mirror)をセルフプログラミングでコピー
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader(mirror)  | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  blank               | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
4. Bootloaderのロード機能を使用し、temporary areaにinitial firmwareを書き込む
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  initial firmware    | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader(mirror)  | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  blank               | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
5. Bootloaderがtemporary areaのinitial firmwareが正しいことを検証する
6. ソフトウェアリセットを発行し、バンクスワップする
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  initial firmware    | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  Bootloader(mirror)  | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
7. bank0に再配置されたBootloader(mirror)がbank0に再配置されたtemporary areaにあるinitial firmwareが正しいことを検証する
8. FAWとFSPRによって、Bootloader(mirror), user application, Bootloaderにロックをかける。フラッシュAPIのR_FLASH_Control()でできる。
9. Bootloader(mirror)がinitial firmwareにジャンプする（initial firmwareが起動する）
10. initial firmwareがtemporary areaにnext firmwareを書き込む
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  next firmware       | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  initial firmware    | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  Bootloader(mirror)  | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
11. initial firmwareがtemporary areaのnext firmwareが正しいことを検証する
12. ソフトウェアリセットを発行し、バンクスワップする
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  initial firmware    | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  next firmware       | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  Bootloader(mirror)  | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
13. bank0に再配置されたBootloaderがbank0に再配置されたnext firmwareが正しいことを検証し、bank1に残っているinitial firmwareを消去する <ロールバック禁止はセキュリティ要件であるので、セキュリティを気にしない場合は古いファームウェアを残しておいてもよいが非推奨>
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <768KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEC0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader          | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  next firmware       | <768KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFC0000| bank0
 |                      |  Bootloader          |  Bootloader(mirror)  | <256KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
14. Bootloaderが次期ファームウェアにジャンプする（next firmwareが起動する）
15. 以下繰り返し

## RX65Nでの実装方針(要件との照らし合わせ)
1. ブートローダは不揮発性メモリに格納され、上書きできてはいけない
    * 不揮発性メモリに格納される：OK
    * 上書きできてはいけない：OK。
        * 0xFFEC0000-0xFFFFFFFF を Flash Access Window でセルフプログラミング禁止にしておけば良い
        * さらに、Flash Access Window レジスタの書き換えを禁止する、FSPR (アクセスウィンドウプロテクトビット)をセットすれば buffer 以外が書き換え禁止になる。
        * この設定を行うと、そのチップはブランク状態に戻せなくなるので要注意

```
 +----------------------+----------------------+ 0xFFE00000+--------+---------------+
 |                      |  buffer              | <768KB>   |        | not protected |
 |  temporary area      +----------------------+ 0xFFEC0000| bank1  +---------------+
 |                      |  Bootloader(mirror)  | <256KB>   |        |               |
 +----------------------+----------------------+ 0xFFF00000+--------+               |
 |                      |  user application    | <768KB>   |        | protected     |
 |  execute area        +----------------------+ 0xFFFC0000| bank0  |               |
 |                      |  Bootloader          | <256KB>   |        |               |
 +----------------------+----------------------+ 0xFFFFFFFF+--------+ --------------+
```

2. ブートローダはダウンロードしたアプリケーションイメージに対して電子署名を用いて検証しなければならない。電子署名はOTA image signerと互換である必要がある。詳しくはAppendix I: OTA Updatesを参照。
    * ブートローダはダウンロードしたアプリケーションイメージに対して電子署名を用いて検証しなければならない: OK。以下2ケースを想定。
        * case1: Amazon Web Services を使用する際はOTA image signer互換 (RSA2048 + SHA256)
        * case2: Amazon Web Services を使用しない場合は独自形式 (SHA1)
            * ファームウェアの暗号化について追って実装する必要あり。
            * 最終的にはcase2もcase1と同じ方式とする。2019/05/18時点ではルネサスSHAハッシュライブラリを組み込んでいるが、最終的にはmbed TLSを流用する予定。
1. ブートローダは直前にインストールされていたアプリケーションにロールバックできてはいけない
    * ブートローダは直前にインストールされていたアプリケーションにロールバックできてはいけない: OK
1. ブートローダは少なくとも1個のイメージでブートできるようシステムを維持できなければならない
    * ブートローダは少なくとも1個のイメージでブートできるようシステムを維持できなければならない: OK
1. もしMCUが1個以上のイメージを持つ場合、起動できるイメージは最新のものでなければならない。バージョン選択は実装依存であり、それはたとえばユーザ定義のシーケンス番号であったりアプリバージョンであったりする。ただし、バージョン選択できるのは、最新のイメージが確定するまでの間である。
    * もしMCUが1個以上のイメージを持つ場合、起動できるイメージは最新のものでなければならない: OK
    * バージョン選択は実装依存であり、それはたとえばユーザ定義のシーケンス番号であったりアプリバージョンであったりする。ただし、バージョン選択できるのは、最新のイメージが確定するまでの間である。: OK
1. もしMCUがイメージの検証に失敗する場合、検証に成功するイメージを選択する状態に戻らなければならない。イメージの検証に失敗する状態が継続されてはならない。
    * もしMCUがイメージの検証に失敗する場合、検証に成功するイメージを選択する状態に戻らなければならない: OK
    * イメージの検証に失敗する状態が継続されてはならない: OK
1. これらの要件は事故や悪意のあるコードなどによる不正ROM書き換えによって妨げられてはならない。
    * これらの要件は事故や悪意のあるコードなどによる不正ROM書き換えによって妨げられてはならない: OK
1. ブートローダは新しいOTAイメージに対しセルフテストを行えなければならない。このセルフテストが失敗するならば、ブートローダは直前の正常なイメージにロールバックできなければならない。もしセルフテストに成功するならば、ブートローダは直前の正常なイメージを削除し、新しいOTAイメージを正常なイメージと認識するようマークすることができる。
    * ブートローダは新しいOTAイメージに対しセルフテストを行えなければならない: OK
        * セルフテストは署名検証で完全性検証ができていればよいものとする。将来は何かセルフテストを規定する必要があるかもしれない。
    * このセルフテストが失敗するならば、ブートローダは直前の正常なイメージにロールバックできなければならない: OK
    * もしセルフテストに成功するならば、ブートローダは直前の正常なイメージを削除し、新しいOTAイメージを正常なイメージと認識するようマークすることができる: OK

## 電源断対策
* ブートローダの重要要件として、イメージの正当性検証がある
* イメージが壊れたまま実行すると、壊れた命令をCPUが取り込み不正命令実行割り込みが起きてシステムが停止するためである
* この対策として、システム起動時にイメージ全体の署名を検証（またはハッシュチェック）して、1ビットたりとも間違った値になっていないことを検証しなければならない
* 署名検証やハッシュではなく、16bit のチェックサムでOKなのでは、という誤解があるが、たとえば隣り合う16ビットが入れ替わるような壊れ方をした場合、総和自体は変わらずチェックサムが合ってしまう問題がある
* 従ってイメージの正当性検証には署名検証やハッシュを用いることが一般的である
    * 署名検証の場合は、限られた開発者（秘密鍵を持つ者）しか署名生成が出来ないメリットがある（一方で鍵のハンドリングを考える必要があるデメリットがある）
    * ハッシュの場合は、すべての開発者がハッシュを生成できるデメリットがある（一方で鍵のハンドリングを考える必要がないメリットがある）
         * と、一長一短なので、どちらも実現できるようにする
             * Amazon Web Servicesに繋ぐときは署名検証が推奨されているので署名検証方式とする
             * Amazon Web Servicesに繋がないときはハッシュ方式とする
                 * ひとまず実験段階ではハッシュ方式で実現しておく
* イメージが壊れたかどうかは、署名検証かハッシュで確認できるが、署名値やハッシュ値自体が壊れるケースもある
* 署名値やハッシュ値はフラッシュメモリなどの不揮発性メモリに保持される
* これらの値に対してもハッシュ値を付けておき、壊れても良いようにミラーリングしておく機構を採用する
* 実際の実装は以下の通り
    * [電源断対策のコード](https://github.com/renesas-rx/amazon-freertos/blob/c8f932524939bdc7dc7a409c0bdcc410fbf0a278/demos/renesas/rx65n-rsk/e2studio/ccrx/boot_loader/src/boot_loader.c#L61)
    * FIRMWARE_UPDATE_CONTROL_BLOCK_SUBにあるprogram_hash0とprogram_hash1がそれぞれbank0とbank1のハッシュ値の入れ物
    * FIRMWARE_UPDATE_CONTROL_BLOCKは、FIRMWARE_UPDATE_CONTROL_BLOCK_SUBを抱えており、そのハッシュ値はhash_sha1で保持する

```
typedef struct _firmware_update_control_block_sub
{
    uint32_t user_program_max_cnt;
    uint32_t lifecycle_state;
    uint8_t program_hash0[SHA1_HASH_LENGTH_BYTE_SIZE];
    uint8_t program_hash1[SHA1_HASH_LENGTH_BYTE_SIZE];
}FIRMWARE_UPDATE_CONTROL_BLOCK_SUB;

typedef struct _firmware_update_control_block
{
    FIRMWARE_UPDATE_CONTROL_BLOCK_SUB data;
    uint8_t hash_sha1[SHA1_HASH_LENGTH_BYTE_SIZE];
}FIRMWARE_UPDATE_CONTROL_BLOCK;
```

* FIRMWARE_UPDATE_CONTROL_BLOCKの実体を本体とミラーとで2個用意する

```
#pragma section _FIRMWARE_UPDATE_CONTROL_BLOCK
static const FIRMWARE_UPDATE_CONTROL_BLOCK firmware_update_control_block_data = {FIRMWARE_UPDATE_CONTROL_BLOCK_INITIAL_DATA};
#pragma section

#pragma section _FIRMWARE_UPDATE_CONTROL_BLOCK_MIRROR
static const FIRMWARE_UPDATE_CONTROL_BLOCK firmware_update_control_block_data_mirror = {FIRMWARE_UPDATE_CONTROL_BLOCK_INITIAL_DATA};
#pragma section
```

* 壊れたかどうか検査する関数は以下
    * [ハッシュが壊れたかどうか検査する関数](https://github.com/renesas-rx/amazon-freertos/blob/c8f932524939bdc7dc7a409c0bdcc410fbf0a278/demos/renesas/rx65n-rsk/e2studio/ccrx/boot_loader/src/boot_loader.c#L496)
* 注意事項
    * この対策によりシステムが破損する確率を下げることは可能であるがゼロにすることはできない
    * 実際の量産運用においては、量産時にシステムが破損する確率からシステムが破損する個体が出現する単位時間あたりの数量を推定し、以下いずれかの手法を選択することになると思われる
        * システムが破損する個体が出現する単位時間あたりの数量が
            * 多い場合
                * EEPROM等外付けメモリを搭載し、そこにファームウェアをバックアップし、そこから復旧する機能をブートローダに仕込む。筐体に隠しボタンを仕込み、起動時隠しボタンが押されていたらEEPROMからファームウェアをバックアップする。
                * 初期ファームウェアインストール時と同じ手法（USBメモリ経由等）で、そこから復旧する機能をブートローダに仕込む。筐体に隠しボタンを仕込み、起動時隠しボタンが押されていたら初期ファームウェアインストール時と同じ手法でファームウェアをバックアップする。
            * 少ない場合
                * サポートセンタに筐体を戻し、サポートセンタでエンジニアが復旧対応する
## データフラッシュを用いたシステム上定数データのハンドリング
### メモリマップ
```
                                                                             (section name)
+---------------------+---------------------------------------+ 0x00100000 + C_FIRMWARE_UPDATE_CONTROL_BLOCK
|  const data of      | bootloader const data                 |   <4KB>    | 
|  boot loader        +---------------------------------------+ 0x00101000 + C_FIRMWARE_UPDATE_CONTROL_BLOCK_MIRROR
|                     | bootloader const data mirror          |   <4KB>    | 
+---------------------+---------------------------------------+ 0x00102000 + C_PKCS11_STORAGE
|                     | Amazon FreeRTOS PKCS const data       |   <8KB>    | 
|  const data of      +---------------------------------------+ 0x00104000 + C_PKCS11_STORAGE_MIRROR
|  user application   | Amazon FreeRTOS PKCS const data mirror|   <8KB>    | 
|                     +---------------------------------------+ 0x00106000 + 
|                     | free area for user application        |   <8KB>    | 
|---------------------+---------------------------------------+ 0x00108000 +
```
### [boot loaderのデータ構造体](https://github.com/renesas-rx/amazon-freertos/blob/00a6a3115c05479ab77a0e0628dc00e31955c04f/demos/renesas/rx65n-rsk/e2studio/ccrx/boot_loader/src/boot_loader.c#L82)
```
typedef struct _firmware_update_control_block
{
    FIRMWARE_UPDATE_CONTROL_BLOCK_SUB data;
    uint8_t hash_sha1[SHA1_HASH_LENGTH_BYTE_SIZE];
}FIRMWARE_UPDATE_CONTROL_BLOCK;
```
### [user applicationのデータ構造体](https://github.com/renesas-rx/amazon-freertos/blob/00a6a3115c05479ab77a0e0628dc00e31955c04f/lib/pkcs11/portable/renesas/rx65n-rsk/aws_pkcs11_pal.c#L122)
```
typedef struct _PKCS_CONTROL_BLOCK
{
    PKCS_STORAGE_CONTROL_BLOCK_SUB data;
    uint8_t hash_sha256[PKCS_SHA256_LENGTH];
} PKCS_CONTROL_BLOCK;
```
### データフラッシュ周りの課題など雑多な情報
* ユーザアプリ側もデータフラッシュを使用する
* AWS接続のcredentialがAmazon FreeRTOSにより不揮発性メモリに保持するようシステム稼働中に[マイコン依存部](https://github.com/renesas-rx/amazon-freertos/blob/master/lib/pkcs11/portable/renesas/rx65n-rsk/aws_pkcs11_pal.c)に指示がくるのでそこでマイコンはデータフラッシュに保持できなければならない
* こちらも書き込み中電源断等で内容が壊れる可能性があるので、自動復旧機構をつけておく
* bootloader側のSHAはSHA1だが、user application側はSHA256。bootloader側はそのうちSHA256に直す
* また、SHAだけでのイメージ検証はAWS非使用時を想定したものであり、AWS利用時はRSA2048/SHA256の署名検証とする。
    * RSAは輸出規制対象。mbed TLSを改造なしで流用すること（公知の技術）で動作可能なコードを公開可能な予定
* データフラッシュ512ブロック(x64バイト)とコードフラッシュ32ブロック(×32KB)を書き込む時間が同じくらいなのは何故？
    * 1ブロックあたりの書込み時間はデータフラッシュの方が遥かに短いはず
    * データフラッシュを書き込むときにブロッキングで書いてるから、ブロック中に無駄な待ち時間が発生しているのではないか？
    * 少し性能測定してみて、方針決める。
        * データフラッシュ書き込みもノンブロッキングで書いてみるのがよいか。
        * データフラッシュ書き込み部分も含めて、ブートローダは全般ブロッキングコールで実装している
            * 最終品では、すべての処理をノンブロッキングとする予定

### user application から bootloader側で保持するハッシュ値の書換方法
* OTAでファームウェアをダウンロードして来たらイメージ全体(0xFFE00000-0xFFEC0000)のSHA1の値を求めて、boot loaderのデータ構造体のprogram_hash0かprogram_hash1のどちらかに書いてlifecycle_stateにLIFECYCLE_STATE_UPDATINGを書き込んでバンクスワップ＆リセット
* program_hash0かprogram_hash1のどちらに書くかは、それまでに何度バンクスワップしているかに依存するため、program_hash0かprogram_hash1に書く前にどちらに書くべきか調べる必要がある
* execute areaのuser application全域のSHA1値を求めて、program_hash0かprogram_hash1のうち合致しない方が古いファームウェアのハッシュ値である。そちらは上書きして消して構わない。
* うまくハッシュ値をboot loaderのデータ構造体に保存できれば、リセット後にboot loaderが最終調整して新しいファームウェアで起動してくるはず

# ダウンロードデータフォーマット
* MOTファイルはデバイスに書き込む為の実データ以外のデータ（SHAハッシュ値など）を保持する機構がない
    * コメント的な機能があるようだが、規格で明確になってないので使わない
* ファームウェアアップデート時にファームウェアに対してSHAハッシュ値や署名値を持たせることは常套手段であるが組み込みシステム用のデータフォーマットに適切なものがないため、デファクトスタンダードが定まるか規格がなにか良いのが出てくるまで独自形式(.rsu(renesas secure update))を規定しそれを使用する
* 以下のようなフォーマットとする。
```
sha1 FpndfNBws7duMAk9ehXPsxl82ks=
upconst 102000 AAAAAAAAAAAAAAAAAAAAAA==
upconst 102010 AAAAAAAAAAAAAAAAAAAAAA==
upconst 102020 AAAAAAAAAAAAAAAAAAAAAA==
upconst 102030 AAAAAAAAAAAAAAAAAAAAAA==
upconst 102040 AAAAAAAAAAAAAAAAAAAAAA==
upconst 102050 AAAAAAAAAAAAAAAAAAAAAA==
upconst 102060 AAAAAAAAAAAAAAAAAAAAAA==
upconst 102070 AAAAAAAAAAAAAAAAAAAAAA==
upconst 102080 AAAAAAAAAAAAAAAAAAAAAA==
upconst 102090 AAAAAAAAAAAAAAAAAAAAAA==
upconst 1020a0 AAAAAAAAAAAAAAAAAAAAAA==
upconst 1020b0 AAAAAAAAAAAAAAAAAAAAAA==
upconst 1020c0 AAAAAAAAAAAAAAAAAAAAAA==
upconst 1020d0 AAAAAAAAAAAAAAAAAAAAAA==
```
* 1行1コマンド(必ず改行が最後にくる)で16バイト分固定なのでマイコン側で分解しやすい
* 「コマンド+アドレス+実データのbase64エンコード」でASCIIコードのみのフォーマット
* コマンドは好きに拡張可能
* [MOT形式をRSU形式に変換するツール](https://github.com/renesas-rx/amazon-freertos/tree/master/demos/renesas/tools/mot_file_converter/Renesas%20Secure%20Flash%20Programmer/bin/Debug)を作った
    * Visual Studio (C#) でデバッグ可能
    * 「MOTファイル変換ツール」と呼称
## MOTファイル変換ツール使用方法
1. [exeファイル](https://github.com/renesas-rx/amazon-freertos/tree/master/demos/renesas/tools/mot_file_converter/Renesas%20Secure%20Flash%20Programmer/bin/Debug) を実行する
1. "Firm Update"タブを押す (他の機能はTrusted Secure IPを使った高度なセキュアブート/アップデート機構を使いたい人向け。詳細はTrusted Secure IPドライバのマニュアル参照。[Trusted Secure IPドライバ](https://www.renesas.com/jp/ja/products/software-tools/software-os-middleware-driver/security-crypto/trusted-secure-ip-driver.html)はルネサス問い合わせで入手可能)
1. Encrypt User Program のチェックを外す
1. Select MCU で "RX65N(ROM 2MB)/Secure Bootloader=256KB"を選ぶ
1. User Program File Path にユーザアプリケーションのMOTファイルを指定する。
    * 全体の流れは、[実機動作確認方法](https://github.com/renesas-rx/amazon-freertos/wiki/OTA%E3%81%AE%E6%B4%BB%E7%94%A8#%E5%AE%9F%E6%A9%9F%E5%8B%95%E4%BD%9C%E7%A2%BA%E8%AA%8D%E6%96%B9%E6%B3%95) 参照


# 実機動作確認方法
## 手順まとめ
1. e2 studio でboot_loaderプロジェクトとuser_applicationプロジェクトを読み込みビルド
    * [boot_loaderとuser_application](https://github.com/renesas-rx/amazon-freertos/tree/master/demos/renesas/rx65n-rsk/e2studio/ccrx)
1. user_applicationプロジェクトのリセットベクタ周りのセクション設定をデバッグ用(デフォルト)からブートローダから起動する用に変更する
    * デバッグ用(デフォルト): 0xFFFFFF80=EXEPTVECT, 0xFFFFFFFC=RESETVECT
    * ブートローダから起動する用: 0xFFFBFF80=EXEPTVECT, 0xFFFBFFFC=RESETVECT
1. user_applicationのMOTファイル「aws_demos.mot」をMOTファイル変換ツールで変換する（userprog.rsuに変換される）
    * [MOTファイル変換ツール](https://github.com/renesas-rx/amazon-freertos/tree/master/demos/renesas/tools/mot_file_converter/Renesas%20Secure%20Flash%20Programmer/bin/Debug)
    * [MOTファイル変換ツールの使用方法](https://github.com/renesas-rx/amazon-freertos/wiki/OTA%E3%81%AE%E6%B4%BB%E7%94%A8#mot%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E5%A4%89%E6%8F%9B%E3%83%84%E3%83%BC%E3%83%AB%E4%BD%BF%E7%94%A8%E6%96%B9%E6%B3%95)
1. userprog.rsu をUSBメモリのルートにコピー
1. RX65N RSKのG1CUSB端子とPCを繋ぎ、PCでCOMポートを開きターミナルソフト起動
    * ボーレート: 115200 bps
    * データ: 8bit
    * パリティ: none
    * ストップ: 1bit
    * フロー制御: none
    * 改行コード: CRLF
1. RX65N RSKのJ7を1-2ショート、J16を2-3ショートとする。（USBホスト設定）
1. RX65N RSKにACアダプタで給電する
1. e2 studio でboot_loaderプロジェクトをRX65Nにダウンロードする
1. e2 studio でboot_loaderプロジェクトを実行する
1. ターミナルソフトに以下のようなメッセージが出ることを確認
```
-------------------------------------------------
RX65N secure boot program
-------------------------------------------------
Checking data flash...
data flash(main) hash check...OK
data flash(mirror) hash check...OK
OK
Checking flash ROM status.
status = LIFECYCLE_STATE_BLANK
bank info = 1. (start bank = 0)
start installing user program.
erase bank1 secure boot mirror area...OK
copy secure boot from bank0 to bank1...OK
========== install user program phase ==========
insert USB memory includes "userprog.rsu"
```
11. USBメモリをRX65N RSKのUSB0_1に挿しこむ
1. user_application のインストールが始まる
1. すべてのインストールが終わると再起動して、boot_loader経由でuser_applicationが起動してくる
1. user_applicationにcredential情報が入ってないので、AWS接続に失敗する
1. AWS関連のセットアップは以下参照
    * [デバイスをAWS IoTに登録する](https://github.com/renesas-rx/amazon-freertos/wiki/%E3%83%87%E3%83%90%E3%82%A4%E3%82%B9%E3%82%92AWS-IoT%E3%81%AB%E7%99%BB%E9%8C%B2%E3%81%99%E3%82%8B)
    * [Amazon FreeRTOS 無線による更新](https://docs.aws.amazon.com/ja_jp/freertos/latest/userguide/freertos-ota-dev.html)
1. Amazon FreeRTOS OTAを含めた全体の動作は現在設計中。近日公開予定。
