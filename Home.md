GamePad.js は [Gamepad API](http://www.w3.org/TR/gamepad/) を使いやすくラップしたものです。

`var pads = new GamePads()` を行い、ゲームパッドの接続を待ちます。  
パッドを接続すると `pads[0]` に最初に接続したパッドの情報が格納されます。ゲームパッドは同時に4つまで接続できます。


```js
var pads = new GamePads();

function gameLoop() {
    if (pads.active) { // 接続中のパッドがあれば true
        pads.scan();   // 最新のボタンやスティックの状態をスキャンします

        if (pads[0]) { // 最初に接続されたパッドが有効か
            input(pads[0].value, // パッドのボタンやスティックの現在値
                  pads[0].edge); // 前回との差分情報
        }
        if (pads[1]) { // 2番目に接続されたパッドが有効か
            input(pads[1].value, // パッドのボタンやスティックの現在値
                  pads[1].edge); // 前回との差分情報
        }
    }
    update(); // omit
    render(); // omit
    requestAnimationFrame(gameLoop);
}
gameLoop();

function input(value,  // @arg Object - current values
               edge) { // @arg Object - edge values
    // value = { U,R,D,L,A,B,X,Y,L1,R1,L2,R2,L3,R3,LSX,LSY,RSX,RSY }
    // edge  = { U,R,D,L,A,B,X,Y,L1,R1,L2,R2,L3,R3,LSX,LSY,RSX,RSY }
    // --- Jump ---
    if (edge.A) {
        if (value.A) {     // A BUTTON OFF -> ON
            startJump(...);
        } else {           // A BUTTON ON -> OFF
            endJump(...);
        }
    }

    // --- D-PAD ---
    if (value.L) {
        moveLeft(...);
    } else if (value.R) {
        moveRight(...);
    }
}
```




サポートしている[デバイスの一覧](./Device)も御覧ください。