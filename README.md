# Orca echo JP

[Keymap JSON](Keymap-Orca%20echo%20JP.json) から生成した配列です。記号は設定画面と同じ US 表記です。

- 白い2段キーは上がタップ、下が長押し。`MO(n)` は押している間だけ、`TO(n)` はそのレイヤーへ切り替えます。
- `▽` は下位レイヤーを参照、`—` は無効。未対応のコードは16進数で表示します。
- 左右の縦長パッドは上から上スワイプ・タップ・下スワイプ、ホイールは左に回したときの入力を左側、右に回したときの入力を右側に表示します。パッド中央の帯はタップ、ホイールの山形のマークは指を動かす方向、文字の横の矢印は送信する方向です。`Scr` はスクロールです。
- [Launcher の機種定義](https://launcher.keychron.com/static/device/875824269/json/v3.json) に合わせ、`knobs` の `ei` は左パッド＝1、ホイール＝0、右パッド＝2。ホイールは左＝`left`、右＝`right`、パッドは上＝`left`、下＝`right` として読み取ります。

<!-- keymap:start -->

![Orca echo Layer 0](keymap/layer-0.svg)

![Orca echo Layer 1](keymap/layer-1.svg)

![Orca echo Layer 2](keymap/layer-2.svg)

<details><summary>Layer 3</summary>

![Orca echo Layer 3](keymap/layer-3.svg)

</details>

![Orca echo Layer 4](keymap/layer-4.svg)

<details><summary>Layer 5</summary>

![Orca echo Layer 5](keymap/layer-5.svg)

</details>

<details><summary>Layer 6</summary>

![Orca echo Layer 6](keymap/layer-6.svg)

</details>

![Orca echo Layer 7](keymap/layer-7.svg)

<!-- keymap:end -->

## 更新方法

同名の JSON を差し替えて `main` に push すると、GitHub Actions が SVG とこのページの画像一覧を再生成します。自動コミットには `main` への書き込み権限が必要です。

描画には [orca-echo-keymap-renderer](https://github.com/tererun/orca-echo-keymap-renderer) を使用しています。
