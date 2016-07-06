GamePad.js がサポートしているゲームパッドと、それぞれのパッドごとのボタンとスティックの割当表です。

- **T** はアナログ入力(スロットル)です。0.0 〜 1.0 の値を 0 〜 14 の15段階の整数値で取得できます。ニュートラルは 0 になります
- **S** はアナログ入力(スティック)です。-1.0 〜 1.0 の値を 0 〜 7 〜 14 の15段階の整数値で取得できます。ニュートラルは 7 になります
- **D** はデジタル入力(ON/OFFボタン)です。OFF なら 0, ON なら 1 になります。ニュートラルは 0 になります
    - **T**, **S** が明記されていないボタンや ➕🕹 (十字キー) はデジタル入力です


| Device           | ➕ | A  | B  | X  | Y  | C  | Z  | L1 | R1 | L2      | R2      | L3 | R3 | LX      | LY      | RX      | RY      | S1     | S2     | Device           |
|------------------|----|----|----|----|----|----|----|----|----|---------|---------|----|----|---------|---------|---------|---------|--------|--------|------------------|
| [NexusPlayer][]  | ✅ | ✅ | ✅ | ✅ | ✅ |    |    | ✅ | ✅ | ✅**T** | ✅**T** | ✅ | ✅ | ✅**S** | ✅**S** | ✅**S** | ✅**S** |        |        | [NexusPlayer][]  |
| [DualShock4][]   | ✅ | ✕  | ◯ | □ | △ |    |    | ✅ | ✅ | ✅**T** | ✅**T** | ✅ | ✅ | 😧      | ✅**S** | ✅**S** | ✅**S** | SHARE  | OPTION | [DualShock4][]   |
| Xbox360          | ✅ | ✅ | ✅ | ✅ | ✅ |    |    | ✅ | ✅ | ✅      | ✅      | ✅ | ✅ | ✅**S** | ✅**S** | ✅**S** | ✅**S** | BACK   | START  | Xbox360          |
| [FC-30][]        | 😧 | ✅ | ✅ | ✅ | ✅ |    |    | ✅ | ✅ |         |         |    |    |         |         |         |         |        |        | [FC-30][]        |
| [FC-801][]       | ✅ | ✅ | ✅ | ✅ | ✅ |    |    | ✅ | ✅ |         |         |    |    |         |         |         |         | SELECT | START  | [FC-801][]       |
| [SFC-801][]      | ✅ | ✅ | ✅ | ✅ | ✅ |    |    | ✅ | ✅ |         |         |    |    |         |         |         |         | SELECT | START  | [SFC-801][]      |
| [CT-V9][]        | ✅ | ① | ② | ④ | ⑤ | ③ | ⑥ | ⑦ | ⑧ |         |         |    |    |         |         |         |         | ⑨     | ⑩     | [CT-V9][]        |

- Limitation 😧
    - FC30 の ➕🕹 は斜め方向の入力ができません
    - DualShock4 は LX を取得できません

[DualShock4]: http://www.jp.playstation.com/ps4/peripheral/cuhzct1j.html
[NexusPlayer]: https://store.google.com/product/gamepad_for_nexus_player?hl=ja
[FC-30]: http://jp.fc30.com/
[FC-801]: http://www.amazon.co.jp/%E3%83%90%E3%83%83%E3%83%95%E3%82%A1%E3%83%AD%E3%83%BC-BUFFALO-%E3%83%AC%E3%83%88%E3%83%AD%E8%AA%BF%E3%83%87%E3%82%B8%E3%82%BF%E3%83%AB%E5%AF%BE%E5%BF%9CUSB%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%91%E3%83%83%E3%83%89-%E3%83%AC%E3%83%83%E3%83%89/dp/B000JUBEQK
[SFC-801]: http://www.amazon.co.jp/iBUFFALO-USB%E3%82%B2%E3%83%BC%E3%83%A0%E3%83%91%E3%83%83%E3%83%89-8%E3%83%9C%E3%82%BF%E3%83%B3-%E3%82%B9%E3%83%BC%E3%83%91%E3%83%BC%E3%83%95%E3%82%A1%E3%83%9F%E3%82%B3%E3%83%B3%E9%A2%A8-BSGP801GY/dp/B002B9XB0E/ref=sr_1_1?s=computers&ie=UTF8&qid=1436356945&sr=1-1&keywords=BSGP801
[CT-V9]: http://www.ns-technology.co.jp/nstdirect/index.php?main_page=product_info&products_id=21

