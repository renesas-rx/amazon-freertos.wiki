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
* 本稿では、以下のようにバンク面を定義する。bank0は実行面(execute area)、bank1はバッファ(temporary area)である。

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

### フラッシュメモリの仕様おさらい: 補足
* このスワップ動作がない場合は、bank0用のファームウェア、bank1用のファームウェアといった形でコンパイル時にどちらのバンク用のファームウェアなのかを識別して管理する必要があった
* 常にexecute area面で実行することを制限にすることで、この管理が不要となる
* デュアルバンク機構は、1チップでファームウェアアップデートを実現するための常套手段である
* 1チップでファームアップデートを実現する場合、新しいイメージを格納しておくためのバッファ領域がチップ内で必要となり、多くの場合はこれまでに説明した通り、「物理メモリ容量の半分をバッファとして使用する」
    * RX65Nは最大2MBのROM容量があるが、ユーザが使用できる量は1MBであることに注意
    * ファームウェアアップデート機能を実現する場合は、この点を最初に認識する必要がある

### ブートローダとファームウェアアップデート機構
* 先述の通り、ファームウェアアップデート機構には以下2大処理が必要である
    1. ブートローダ機構(起動時のファームウェア正当性確認など)
    1. ファームウェアアップデート機構
* ブートローダ動作は、ユーザアプリ起動前に行われる
* ファームウェアアップデート動作は、ユーザアプリが起動中に行われる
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
 |                      |  buffer              |  contents            | <896KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEE0000| bank1
 |                      |  Bootloader(mirror)  |  contents            | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  contents            | <896KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFE0000| bank0
 |                      |  Bootloader          |  contents            | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```

* ブートローダ用の128KBはブート時に実行したい処理に依存するため、ユーザ依存である
* 128KBは相当余裕のある数値であるが、ネットワーク経由の初期ファームロードを考える場合はAmazon FreeRTOSなどのネットワークスタックをブートローダに入れなければならずその場合は不足するかもしれない
* 逆にネットワークロードが不要で、初期ファームウェアのロード時にUARTを使う場合は少ない容量(16KB等)で済む場合もある
* 本稿ではUSBメモリを用いた初期ファームウェアのロードを実現するため、その動作に十分な128KBとした
* この場合、ユーザアプリが使用できるROM容量は896KBとなる。Amazon FreeRTOSはこの896KB側に格納される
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
 |                      |  buffer              |  blank               | <896KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEE0000| bank1
 |                      |  Bootloader(mirror)  |  blank               | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  blank               | <896KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFE0000| bank0
 |                      |  Bootloader          |  blank               | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
2. BootloaderをROMライタで書き込む
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <896KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEE0000| bank1
 |                      |  Bootloader(mirror)  |  blank               | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  blank               | <896KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFE0000| bank0
 |                      |  Bootloader          |  Bootloader          | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
3. Bootloaderを実行し、Bootloader(mirror)をセルフプログラミングでコピー
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <896KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEE0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader(mirror)  | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  blank               | <896KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFE0000| bank0
 |                      |  Bootloader          |  Bootloader          | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
4. Bootloaderのロード機能を使用し、temporary areaにinitial firmwareを書き込む
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  initial firmware    | <896KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEE0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader(mirror)  | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  blank               | <896KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFE0000| bank0
 |                      |  Bootloader          |  Bootloader          | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
5. Bootloaderがtemporary areaのinitial firmwareが正しいことを検証する
6. ソフトウェアリセットを発行し、バンクスワップする
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <896KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEE0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader          | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  initial firmware    | <896KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFE0000| bank0
 |                      |  Bootloader          |  Bootloader(mirror)  | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
7. bank0に再配置されたBootloader(mirror)がbank0に再配置されたtemporary areaにあるinitial firmwareが正しいことを検証する
8. FAWとFSPRによって、Bootloader(mirror), user application, Bootloaderにロックをかける。フラッシュAPIのR_FLASH_Control()でできる。
9. Bootloader(mirror)がinitial firmwareにジャンプする（initial firmwareが起動する）
10. initial firmwareがtemporary areaにnext firmwareを書き込む
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  next firmware       | <896KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEE0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader          | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  initial firmware    | <896KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFE0000| bank0
 |                      |  Bootloader          |  Bootloader(mirror)  | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
11. initial firmwareがtemporary areaのnext firmwareが正しいことを検証する
12. ソフトウェアリセットを発行し、バンクスワップする
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  initial firmware    | <896KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEE0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader          | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  next firmware       | <896KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFE0000| bank0
 |                      |  Bootloader          |  Bootloader(mirror)  | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
13. bank0に再配置されたBootloaderがbank0に再配置されたnext firmwareが正しいことを検証し、bank1に残っているinitial firmwareを消去する <ロールバック禁止はセキュリティ要件であるので、セキュリティを気にしない場合は古いファームウェアを残しておいてもよいが非推奨>
```
 +----------------------+----------------------+----------------------+ 0xFFE00000-
 |                      |  buffer              |  blank               | <896KB>   |
 |  temporary area      +----------------------+----------------------+ 0xFFEE0000| bank1
 |                      |  Bootloader(mirror)  |  Bootloader          | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFF00000-
 |                      |  user application    |  next firmware       | <896KB>   |
 |  execute area        +----------------------+----------------------+ 0xFFFE0000| bank0
 |                      |  Bootloader          |  Bootloader(mirror)  | <128KB>   |
 +----------------------+----------------------+----------------------+ 0xFFFFFFFF-
```
14. Bootloaderが次期ファームウェアにジャンプする（next firmwareが起動する）
15. 以下繰り返し

## RX65Nでの実装方針(要件との照らし合わせ)
1. ブートローダは不揮発性メモリに格納され、上書きできてはいけない
    * 不揮発性メモリに格納される：OK
    * 上書きできてはいけない：OK。
        * 0xFFEE0000-0xFFFFFFFF を Flash Access Window でセルフプログラミング禁止にしておけば良い
        * さらに、Flash Access Window レジスタの書き換えを禁止する、FSPR (アクセスウィンドウプロテクトビット)をセットすれば buffer 以外が書き換え禁止になる。
        * この設定を行うと、そのチップはブランク状態に戻せなくなるので要注意

```
 +----------------------+----------------------+ 0xFFE00000+--------+---------------+
 |                      |  buffer              | <896KB>   |        | not protected |
 |  temporary area      +----------------------+ 0xFFEE0000| bank1  +---------------+
 |                      |  Bootloader(mirror)  | <128KB>   |        |               |
 +----------------------+----------------------+ 0xFFF00000+--------+               |
 |                      |  user application    | <896KB>   |        | protected     |
 |  execute area        +----------------------+ 0xFFFE0000| bank0  |               |
 |                      |  Bootloader          | <128KB>   |        |               |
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

