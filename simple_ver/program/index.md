# プログラム：シンプル版
言語は Arduino です。開発環境は Arduino IDE 使ってください。

マイコンに RP2040-Zero を使うので、Arduino-Pico コアが必要です。インストール方法はプログラムの下の方に記してあります。

## プログラムコード
<pre>
<code>
#include &lt;Joystick.h&gt;

// ============================================================
// RP2040-Zero のピン割り当て
// ============================================================
#define PIN_POT1       26   // ADC0
#define PIN_POT2       27   // ADC1
#define PIN_POT3       28   // ADC2
#define PIN_POT4       29   // ADC3



// ============================================================
// 起動時に取得するセンター位置・基準位置
// ============================================================
int raw1_ct;
int raw2_ct;
int raw3_ct;
int raw4_bottom;

int axis1;
int axis2;
int axis3;
int axis4;

// 元の符号付き軸範囲を、RP2040用Joystickライブラリの
// 0～1023の軸範囲に変換する。
int toHIDAxis(int value, int minValue, int maxValue) {
  int result = map(value, minValue, maxValue, 0, 1023);
  return constrain(result, 0, 1023);
}


void setup() {
  // 10ビットのアナログ読み取り範囲（0～1023）に設定する。
  analogReadResolution(10);


  // USB HIDジョイスティックの初期化。
  Joystick.begin();

  // 起動時の物理的な操作位置を基準値として取得する。
  raw1_ct     = analogRead(PIN_POT1);
  raw2_ct     = analogRead(PIN_POT2);
  raw3_ct     = analogRead(PIN_POT3);
  raw4_bottom     = analogRead(PIN_POT4);
}

void loop() {
  int raw1 = analogRead(PIN_POT1);
  int raw2 = analogRead(PIN_POT2);
  int raw3 = analogRead(PIN_POT3);
  int raw4 = analogRead(PIN_POT4);

  // センター位置・操作範囲の計算
  axis1 = map(raw1, raw1_ct - 100, raw1_ct + 100, -30, 30);
  axis2 = map(raw2, raw2_ct - 50, raw2_ct + 50, -60, 60);
  axis3 = map(raw3, raw3_ct - 100, raw3_ct + 100, -20, 20);
  axis4 = map(raw4, raw4_bottom, raw4_bottom - 160, 127, -127);

  // 軸4の出力範囲制限
  if (axis4 > 127) {
    axis4 = 127;
  }
  if (axis4 < -127) {
    axis4 = -127;
  }

  // RP2040用Joystickライブラリでは、軸の値を0～1023で指定する。
  // 元の符号付き範囲の中央が、およそ512になるように変換する。
  Joystick.X(toHIDAxis(axis1, -30, 30));
  Joystick.Y(toHIDAxis(axis2, -60, 60));
  Joystick.Z(toHIDAxis(axis3, -60, 60));
  Joystick.Zrotate(toHIDAxis(axis4, -127, 127));

  delay(5);
}


</code>
</pre>


## 1. Arduino-Pico コアのインストール

インストールしていない方は、以下の手順でインストールしてください。

Joystick.h単体をインストールするのではなく、Arduino-Picoコアに付属するJoystick機能を使用します。

### ① Arduino IDE の設定を開く

基本設定→ 追加のボードマネージャのURL に以下を追加します。
<pre>
https://github.com/earlephilhower/arduino-pico/releases/download/global/package_rp2040_index.json
</pre>
![add_board_maneg](add_board_maneg.png)

### ② ボードマネージャーからインストール
- ツール → ボード → ボードマネージャー を開く
- pico で検索
- 以下をインストール
    - Raspberry Pi Pico/RP2040/RP2350 by Earle F Philhower, III


公式配布元：[arduino-pico (GitHub)](https://github.com/earlephilhower/arduino-pico?utm_source=chatgpt.com)

## 2. ボードとUSBの設定

Arduino IDE の ツールメニューで設定します。

- ボード
    - Waveshare RP2040 Zero
- USB Stack
	- Pico SDK
- ポート
    - Win / Mac によって表示が変わります
    - 個々の環境によっても変わります。RP2040-Zero をUSBに挿入して出てきたポートを選んでください

※ボード名はインストールしたコアのバージョンによって表示が異なる場合があります。

重要：USB Stack は Pico SDK を選択してください。

Adafruit TinyUSBでは、今回使用する標準Joystickライブラリは利用できません。

## 3. 書き込み

Arduino IDE の通常の書き込みで行えます。

### 初回の書き込み手順

1. Arduino IDEでボードを Waveshare RP2040 Zero に設定する。
2. RP2040-ZeroのBOOTボタンを押し続ける。
3. BOOTボタンを押したままUSBケーブルをPCに接続する。
4. PCに RPI-RP2 というドライブが認識されたらBOOTボタンを離す。
5. Arduino IDEの「ツール」→「ポート」から UF2 Board を選択する。環境によっては UF2 Board と出てこないかもしれませんが、新しく出てきたものを選んでみてください
6. スケッチを書き込む。

### 2回目以降の書き込み

1. USBケーブルでPCに接続する。
2. Arduino IDEの「ツール」→「ポート」からRP2040-Zeroのシリアルポートを選択する。
3. 通常どおり書き込みボタンを押す

初回書き込みが完了すると、以降はUSB接続した状態で通常どおりプログラムを書き込めます。通常、BOOTボタンを押す必要はありません。

※書き込みができなくなった場合は、再度BOOTボタンを押しながらUSB接続することでブートローダーモードに移行できます。

## 4. 動作テスト

![gamepad_tester](gamepad_tester.png)

[Gamepad Tester](https://hardwaretester.com/gamepad) というHPを開いて、コントローラーの軸が動いているか確認してください。

動いてなかったら、ハードウェアかプログラムに何かしら問題があります。

軸が動いているのにゲームに反映されないとしたら、PC側に問題があります。

---
  
## Joystick.h の動作テストをしてみたい

書き込んでもゲームで動作しないかもしれません。問題の切り分けのため簡単な動作テストコードも記しておきます。


### 動作テスト用プログラムコード

下記のプログラムをRP2040-Zeroに書き込みます。これは自動的にコントローラーのX軸を動かすコードです

書き込んだら、[Gamepad Tester](https://hardwaretester.com/gamepad) で自動的にX軸が動いているか確認してください。

<pre>
<code>
#include &lt;Joystick.h&gt;

void setup() {
  Joystick.begin();
}

void loop() {
  Joystick.X(0);
  delay(1000);

  Joystick.X(1023);
  delay(1000);

  Joystick.X(512);
  delay(1000);
}
</code>
</pre>











