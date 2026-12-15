# AnimacySwarmRobotics（M5swarm）

群ロボットの勉強のために、5cm角のロボットを作るプロジェクトです。赤外線での近距離通信もできる設計にしています。

2021年に作者のブログで連載し、M5Stack Japan Creativity Contest 2021 に「M5swarm」として応募しました。このリポジトリには、そのときの KiCad 基板データと、M5Stack と足回り基板のプログラム、PC 側の Python スクリプトが入っています。

> この README は、2026年にプロジェクトを再開するため、リポジトリの中身と作者ブログの記事から書き起こしたものです。ビルドや実機での確認はしていません。確かめていない事項には「未確認」と書いています。

## 概要

- **何を作ったか**: M5Stack を載せて走らせる 5cm 角の足回りモジュールと、それを複数台まとめて動かす簡単なデモです。足回りには小型 DC モータを4つ、45度ずつ傾けて「擬似オムニホイール」のように並べ、その場で向きを変えずに XY 方向へ動けるようにしています。
- **狙い**: Maker に広く普及した M5Stack を群ロボットに使えるようにして、群ロボットの学習や開発の敷居を下げることです。M5Stack は液晶に AR マーカを表示できること、無線を内蔵していること、約5cm角で小さいことから、群ロボットの学習に向いていると作者は書いています（[コンテスト応募記事](https://ume-boshi.hatenablog.jp/entry/2021/09/14/083000)）。
- **制御方式（コンテスト版）**: PC が全体を管理する中央集中型です。天井側の Web カメラで各機体の液晶に出した AR マーカを読み取り、位置と向きを求めます。そのうえで、PC から Wi-Fi 経由の HTTP で各機体に移動命令を送ります。
- **「animacy」の意味づけ**: リポジトリ名にある「Animacy」の意図は、ブログ記事にもリポジトリにも明記がありません（未確認）。関連しそうな記述として、作者は「生き物感」を感じさせる作品に惹かれること、自身も生き物感に焦点を当てた研究をしていることを書いています（[Maker Faire Kyoto 2021 の記事](https://ume-boshi.hatenablog.jp/entry/2021/05/03/080000)）。また、ポートフォリオにはアニマシー知覚を扱った研究発表が載っています。ただし、群ロボットとアニマシーを結びつけた説明は見つかっていません。

## 構成

```
.
├── animacySwarmRoboticsPCB/   KiCad 5 の基板プロジェクト
│   ├── animacySwarmRobotics.sch   ルートシート（ESP32、赤外線受信、センサ類）
│   ├── motorBase.sch              下位シート：足回り基板（ATmega328P-AU、モータドライバ）
│   ├── ws2812B.sch                下位シート：フルカラー LED（WS2812B ×4）
│   ├── animacySwarmRobotics.kicad_pcb  基板レイアウト（複数基板を1枚に面付け）
│   ├── M5swarm/ , M5swarm.zip     ガーバーとドリルデータ（2021-04-21 出力）
│   └── animacySwarmRobotics.wrl   3D モデル（VRML 出力）
├── programs/
│   ├── M5swarm_Display/   M5Stack 用：Wi-Fi の HTTP 命令で動かす版 ＋ PC 側 Python
│   ├── M5swarm_Blynk/     M5Stack 用：Blynk（Bluetooth）でラジコン操作する版
│   ├── M5swarm_bottom/    足回り基板（ATmega328P）用：SPI で命令を受けてモータを回す
│   └── motorDriver/       空のスケッチ（中身なし）
└── LICENSE                MIT License
```

## ハードウェア

### 全体の構成（ブログ記事より）

コンテスト版は3層構造です（[コンテスト応募記事](https://ume-boshi.hatenablog.jp/entry/2021/09/14/083000)）。

1. 最上段: M5Stack
2. 中段: M5Stack と互換性のある自作基板
3. 最下段: モータ駆動用の足回り基板

電源は M5Stack 側とモータ側で分けていて、3.7V の LiPo バッテリーを2つつなぐ構成です。

### 足回り基板（`motorBase.sch`）

回路図から読み取れる主な部品は次のとおりです。

| 部品 | 回路図上の名前 | 用途 |
| --- | --- | --- |
| マイコン | ATmega328P-AU | モータ制御。M5Stack から SPI で命令を受ける |
| モータドライバ | LV8548MC ×2 | 1個で2モータ、計4モータ |
| フォトカプラアレイ | TLP293-4 ×2 | マイコン側とモータ側の電源を分離 |
| レギュレータ | AMS1117-3.3 | 3.3V 降圧 |
| 半固定抵抗 | R_POT ×2 | パラメータ調整用（`POT1`/`POT2`） |
| 水晶 | Crystal | クロック。16MHz への変更には回路変更が要るとブログに記載 |

- 基板サイズは 5cm × 5cm です（[基板設計編](https://ume-boshi.hatenablog.jp/entry/2021/11/28/083000)）。
- モータは超小型 DC モータ（3V、90mA、44000RPM、長軸タイプ）とブログにあります（[ケース設計の記事](https://ume-boshi.hatenablog.jp/entry/2021/05/08/201826)）。
- 2相エンコーダ用のピンがありますが、作者は「4本のエンコーダ用ピンは不要だった、マウス用イメージセンサの方が良かった」と振り返っています。
- ATmega328P の PWM 出力は6本しかなく、4モータに必要な8本に足りませんでした。そのため、プログラムではソフトウェア PWM で回しています。

### ESP32 基板・センサ類（`animacySwarmRobotics.sch`）

ルートシートには次の部品があります。ブログの「群ロボット用基板」「ベース基板（ESP32）」にあたる回路と考えられますが、コンテスト版の M5Stack 構成で、どの部分が実際に使われたかは未確認です。

- ESP32（ESP-WROOM-32）、USB-シリアル CP2104、USB Type-C
- LiPo 充電 IC MCP73855T-I、AMS1117-3.3
- 9軸センサ BNO085
- 赤外線リモコン受信モジュール OSRB38C9AA ×4（四隅）と NPN トランジスタ ×8、LED ×5
- WS2812B ×4（`ws2812B.sch`）
- DIP スイッチ（個体番号の設定用とブログに記載）、microSD、スピーカ、サーボ用ピン ×2、Grove コネクタ

### 赤外線通信

- 赤外線リモコン受信モジュールを使った近距離通信を想定していました。試したところ感度が高すぎ、手で覆っても受信できてしまいました。そこで、データシートにあるノイズ対策回路（100Ω、47kΩ、0.1µF）に組み直しています（[赤外線通信の記事](https://ume-boshi.hatenablog.jp/entry/2021/05/09/223349)）。
- 遠くの機体の信号を拾わないよう、Kilobot にならって素子を床側に向け、床の反射で通信する方針にしました。拡散反射の影響は確かめていません。
- このリポジトリのプログラムには、赤外線通信の処理はありません。

### 基板データ

- KiCad 5.1.5 で作成しています（`animacySwarmRobotics.kicad_pcb` のヘッダ）。
- シンボルは `ume-boshi:` と `akizukit:` の自作ライブラリを使っています。ライブラリ本体はリポジトリに入っていません（`sym-lib-table` は作者 PC の Dropbox 上のパスを指し、無効化されています）。回路図を開くだけなら `animacySwarmRobotics-cache.lib` で表示できる見込みですが、未確認です。
- 筐体は Fusion 360 で設計しました。筐体のデータはこのリポジトリにありません。

## ソフトウェア

### 通信プロトコル（M5Stack → 足回り基板、SPI）

M5Stack（ESP32 の VSPI、SS = GPIO5、1MHz、MODE0）から、1バイトずつ「コマンド文字＋値」を送ります。

| コマンド | 値 | 意味 |
| --- | --- | --- |
| `'d'` | 0〜179 | 進む方向。角度 ÷ 2 の値 |
| `'s'` | 10 + 速度（速度は 0〜10） | 進む速さ |
| `'r'` | 1 = 時計回り、2 = 反時計回り | その場で回転 |

足回り側は命令を受けてから 250ms で止まります。そのため、送る側は命令を送り続ける必要があります。

### `programs/M5swarm_Display/M5swarm_Display.ino`（M5Stack、Wi-Fi 版）

- M5Stack を Wi-Fi のステーションとしてつなぎ、ポート 80 で HTTP を受けます。`/UP/`、`/DOWN/`、`/LEFT/`、`/RIGHT/`、`/CLK/`、`/UNCLK/` を受けると、上の SPI 命令を足回りに送ります。
- ボタン A/B/C で、液晶に AR マーカを描きます（`fillRect` で4種類）。
- 使っているもの: `M5Stack.h`、`SPI.h`、`WiFi.h`、`ESPmDNS.h`

### `programs/M5swarm_Blynk/M5swarm_Blynk.ino`（M5Stack、Blynk 版）

- Blynk の Bluetooth 直結（`BlynkSimpleEsp32_BT.h`、`BLYNK_USE_DIRECT_CONNECT`）で、スマホのジョイスティックから1台を操作します。V1 が移動、V0 が回転です。
- 方向の値がコマンド文字（`'d'`、`'s'`、`'r'`）と重なったときは、値を1つずらして避けています（76〜78行）。
- このフォルダには、ほぼ同じ内容の `M5swarm_Display.ino` も入っています（後述の課題を参照）。

### `programs/M5swarm_bottom/M5swarm_bottom.ino`（足回り基板、ATmega328P）

- SPI スレーブとして、割り込み（`ISR(SPI_STC_vect)`）で命令を受けます。
- 方向と速度から前後左右のモータ出力を計算し、ソフトウェア PWM で4モータを回します。

### `programs/motorDriver/motorDriver/motorDriver.ino`

- 空のテンプレートです。1行目に未完成の `#define` があります。

### `programs/M5swarm_Display/swarm_robotics.py`（PC 側）

1. Web カメラの映像から、MediaPipe Hands で手を検出します。
2. 親指と人差し指の先をつまむと、その位置を目標地点にします。
3. ArUco マーカ（`DICT_4X4_1000`、ID 0〜3）で各機体の位置と向きを求めます。
4. 目標地点への向きに応じて、各機体の IP アドレスへ `UP`/`DOWN`/`LEFT`/`RIGHT` の HTTP 命令を送ります。
5. 映像を `output.avi` に保存します。ESC キーで終了します。

- 使っているもの: `opencv`（`cv.aruco` を使うので contrib 版が要る見込み）、`numpy`、`mediapipe`、`requests`
- 機体の IP アドレスは `192.168.11.{7,9,10,11}` と決め打ちです。
- RealSense（`pyrealsense2`）を使う処理が残っていますが、呼び出しはコメントアウトされています。

### `programs/M5swarm_Display/a.py`

- MediaPipe Pose（姿勢推定）のデモスクリプトです。群ロボットの制御には使っていません。

### 書き込みに要る環境

| 対象 | ボード定義 | ライブラリなど | 状態 |
| --- | --- | --- | --- |
| M5Stack（Display / Blynk） | Arduino の ESP32 コア `espressif:esp32:m5stack-core-esp32`（`.vscode/arduino.json`）。設定は FlashMode=qio、FlashFreq=80、UploadSpeed=921600 | M5Stack ライブラリ（`M5Stack.h`）、Blynk ライブラリ（Blynk 版のみ） | ライブラリとコアのバージョンは未確認。VS Code の Arduino 拡張で開発していた形跡がある |
| 足回り基板（ATmega328P-AU） | ブログでは、ボードに「Arduino Pro or Pro Mini」、プロセッサに「ATmega328P (5V, 16 MHz)」を選んでブートローダを書き込んだとある | 標準の `SPI.h` のみ | 書き込みには Arduino as ISP（Uno 互換機）と FT232RL を使ったとブログにある。実際のクロック設定との整合は未確認 |
| PC 側 Python | ― | `opencv-contrib-python`、`numpy`、`mediapipe`、`requests` | Python とライブラリのバージョンは未確認 |
| 基板 | KiCad 5.1.5 | 自作シンボル・フットプリントのライブラリ（リポジトリ外） | 新しい KiCad で開けるかは未確認 |

- このリポジトリには PlatformIO の設定（`platformio.ini`）はありません。
- Wi-Fi 版と Blynk 版は、接続情報をソースに直接書く作りです。再開するときは、自分の環境の値に書き換えてください。

## ブログ記事・関連リンク

作者ブログ「机上の空論主義者」（https://ume-boshi.hatenablog.jp/）の「群ロボット」カテゴリなどから集めたものです。

| 日付 | 記事 | 内容 |
| --- | --- | --- |
| 2021-01-22 | [【ESP32】小型擬似オムニロボットを自作したよ:)](https://ume-boshi.hatenablog.jp/entry/2021/01/22/080000) | 前身の試作機。4モータを45度に配置、DRV8835 とフォトカプラで電源を分離 |
| 2021-05-02 | [【ESP32, ATMEGA382】swarm robotics勉強用基板を作成したよ :)](https://ume-boshi.hatenablog.jp/entry/2021/05/02/080000) | 基板の設計意図と部品選定（赤外線、BNO085、WS2812B、LiPo 充電、DIP スイッチ） |
| 2021-05-03 | [Maker Faire Kyoto 2021お気に入り作品](https://ume-boshi.hatenablog.jp/entry/2021/05/03/080000) | 5cm 角の機体を群ロボット化していることと、「生き物感」への関心 |
| 2021-05-04 | [群ロボットの基礎知識や分類、通信周りを勉強したので、絵付きでまとめてみた](https://ume-boshi.hatenablog.jp/entry/2021/05/04/080000) | 群ロボットの分類と通信方式の調査 |
| 2021-05-08 | [群ロボット勉強用機体のケースを設計試作した](https://ume-boshi.hatenablog.jp/entry/2021/05/08/201826) | Fusion 360 で設計した筐体と、使ったモータ |
| 2021-05-09 | [赤外線通信が高感度過ぎた。群ロボットの通信素子の設置方向を検討。](https://ume-boshi.hatenablog.jp/entry/2021/05/09/223349) | 赤外線受信の感度対策と、素子を床側に向ける方針 |
| 2021-05-10 | [群ロボットの位置取得方法](https://ume-boshi.hatenablog.jp/entry/2021/05/10/221750) | 位置取得手法の比較（AR マーカ、近接センサ、Outside-in など） |
| 2021-05-16 | [小型擬似オムニロボットのBlynkのBTラジコン対応](https://ume-boshi.hatenablog.jp/entry/2021/05/16/201331) | Blynk を Bluetooth 接続に切り替えた経緯（Blynk 版の元） |
| 2021-05-22 | [ひたすら基板実装するマン](https://ume-boshi.hatenablog.jp/entry/2021/05/22/232343) | 1台分の基板実装と、通信基板の実装ミス |
| 2021-09-14 | [【M5swarm】群ロボットの作品をM5Stack Contest 2021に応募しました！](https://ume-boshi.hatenablog.jp/entry/2021/09/14/083000) | M5swarm の全体像、デモ、今後の課題 |
| 2021-11-28 | [【ATMEGA328P-AU】M5Stackで4つのモータを動作できる基板を作成した件【基板設計編】](https://ume-boshi.hatenablog.jp/entry/2021/11/28/083000) | 足回り基板の設計と反省点 |
| 2021-12-06 | [【M5swarm】安い小型マイコンを使ったオリジナルArduinoボード環境の作りかた](https://ume-boshi.hatenablog.jp/entry/2021/12/06/080000) | ATmega328P-AU へのブートローダ書き込み手順 |

そのほかのリンク:

- ProtoPedia「M5swarm」: https://protopedia.net/prototype/2534
- 紹介動画（YouTube）: https://youtu.be/1w1o1F--VoI
- inventHub（初期のプロジェクト置き場）: https://inventhub.io/c/umeboshi/StudySwarmRobotics/tree/default

## 未完の点・再開するときの課題

### ビルドと設定

- [ ] **Blynk 版のフォルダに .ino が2つある**: `programs/M5swarm_Blynk/` には `M5swarm_Blynk.ino` と `M5swarm_Display.ino` があり、中身はほぼ同じです（16行目の空白だけが違う）。Arduino IDE はフォルダ内の .ino を1つにまとめるので、`setup`、`loop`、`auth` などが二重定義になり、ビルドが通らない見込みです（未確認）。また、`.vscode/arduino.json` の `sketch` が `M5swarm_Display.ino` を指しています。
- [ ] **接続情報をソースから外す**: `programs/M5swarm_Display/M5swarm_Display.ino` の 16〜17行目と、`programs/M5swarm_Blynk/*.ino` の 11行目には、接続用の値が直接書かれています。設定ファイルに分けて `.gitignore` に入れる必要があります。すでに git の履歴にも残っています。
- [ ] **`motorDriver.ino` を整理する**: `programs/motorDriver/motorDriver/motorDriver.ino` は空のテンプレートで、1行目の `#define` が未完成のためビルドできません。消すか中身を書くか決める必要があります。
- [ ] **開発環境を記録する**: ESP32 コア、M5Stack ライブラリ、Blynk ライブラリのバージョンがどこにも残っていません。PlatformIO に移して `platformio.ini` で固定するか、使ったバージョンを書き残す必要があります。根拠: `programs/*/.vscode/arduino.json` にはボード名しかない。
- [ ] **Blynk 版を今も使えるか確かめる**: `BlynkSimpleEsp32_BT.h` と `BLYNK_USE_DIRECT_CONNECT` は旧版 Blynk の API に見えます。現行の Blynk とアプリで同じ方法が使えるかは未確認です。根拠: `programs/M5swarm_Blynk/M5swarm_Blynk.ino` の 4〜6行目。
- [ ] **足回り基板の書き込み設定を確かめる**: ブログでは「Pro Mini（5V, 16MHz）」で書き込んだとあります。一方で、基板の水晶は 16MHz への変更に回路変更が要るとされ、電源は 3.3V 系です。実際のクロックとボード設定が合っているか確かめる必要があります。根拠: [基板設計編](https://ume-boshi.hatenablog.jp/entry/2021/11/28/083000)、[ブートローダの記事](https://ume-boshi.hatenablog.jp/entry/2021/12/06/080000)。

### 足回り基板のプログラム（`programs/M5swarm_bottom/M5swarm_bottom.ino`）

- [ ] **割り込みの中でシリアル出力している**: 92〜94行目で `Serial.print` を呼んでいます。割り込み処理を遅らせ、SPI の取りこぼしにつながるおそれがあります。
- [ ] **速度が大きいとモータが止まる**: 104行目で速度に √2 を掛けるため、最大で約14になります。155〜156行目は、成分が10を超えると制限値にせず 0 にしてしまいます。そのため、斜め以外の方向で最高速を出すとモータが止まる可能性があります（未確認）。
- [ ] **回転命令の値が角度として計算されている**: 118行目で、回転方向の値（1 または 2）を角度に変換しています。実際の回転は 162〜173行目で `recvR` を直接見ているので、118行目は不要に見えます。
- [ ] **コマンド文字と値が重なる**: `'d'`（100）、`'s'`（115）、`'r'`（114）と同じ値の方向や速度は、コマンドとして解釈されます。Blynk 版では値をずらして避けています（`M5swarm_Blynk.ino` の 76〜78行目）が、プロトコルとしては未解決です。ヘッダバイトとチェックサムを持つ形式にするか検討が要ります（`M5swarm_bottom.ino` の 77〜85行目）。
- [ ] **エンコーダが使われていない**: エンコーダのピンは 17〜20行目でコメントアウトされ、「×」が付いています。移動のフィードバック制御がなく、作者も動きのぎこちなさを課題に挙げています。根拠: [コンテスト応募記事](https://ume-boshi.hatenablog.jp/entry/2021/09/14/083000)。
- [ ] **ソフトウェア PWM が粗い**: 235〜239行目の PWM は、`delay(1)` を挟んだ10段階です（182〜196行目）。前輪と後輪を交互に駆動しています。PWM 本数の不足は基板側の問題です。根拠: [基板設計編](https://ume-boshi.hatenablog.jp/entry/2021/11/28/083000)。

### M5Stack 側のプログラム

- [ ] **Wi-Fi につながるまで止まる**: `M5swarm_Display.ino` の 47〜51行目は、Wi-Fi につながるまで待ち続け、画面にも何も出しません。
- [ ] **HTTP 処理が素朴**: `M5swarm_Display.ino` の 120〜240行目は、1件ずつ同期で処理する手書きのサーバです。複数台へ連続で命令を送ると遅れる可能性があります（未確認）。
- [ ] **AR マーカと PC 側の ID の対応を確かめる**: `M5swarm_Display.ino` の 73〜113行目では、マーカを `fillRect` で手描きしています。この図形が `DICT_4X4_1000` の ID 0〜3 に当たるかは未確認です。

### PC 側のスクリプト（`programs/M5swarm_Display/swarm_robotics.py`）

- [ ] **IP アドレスが決め打ち**: 65行目の `IP_tail = [7,9,10,11]` と、370行目の `192.168.11.` が直接書かれています。設定ファイルや mDNS に移す必要があります。
- [ ] **HTTP にタイムアウトがない**: 14〜22行目の `requests.get` にはタイムアウトがありません。機体が落ちていると、ループ全体が止まる可能性があります。
- [ ] **録画のサイズが映像と合っていない**: 312行目の `VideoWriter` は (240, 320) です。一方、212行目で縮小した映像は 320×240 です。リポジトリにある `output.avi` は約 5.6KB しかなく、録画できていない可能性があります（未確認）。
- [ ] **新しいライブラリで動くか確かめる**: 315〜322行目は旧来の `aruco.detectMarkers` を使っています。新しい OpenCV で API が変わっていないか確かめる必要があります。126行目の `mp.solutions.hands` も同様です（未確認）。
- [ ] **不要な処理と名前を整理する**: RealSense の処理（6行目、135〜173行目付近）と、クラス名 `getHandDepth` が残っています。102行目にも「TODO：不要なので消していいか確認する」とあります。
- [ ] **`a.py` を整理する**: `programs/M5swarm_Display/a.py` は Pose のデモで、群ロボットとの関係がありません。消すか別の場所へ移すか決める必要があります。

### 基板

- [ ] **基板と回路図が対応しているか確かめる**: `animacySwarmRobotics.kicad_pcb` とガーバー（`M5swarm/`）の最終更新は 2021-04 です。一方、回路図（`*.sch`）は 2021-05 と 2021-11 のコミットでも変更されています。今の回路図と基板が一致しているかは未確認です。根拠: `git log`（07f60c6、4c8f8f8、759cbd8）。
- [ ] **自作ライブラリを入れる**: `ume-boshi`、`akizukit` のシンボルとフットプリントがリポジトリにありません。`sym-lib-table` は作者 PC の Dropbox 上のパスを指しています。プロジェクト内にライブラリを置く必要があります。
- [ ] **ブログで挙がった基板の改善点を反映する**: デバッグ用 LED がない、ATmega328P のリセット（29番ピン）を書き込み用に引き出していない、PWM ピンの割り当て、水晶の選定、エンコーダ用ピンが多すぎる、の5点です。根拠: [基板設計編](https://ume-boshi.hatenablog.jp/entry/2021/11/28/083000)、[ブートローダの記事](https://ume-boshi.hatenablog.jp/entry/2021/12/06/080000)。
- [ ] **通信基板の実装ミスが直ったか確かめる**: 1台目の通信基板に実装ミスがあったとブログにあります。直したかどうかは記録がありません。根拠: [基板実装の記事](https://ume-boshi.hatenablog.jp/entry/2021/05/22/232343)。
- [ ] **不要なファイルを整理する**: `*.sch-bak`、`*.bkp!`、`*.kicad_pcb-bak`、`fp-info-cache`、`animacySwarmRobotics.wrl`（約27万行）、`programs/M5swarm_Display/output.avi` が入っています。`.gitignore` に入れるか検討が要ります。

### 群ロボットとしての機能（未実装）

- [ ] **赤外線での近距離通信**: 受信モジュールは4つ載せていますが、プログラムがありません。床の反射を使う配置で届く距離を測り、受信側の抵抗値を調整する必要があります。根拠: [赤外線通信の記事](https://ume-boshi.hatenablog.jp/entry/2021/05/09/223349)、[コンテスト応募記事](https://ume-boshi.hatenablog.jp/entry/2021/09/14/083000)。
- [ ] **カメラなしで位置関係をつかむ**: 今は天井カメラと AR マーカに頼る中央集中型です。分散制御に移るには、機体どうしの相対位置を知る方法が要ります。根拠: [位置取得の記事](https://ume-boshi.hatenablog.jp/entry/2021/05/10/221750)、[コンテスト応募記事](https://ume-boshi.hatenablog.jp/entry/2021/09/14/083000)。
- [ ] **載せたセンサと LED を使う**: BNO085、WS2812B、DIP スイッチによる個体番号の設定を、プログラムで使っていません。根拠: `animacySwarmRobotics.sch`、`ws2812B.sch`、[基板の記事](https://ume-boshi.hatenablog.jp/entry/2021/05/02/080000)。
- [ ] **ブログで挙げた今後の課題**: 移動性能の向上（加工精度とフィードバック制御）、位置取得手法の比較検証、Haptic Swarm Robot のような振る舞い、隊列移動。根拠: [コンテスト応募記事](https://ume-boshi.hatenablog.jp/entry/2021/09/14/083000)。
- [ ] **「Animacy」の狙いを言葉にする**: リポジトリ名の「Animacy」が何を目指すのか、記録がありません。再開する前に、狙いを README に書き足す必要があります。

## ライセンス

MIT License（`LICENSE` を参照）。
