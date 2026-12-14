# kuin-code-samples-legacy

旧版のKuinで書いたプログラムとライブラリの使用例です。対応するKuinのバージョンは作品によって異なります。

`make` でビルドできるサンプルは [kuin-code-samples](https://github.com/tatt61880/kuin-code-samples) にまとめています。

| サンプル | ソース | 入力・操作 |
| --- | --- | --- |
| [3Dカメラ](camera/) | [sample.kn](camera/sample.kn) | 十字キーで視点の向きを変え、R・Lで前後に移動します。 |
| ClickTyping | [click_typing.kn](clicktyping/click_typing.kn) | 画面のキーボードをクリックして文字を入力します。 |
| クロッシング問題 | [crossing.kn](crossing/crossing.kn) | [crossing.txt](crossing/crossing.txt) を読み、交差点の数と実行時間を [answer.txt](crossing/answer.txt) に書き込みます。 |
| [セーブデータの読み書き](ini/) | [IniSample.kn](ini/IniSample.kn) | キャラクターのレベルや強さを `IniTest_data1.knd` に保存します。 |
| [ライフゲーム](lifegame/) | [lifegame.kn](lifegame/lifegame.kn) | マウスで初期配置を作り、スペースキーで再生・一時停止します。 |
| ライフゲーム（画像入力） | [lifegame.kn](lifegame2/lifegame.kn) | 第1引数にBMPファイルを指定します。省略時は [input.bmp](lifegame2/input.bmp) を使います。 |
| [マインスイーパ](minesweeper/) | [Minesweeper.kn](minesweeper/Minesweeper.kn) | 左クリックでマスを開き、右クリックで旗を立てたり外したりします。 |
| リバーシ | [reversi.kn](reversi/reversi.kn) | 左クリックで石を置きます。 |

**クロッシング問題を実行すると、同梱の `answer.txt` が上書きされます。** 当時の解説を残す場合は、実行前に別名で保存してください。
