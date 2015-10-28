GamePad.js がサポートしているゲームパッドの一覧です。  

## モダンなゲームパッド

| Type              | D-PAD | A/B/X/Y | L1/R1 | L2 | R2 | L3/R3 | LS/RS |
|-------------------|-------|---------|--------|---|----|-------|-------|
| [NexusPlayer][]   | ✅    | ✅     | ✅     | ✅ | ✅ | ✅   | ✅    |
| [DualShock4][]    | ✅    | ✅     | ✅     |    |     | ✅   | (Right Stick Y only) |

- DualShock4 を Bluetooth で接続した場合に取得できるアナログ入力は右のスティックのY軸方向だけです

## レトロな4ボタンゲームパッド

| Type              | D-PAD | A/B/X/Y | L1/R1 | L2 | R2 | L3    | R3    |
|-------------------|-------|---------|-------|----|----|-------|-------|
| [FC-30][]         | 😧    | ✅      | ✅    |   |    |       |       |
| [FC-801][]        | ✅    | ✅      | ✅    |   |    | SELECT | START |
| [SFC-801][]       | ✅    | ✅      | ✅    |   |    | SELECT | START |

- FC30 の D-PAD は斜め方向の入力ができません
- FC801 と SFC801 の SELECT/START は L3,R3 にアサインしています

## レトロな6ボタンゲームパッド

| Type              | D-PAD | A | B | X | Y | L1 | R1 | L2 | R2 | L3    | R3    |
|-------------------|-------|---|---|---|---|----|----|----|----|-------|-------|
| [CT-V9][]         | ✅    | ① | ② | ④ | ⑤ | ⑦ | ⑧ | ⑥ | ③ | ⑨     | ⑩    |

- CT-V9 の L2, R2 は 0 または 1 の値を返します(CT-V9 以外のパッドでは 0〜2 の値になります) 




[DualShock4]: http://www.jp.playstation.com/ps4/peripheral/cuhzct1j.html
[NexusPlayer]: https://store.google.com/product/gamepad_for_nexus_player?hl=ja
[FC-30]: http://jp.fc30.com/
[FC-801]: http://www.amazon.co.jp/%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E3%83%AD%E3%83%BC-BUFFALO-%E3%83%AC%E3%83%88%E3%83%AD%E8%AA%BF%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB%E5%AF%BE%E5%BF%9CUSB%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%91%E3%83%83%E3%83%89-%E3%83%AC%E3%83%83%E3%83%89/dp/B000JUBEQK
[SFC-801]: http://www.amazon.co.jp/iBUFFALO-USB%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%91%E3%83%83%E3%83%89-8%E3%83%9C%E3%82%BF%E3%83%B3-%E3%82%B9%E3%83%BC%E3%83%91%E3%83%BC%E3%83%95%E3%82%A1%E3%83%9F%E3%82%B3%E3%83%B3%E9%A2%A8-BSGP801GY/dp/B002B9XB0E/ref=sr_1_1?s=computers&ie=UTF8&qid=1436356945&sr=1-1&keywords=BSGP801
[CT-V9]: http://www.ns-technology.co.jp/nstdirect/index.php?main_page=product_info&products_id=21