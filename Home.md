GamePad.js は [GamePad API](http://www.w3.org/TR/gamepad/) を使いやすくラップしたものです。

`var pads = new GamePads()` を行い、ゲームパッドの接続を待ちます。  
パッドを接続すると `pads[0]` に最初に接続したパッドの情報が格納されます。ゲームパッドは最大4つまで同時に接続できます。

`pads.scan()` を行うと、現在のパッドの状態を読み込みます。

`pads[0].value = { U,R,D,L,A,B,X,Y,L1,R1,L2,R2,L3,R3,LSX,LSY,RSX,RSY }` から、最初に接続したパッドの状態を取得できます。

- U,R,D,L は D-PAD(十字キー)です。値は 0 or 1 で、押されていると 1 になります
- A,B,X,Y,L1,R1 は ボタンです。値は 0 or 1 で、押されていると 1 になります
- L2,R2 は アナログボタンです。値は 0,1,2 です。押されていないと 0 です
- L3,R3 は ボタンです。値は 0 or 1 です。アナログスティックを押し込むと 1 になります。パッドによっては SELECT や START が L3, R3 になります
- LSX,LSY,RSX,RSY は アナログスティックです。値は x と y それぞれについて 0 ~ 14 の15段階になります。ニュートラルは 7 になります

`pads[0].edge = { U,R,D,L,A,B,X,Y,L1,R1,L2,R2,L3,R3,LSX,LSY,RSX,RSY }` から、前回との差分情報を取得できます。全て Boolean 値です。変化した場所が true になります。

```js
var pads = new GamePads();

function gameLoop() {
    if (pads.active) { // 接続中のパッドがあれば true
        pads.scan();   // ボタンやスティックの入力をスキャンします

        if (pads[0]) { // 最初に接続されたパッドが有効か
            input(pads[0].value, // パッドのボタンやスティックの現在値
                  pads[0].edge); // 前回との差分情報
        }
    }
    update(); // omit
    render(); // omit
    requestAnimationFrame(gameLoop);
}
gameLoop();

function input(currentValue, // @arg Object - { U,R,D,L,A,B,X,Y,L1,R1,L2,R2,L3,R3,LSX,LSY,RSX,RSY }
               edge) {       // @arg Object - { U,R,D,L,A,B,X,Y,L1,R1,L2,R2,L3,R3,LSX,LSY,RSX,RSY }
    // --- B DASH ---
    var dash  = currentValue.X || currentValue.B;
    var ratio = dash ? 1.5 : 1; // x1.5 move

    // --- Jump ---
    if (edge.A) {
        if (currentValue.A) {  // A BUTTON OFF -> ON
            startJump(...);
        } else {       // A BUTTON ON -> OFF
            endJump(...);
        }
    }

    // --- D-PAD ---
    if (currentValue.L) {
        player.velocity.x -= 2 * ratio;
        if (player.velocity.x <= -4 * ratio) {
            player.velocity.x  = -4 * ratio;
        }
    } else if (currentValue.R) {
        player.velocity.x += 2 * ratio;
        if (player.velocity.x >= 4 * ratio) {
            player.velocity.x  = 4 * ratio;
        }
    }
}
```

## Support Devices

GamePad.js がサポートしているゲームパッドの一覧です。  

- モダンなゲームパッド

  | GamePad Type      | D-PAD | A/B | X/Y | L1/R1 | L2/R2 | L3/R3 | LS/RS |
  |-------------------|------|-----|-----|--------|-------|-------|-------|
  | [Nexus Player][]  | ✅8  | ✅ | ✅  | ✅     | ✅    | ✅   | ✅    |

- レトロなゲームパッド

  | GamePad Type      | D-PAD | A/B | X/Y | L1/R1 | L3    | R3    |
  |-------------------|-------|-----|-----|-------|-------|-------|
  | [FC-30][]         | ✅4   | ✅ | ✅  | ✅    |       |       |
  | [BGCFC801][]      | ✅8   | ✅ | ✅  | ✅    | SELECT | START |
  | [BSGP801][]       | ✅8   | ✅ | ✅  | ✅    | SELECT | START |






[Nexus Player]: https://store.google.com/product/gamepad_for_nexus_player?hl=ja
[FC-30]: http://jp.fc30.com/
[BGCFC801]: http://www.amazon.co.jp/%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E3%83%AD%E3%83%BC-BUFFALO-%E3%83%AC%E3%83%88%E3%83%AD%E8%AA%BF%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB%E5%AF%BE%E5%BF%9CUSB%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%91%E3%83%83%E3%83%89-%E3%83%AC%E3%83%83%E3%83%89/dp/B000JUBEQK
[BSGP801]: http://www.amazon.co.jp/iBUFFALO-USB%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%91%E3%83%83%E3%83%89-8%E3%83%9C%E3%82%BF%E3%83%B3-%E3%82%B9%E3%83%BC%E3%83%91%E3%83%BC%E3%83%95%E3%82%A1%E3%83%9F%E3%82%B3%E3%83%B3%E9%A2%A8-BSGP801GY/dp/B002B9XB0E/ref=sr_1_1?s=computers&ie=UTF8&qid=1436356945&sr=1-1&keywords=BSGP801