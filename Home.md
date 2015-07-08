GamePad.js は [GamePad API](http://www.w3.org/TR/gamepad/) を使いやすくラップしたものです。

## Support Devices

GamePad.js がサポートしているゲームパッドの一覧です。  
TYPE = "MODERN" は L2/R2がアナログで、アナログスティックを持っているPS2相当で、
TYPE = "RETRO" は スーパーファミコン相当のパッドです。

- D-PAD は十字キー(U,R,D,L)です。値は 0 or 1 で、押されていると 1 になります
- A,B,X,Y,L1,R1 はボタンです。値は 0 or 1 で、押されていると 1 になります
- L2,R2 はアナログ入力です。本来の値は -1 ~ 0 ~ +1 ですが、GamePad#value から取得する値は 0,1,2 の整数になります
- L3,R3 はボタンです。値は 0 or 1 でアナログスティックを押し込むと 1 になります
- L Stick, R Stick はアナログ入力(LSX, LSY, RSX, RSY)です。本来の値は -1 ~ 0 ~ +1 ですが、GamePad#value から取得する値は 0~14 の15段階になります



- TYPE = "MODERN" 

  | GamePad           | D-PAD | A/B | X/Y | L1/R1 | L2/R2 | L3/R3 | L Stick/R Stick |
  |-------------------|------|-----|-----|--------|-------|-------|-----------------|
  | [Nexus Player][]  | ✅8  | ✅ | ✅  | ✅     | ✅    | ✅   |✅               |

- TYPE = "RETRO"

  | GamePad           | D-PAD | A/B | X/Y | L1/R1 | START/SELECT |
  |-------------------|-------|-----|-----|-------|--------------|
  | [FC-30][]         | ✅4   | ✅ | ✅  | ✅    |              |
  | [BGCFC801][]      | ✅8   | ✅ | ✅  | ✅    | ✅           |
  | [BSGP801][]       | ✅8   | ✅ | ✅  | ✅    | ✅           |




[Nexus Player]: https://store.google.com/product/gamepad_for_nexus_player?hl=ja
[FC-30]: http://jp.fc30.com/
[BGCFC801]: http://www.amazon.co.jp/%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E3%83%AD%E3%83%BC-BUFFALO-%E3%83%AC%E3%83%88%E3%83%AD%E8%AA%BF%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB%E5%AF%BE%E5%BF%9CUSB%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%91%E3%83%83%E3%83%89-%E3%83%AC%E3%83%83%E3%83%89/dp/B000JUBEQK
[BSGP801]: http://www.amazon.co.jp/iBUFFALO-USB%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%91%E3%83%83%E3%83%89-8%E3%83%9C%E3%82%BF%E3%83%B3-%E3%82%B9%E3%83%BC%E3%83%91%E3%83%BC%E3%83%95%E3%82%A1%E3%83%9F%E3%82%B3%E3%83%B3%E9%A2%A8-BSGP801GY/dp/B002B9XB0E/ref=sr_1_1?s=computers&ie=UTF8&qid=1436356945&sr=1-1&keywords=BSGP801