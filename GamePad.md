GamePad.js が提供している API です。

- [new GamePads](#new-gamepads)
- [GamePads#active](#gamepadsprototypeactive)
- [GamePads#scan](#gamepadsprototypescan)

## new GamePads

`var pads = new GamePads(connect:Function = null, disconnect:Function = null)` で、ゲームパッドの接続を開始します。

connect にはパッド接続時にコールバックする関数 connect(player:UINT8):void を指定します。省略が可能です。    
player にはプレイヤー番号が格納されています。この値は数値の 0,1,2,3 のいずれかになります。

disconnect にはパッド切断時にコールバックする関数 disconnect(player:UINT8):void を指定します。省略が可能です。

最初に接続されたパッドの情報は pads[0] から取得できます。  

## GamePads.prototype.active

GamePads#active:Boolean は、ゲームパッド接続中に true になります。

## GamePads.prototype.scan

GamePads#scan():void は、ゲームパッドの情報を更新します。

最新の情報は pads.scan() を行った後に pads[n].value と pads[n].edge から取得できます。

```js
var pads = new GamePads();

function gameLoop() {
    if (pads.active) {
        pads.scan();
        if (pads[0]) {
            console.log(JSON.stringify(pads[0].value));
            console.log(JSON.stringify(pads[0].edge));
        }
    }
    requestAnimationFrame(gameLoop);
}
gameLoop();
```

### pads[n].value

`pads[n].value = { U, R, D, L, A, B, X, Y, L1, R1, L2, R2, L3, R3, LSX, LSY, RSX, RSY }` から、接続中のゲームパッドの状態を取得できます。

以下は、キーと値の範囲の対応表です。

例1: `U`  は ニュートラル状態で値が 0 になり、値の範囲は 0 〜 1 です。  
例2: `LSX` は ニュートラル状態で値が 7 になり、値の範囲は 0 〜 14 です。

| KEY | LOW | HIGH | NEUTRAL | ANALOG |                  |
|-----|-----|------|---------|--------|------------------|
| U   | 0   |   1  |    0    |        | D-PAD UP         |
| R   | 0   |   1  |    0    |        | D-PAD RIGHT      |
| D   | 0   |   1  |    0    |        | D-PAD DOWN       |
| L   | 0   |   1  |    0    |        | D-PAD LEFT       |
| A   | 0   |   1  |    0    |        | A BUTTON         |
| B   | 0   |   1  |    0    |        | B BUTTON         |
| X   | 0   |   1  |    0    |        | X BUTTON         |
| Y   | 0   |   1  |    0    |        | Y BUTTON         |
| L1  | 0   |   1  |    0    |        | L1 BUTTON        |
| R1  | 0   |   1  |    0    |        | R1 BUTTON        |
| L2  | 0   |   2  |    0    | ✅     | L2 BUTTON        |
| R2  | 0   |   2  |    0    | ✅     | R2 BUTTON        |
| L3  | 0   |   1  |    0    |        | L3 BUTTON        |
| R3  | 0   |   1  |    0    |        | R3 BUTTON        |
| LSX | 0   |  14  |    7    | ✅     | L STICK X        |
| LSY | 0   |  14  |    7    | ✅     | L STICK Y        |
| RSX | 0   |  14  |    7    | ✅     | R STICK X        |
| RSY | 0   |  14  |    7    | ✅     | R STICK Y        |

- 一部のゲームパッドでは SELECT と START を取得できません
    - NexusPlayer, FC30
- 一部のゲームパッドでは SELECT と START が L3, R3 に割り当てられています
    - FC801,SFC801
- 一部のゲームパッドでは D-PAD で斜めを入力できません(同時押しをサポートしていません)
    - FC30


### pads[n].edge

`pads[n].edge = { U, R, D, L, A, B, X, Y, L1, R1, L2, R2, L3, R3, LSX, LSY, RSX, RSY }` から、前回からの差分情報(Boolean値)を取得できます。変化した場所が true になります。


例1: 前回の `value.U` の値が 0 で 今回の `value.U` の値が 0 なら `edge.U` は false になります。

| 前回の`U`の値 | 今回の`U`値 | edge.U | 状態                     |
|---------|---------|-------|-------------------------|
| 0       | 0       | false | ボタンが押されていない状態が続いている |
| 0       | 1       | true  | ボタンが押された         |
| 1       | 0       | true  | ボタンが離された         |
| 1       | 1       | false | ボタンが押された状態が続いている |

例2: 前回の `value.L2` の値が 0 で 今回の `value.L2` の値が 2 なら `edge.L2` は true になります。
