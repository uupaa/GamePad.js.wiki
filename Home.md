GamePad.js は [GamePad API](http://www.w3.org/TR/gamepad/) を使いやすくラップしたものです。

`var pads = new GamePads()` を行い、ゲームパッドの接続を待ちます。  
パッドを接続すると `pads[0]` に最初に接続したパッドの情報が格納されます。ゲームパッドは同時に4つまで接続できます。

最新のパッド情報の取得は、`pads.scan()` で行います。

```js
var pads = new GamePads();

function gameLoop() {
    if (pads.active) { // 接続中のパッドがあれば true
        pads.scan();   // ボタンやスティックの入力をスキャンします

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

function input(currentValue, // @arg Object - { U,R,D,L,A,B,X,Y,L1,R1,L2,R2,L3,R3,LSX,LSY,RSX,RSY }
               edge) {       // @arg Object - { U,R,D,L,A,B,X,Y,L1,R1,L2,R2,L3,R3,LSX,LSY,RSX,RSY }
    // --- Jump ---
    if (edge.A) {
        if (currentValue.A) {  // A BUTTON OFF -> ON
            startJump(...);
        } else {               // A BUTTON ON -> OFF
            endJump(...);
        }
    }

    // --- D-PAD ---
    if (currentValue.L) {
        moveLeft(...);
    } else if (currentValue.R) {
        moveRight(...);
    }
}
```



`pads[0].value = { U,R,D,L,A,B,X,Y,L1,R1,L2,R2,L3,R3,LSX,LSY,RSX,RSY }` から、最初に接続したパッドの状態を取得できます。

- U,R,D,L は D-PAD(十字キー)です。値は 0 or 1 で、押されていると 1 になります。一部のゲームパッド(FC30)は、斜め方向の入力ができません。
- A,B,X,Y,L1,R1 は ボタンです。値は 0 or 1 で、押されていると 1 になります
- L2,R2 は アナログボタンです。値は 0,1,2 です。押されていないと 0 です
- L3,R3 は ボタンです。値は 0 or 1 です。アナログスティックを押し込むと 1 になります。パッドによっては SELECT や START が L3, R3 になります
- LSX,LSY,RSX,RSY は アナログスティックです。値は x と y それぞれについて 0 ~ 14 の15段階になります。ニュートラルは 7 になります

`pads[0].edge = { U,R,D,L,A,B,X,Y,L1,R1,L2,R2,L3,R3,LSX,LSY,RSX,RSY }` から、前回との差分情報を取得できます。全て Boolean 値です。変化した場所が true になります。

サポートしている[デバイスの一覧](./Device)も御覧ください。