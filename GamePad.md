GamePad.js が提供している API です。

- [new GamePads](#new-gamepads)
- [GamePads#active](#gamepadsprototypeactive)
- [GamePads#scan](#gamepadsprototypescan)

## new GamePads

`var pads = new GamePads(connect:Function = null, disconnect:Function = null)` で、ゲームパッドの接続を開始します。

最初に接続されたパッドは pads[0] にアサインされます。  
パッドの情報は pads.scan() を行った後に、pads[0].value や pads[0].edge を通じて取得できます。

connect にはパッド接続時にコールバックする関数 connect(player:UINT8):void を指定します。player にはプレイヤー番号が格納されています。この値は数値の 0,1,2,3 のいずれかになります。

disconnect にはパッド切断時にコールバックする関数 disconnect(player:UINT8):void を指定します。

## GamePads.prototype.active

GamePads#active:Boolean は、パッドが1つでも接続中なら true になります。

## GamePads.prototype.scan

GamePads#scan():void は、ゲームパッドの情報を最新の状態に更新します。

scan() 実行後に、pads[n].value や pads[n].edge を通じてゲームパッドの情報を取得できます。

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

`pads[n].value = { U,R,D,L,A,B,X,Y,L1,R1,L2,R2,L3,R3,LSX,LSY,RSX,RSY }` から、最初に接続したパッドの状態を取得できます。

- U,R,D,L は D-PAD(十字キー)です。値は 0 or 1 で、押されていると 1 になります
- A,B,X,Y,L1,R1 は ボタンです。値は 0 or 1 で、押されていると 1 になります
- L2,R2 は アナログボタンです。値は 0,1,2 です。押されていないと 0 です
- L3,R3 は ボタンです。値は 0 or 1 です。アナログスティックを押し込むと 1 になります
- LSX,LSY,RSX,RSY は アナログスティックです。値は 0 ~ 14 の15段階です。ニュートラルは 7 です

### pads[n].edge

`pads[n].edge = { U,R,D,L,A,B,X,Y,L1,R1,L2,R2,L3,R3,LSX,LSY,RSX,RSY }` から、前回との差分情報を取得できます。全て Boolean 値です。変化した場所が true になります。

