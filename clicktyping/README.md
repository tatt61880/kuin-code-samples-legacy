# ClickTyping

画面のキーボードをクリックして、`Hello` と `World!!` を入力するまでのタイムを競うゲームです。

## 遊び方

1. タイトル画面で「Click to Start」をクリックします。
2. 大文字と小文字を区別して `Hello` と入力します。
3. 入力欄が空になり、キーが画面の中を動き始めます。今度は `World!!` と入力します。

入力欄をクリックするとカーソルを移動できます。途中でタイトル画面に戻るには、パッドのCボタンを押します。

## ソースコード

- [click_typing.kn](click_typing.kn) で入力内容を判定し、タイムを計ります。
- [software_keyboard.kn](software_keyboard.kn) で各キーの移動や回転、クリックの判定を行います。
- [draw_sub.kn](draw_sub.kn) で文字とクリア時のアニメーションを描画します。
