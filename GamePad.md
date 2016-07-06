## Namespace

Spec exists into the WebModule namespace.
see: [publish to global](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global)

## API

GamePad.js が提供している API です。

- [new GamePad](#new-gamepad)
- [GamePad#connected](#gamepadsprototypeconnected)
- [GamePad#input](#gamepadsprototypeinput)
- [GamePad.KEYS](#gamepadkeys)

## new GamePad

`var pad = new GamePad(**connect**:Function = null, **disconnect**:Function = null)` で、ゲームパッドの接続を開始します。

**connect** にはパッド接続時にコールバックする関数 connect(**player**:UINT8):void を指定します。省略が可能です。    
**player** にはプレイヤー番号が格納されています。この値は数値の 0,1,2,3 のいずれかになります。

**disconnect** にはパッド切断時にコールバックする関数 disconnect(**player**:UINT8):void を指定します。省略が可能です。

最初に接続されたパッドの情報は pad[0] から取得できます。  

## GamePad.prototype.connected

GamePad#connected:Boolean は、ゲームパッド接続中に true になります。

## GamePad.prototype.input

GamePad#input():void は、ゲームパッドから情報を取得します。

最新の情報は pad.input() を行った後に pad[n].values と pad[n].diffs から取得できます。

- n には 0 〜 3 の値が入ります
- values は Uint8Array(22) の配列です。現在の値が格納されています。
    - `pad[n].values[GAMEPAD_KEY_U]` には 十字キーの上の情報が格納されています
- diffs は Uint8Array(22) の配列です。前回の pad.input() からの差分情報が格納されています。
    - `pad[n].diffs[GAMEPAD_KEY_U]` には 十字キーの上の情報が格納されています

```js
var pad = new GamePad();

function gameLoop() {
    if (pad.connected) {
        pad.input();
        if (pad[0]) {
            console.log(JSON.stringify(pad[0].values));
            console.log(JSON.stringify(pad[0].diffs));
        }
    }
    requestAnimationFrame(gameLoop);
}
gameLoop();
```

### pad[n].values

`pad[n].values = new Uint8Array([U, R, D, L, A, B, C, X, Y, Z, L1, R1, L3, R3, S1, S2, LX, LY, RX, RY, L2, R2
])` から、接続中のゲームパッドの状態を取得できます。

- U, R, D, L は D-PAD(十字キー)です。値は 0 or 1 で、押されていると 1 になります
    - 斜め方向を入力できないゲームパッドも存在します
- A, B, C, X, Y, Z は デジタルボタンです。値は 0 or 1 で、押されていると 1 になります
    - C と Z は一部のゲームパッドでのみ入力可能です
- L1, R1 は デジタルボタンです。値は 0 or 1 で、押されていると 1 になります
- L2, R2 は アナログボタンです。値は 0 〜 14 です。ニュートラルは 0 です
    - デジタルボタンの場合もあります。その場合の値は 0 or 1 で、押されていると 1 になります
- L3, R3 は デジタルボタンです。値は 0 or 1 です。アナログスティックを押し込むと 1 になります
- LX, LY, RX, RY は アナログスティックです。値は 0 〜 7 〜 14 の15段階です。ニュートラルは 7 です
- S1, S2 は SELECT, START や SHARE, OPTIONS などのゲームパッド特有のボタンの情報を取得できます    

### pad[n].diffs

`pad[n].diffs = new Uint8Array([U, R, D, L, A, B, C, X, Y, Z, L1, R1, L3, R3, S1, S2, LX, LY, RX, RY, L2, R2
])` から、前回からの差分情報(Boolean値)を取得できます。変化した場所が true になります。

| 前回の値 | 今回の値 | diff value | 状態                     |
|---------|---------|-------|-------------------------|
| 0       | 0       | false | ボタンが離された状態が続いている |
| 0       | 1       | true  | ボタンが押された         |
| 1       | 0       | true  | ボタンが離された         |
| 1       | 1       | false | ボタンが押された状態が続いている |

## GamePad.KEYS

pad[n].values と pad[n].diffs の Uint8Array(22) と対応したキーマップ(番号)です。

WebModule.publish = true; 環境では、これらの値は `global.GAMEPAD_KEY_U` としてもアクセスできます。

```js
GamePad.KEYS = {
    // --- D-PAD ---
    "GAMEPAD_KEY_U":     0,
    "GAMEPAD_KEY_R":     1,
    "GAMEPAD_KEY_D":     2,
    "GAMEPAD_KEY_L":     3,
    // --- DIGITAL ---
    "GAMEPAD_KEY_A":     4,
    "GAMEPAD_KEY_B":     5,
    "GAMEPAD_KEY_C":     6,
    "GAMEPAD_KEY_X":     7,
    "GAMEPAD_KEY_Y":     8,
    "GAMEPAD_KEY_Z":     9,
    "GAMEPAD_KEY_L1":   10,
    "GAMEPAD_KEY_R1":   11,
    "GAMEPAD_KEY_L3":   12,
    "GAMEPAD_KEY_R3":   13,
    "GAMEPAD_KEY_S1":   14,
    "GAMEPAD_KEY_S2":   15,
    // --- ANALOG ---
    "GAMEPAD_KEY_LX":   16,
    "GAMEPAD_KEY_LY":   17,
    "GAMEPAD_KEY_RX":   18,
    "GAMEPAD_KEY_RY":   19,
    "GAMEPAD_KEY_L2":   20,
    "GAMEPAD_KEY_R2":   21,
};
```
