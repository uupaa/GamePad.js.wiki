GamePad.js が提供している API です。

- new GamePads
- GamePads#active
- GamePads#scan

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


### pads[n].edge


