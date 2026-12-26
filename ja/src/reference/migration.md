# 0.2からの移行

0.3.0での変更点のうち、0.2.0から更新するときに確認が必要なものと、新しい機能をまとめます。

```toml
[dependencies]
clione = "0.3"
```

`clione_audio`などを使っている場合は、すべて同じ`0.3`にそろえてください。

## コンパイルエラーになる変更

| 変更 | 対応 |
|---|---|
| `InputEvent`にバリアントが増え、`#[non_exhaustive]`になりました | `match`に`_ => {}`を追加します |
| `InputSettings`にフィールドが増えました | すべてのフィールドを書いて作っている場合は、`..Default::default()`を追加します |

## 挙動の変更

| 変更 | 対応 |
|---|---|
| `DefaultPlugin`が60 FPSに制限するようになりました | 変更するには、`DefaultPlugin`の後に[`FrameRateLimit`](./time.md#frameratelimit)を登録します。自作の待ち時間の処理は削除できます |
| `TerminalRenderer<Stdout>`はリソースではなくなりました。`resource_mut::<TerminalRenderer<Stdout>>()`は、コンパイルできますが`None`を返します | [`TerminalOutput`](./terminal.md#terminaloutput)を使います。`invalidate`もあります |
| 同じtickに押して離したキーは、`just_pressed`も`true`になります | `just_pressed`が`false`になることに依存した処理を見直します |
| 全角文字と多くの絵文字が[2セル](./frame.md#文字の幅)になりました | `CellsSprite`などに直接書いている場合は、右のセルに`Cell::WIDE_TAIL`を入れます。`TextSprite`と`Image::from_raw_text`は自動で対応し、その分だけ幅が広がります |
| `key_release`は、Windows以外では最初にキーが離されるまで`Unknown`です | 起動直後の値で操作方法を決めている場合は、見直します |
| フォーカスを失うと、すべてのキーが離された扱いになります | 通常は対応不要です |
| 実行中の書き込みエラーは、パニックではなく`AppExit`の要求になりました | 通常は対応不要です |
| パニックのメッセージは、ターミナルの復元後に表示されます | 自作のパニックフックがある場合は、[パニックのメッセージ](./terminal.md#パニックのメッセージ)を確認します |

## 新しい機能

| 機能 | 説明 |
|---|---|
| [`MouseInput`](./input.md#mouseinput) | マウスの位置、ボタン、ホイール |
| [`InputSettings::game()`](./input.md#ゲーム向けの操作) | キーリピートと大文字小文字の違いを無視し、マウスを有効にする設定 |
| [`PixelCanvas`](./render.md#pixelcanvas) | 1セルに2ピクセルを描くスプライト |
| [`FrameRateLimit`](./time.md#frameratelimit) | tickの速さの上限 |
| [`FixedTime::set_max_steps`](./time.md#実行回数の上限) | 1 tickあたりの`FixedUpdate`の回数の上限 |
| [`FrameResizePlugin`、`terminal_size`](./terminal.md#ターミナルの大きさに合わせる) | ターミナルの大きさへの追従。自作のリサイズ処理を置き換えられます |
| [`Camera::frame_to_world`](./input.md#ワールドの位置に変換する) | 画面のセルからワールドの位置への変換 |
| [`char_width`、`text_width`](./frame.md#文字の幅) | 文字とテキストの表示幅 |
| [`OutputFrame::resize`](./frame.md#outputframe) | 描画結果の大きさの変更 |
| [`TerminalOutput`](./terminal.md#terminaloutput) | 別スレッドでのターミナルへの出力 |
| [`clione_pxphysics`](./pxphysics.md) | 砂、液体、火、爆発などのピクセル物理 |
