## Namespace

GamePad オブジェクトは、WebModule 名前空間以下に配置(`WebModule.GamePad`)されています。  

GamePad.js を読み込む前に [`WebModule.publish = true;`](https://github.com/uupaa/WebModule/wiki/WebModule.js) を行うと、
GamePad オブジェクトを [GLOBAL 名前空間以下に直接配置](https://github.com/uupaa/WebModule/wiki/WebModule.js#publish-to-global) できます。


## API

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

- U, R, D, L は D-PAD(十字キー)です。値は 0 or 1 で、押されていると 1 になります。同時押しがありえます
    - 一部のゲームパッド(FC30)では、同時押しができず D-PAD は4方向のみです
- A, B, X, Y は ボタンです。値は 0 or 1 で、押されていると 1 になります
- L1, R1 は ボタンです。値は 0 or 1 で、押されていると 1 になります
- L2, R2 は アナログボタンです。値は 0,1,2 です。押されていないと 0 です
- L3, R3 は ボタンです。値は 0 or 1 です。アナログスティックを押し込むと 1 になります
- LSX, LSY, RSX, RSY は アナログスティックです。値は 0 ~ 14 の15段階です。ニュートラルは 7 です
- SELECT, START は基本的に取得できません    
    - 一部のゲームパッド(FC801,SFC801)では SELECT と START が L3, R3 に割り当てられています


### pads[n].edge

`pads[n].edge = { U, R, D, L, A, B, X, Y, L1, R1, L2, R2, L3, R3, LSX, LSY, RSX, RSY }` から、前回からの差分情報(Boolean値)を取得できます。変化した場所が true になります。

| 前回の値 | 今回の値 | edge | 状態                     |
|---------|---------|-------|-------------------------|
| 0       | 0       | false | ボタンが離された状態が続いている |
| 0       | 1       | true  | ボタンが押された         |
| 1       | 0       | true  | ボタンが離された         |
| 1       | 1       | false | ボタンが押された状態が続いている |

