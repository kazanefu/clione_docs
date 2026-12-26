# よくある落とし穴

## 画面に何も表示されない

- `Camera`と`Transform`の両方を持つエンティティがあるか確認してください。
- `Camera::target_rect`を設定してください。[既定値は空](./render.md#camera)です。
- スプライトのエンティティにも`Transform`が必要です。
- `TextSprite`では、[`update_cells_cache()`](./render.md#textsprite)を呼んでください。
- スプライトの`layer`が、カメラの`layer`に含まれているか確認してください。
- `atlas_index`が範囲内か確認してください。
- 位置が`target_rect`の範囲内か確認してください。Y軸は下向きです。

## テキストを変更しても表示が変わらない

`text`や色を変更した後に、`update_cells_cache()`を呼んでください。

## スプライトの背景に黒い四角ができる

`Color::Default`は不透明です。背景色を`Color::Transparent`にしてください。`Image::from_raw_text`の空白文字も不透明なので、必要なら[透明なセルに置き換えます](./render.md#image)。

## 回転や拡大をしても見た目が変わらない

`Transform`の回転と拡大率は、スプライトの見た目に影響しません。向きごとの画像を用意し、`atlas_index`で切り替えてください。

## システムが実行されない

- 同じ関数を`add_systems`で2回登録すると、2つ目は[黙って無視されます](./schedule.md#登録メソッドの違い)。`try_add_systems`を使うと検出できます。
- 読み取り専用システムは、`Startup`と`FixedUpdate`では実行されません。

## 「conflicting access」でパニックする

1つのシステムの中で、同じ型を可変で複数回取得しています。`With<T>`の`T`も対象です。[競合のルール](./system_context.md#競合のルール)を参照してください。

## Ctrl+Cで終了できない

`quit_requested()`を調べて`AppExit`を要求するシステムが必要です。[AppExit](./app.md#appexit)を参照してください。

## キーを離しても`pressed`が`true`のまま

キーを離したことを通知しないターミナルです。[キーを離したことの検出](./input.md#キーを離したことの検出)を参照してください。

## `KeyCode::KeyA`や`KeyCode::Space`が反応しない

ターミナル入力では、文字キーの`KeyCode`は得られません。`Key::Char('a')`や`Key::Char(' ')`を使ってください。

## `Changed`で変更を検出できない

変更の記録はtickの最後に消えます。変更するシステムより後に実行されるようにしてください。[変更検知](./world.md#変更検知)を参照してください。

## 親を削除しても子が残る

`despawn`は子を削除しません。[削除と付け替え](./transform.md#削除と付け替え)の例を参照してください。

## `OnMessage`のシステムが2回実行される

仕様です。`message_reader`で未読のメッセージだけを処理してください。[OnMessage](./messages.md#onmessage)を参照してください。

## 弾が壁をすり抜ける

衝突判定はtickごとの位置だけを調べます。[検出のタイミング](./collision.md#検出のタイミング)を参照してください。

## CPU使用率が高い

`App::run`はフレームレートを制限しません。[フレームレートを制限する](./app.md#フレームレートを制限する)を参照してください。

## パニックのメッセージが見えない

代替画面に表示され、復元とともに消えています。`cargo run 2> debug.log`で保存してください。[デバッグ出力](./terminal.md#デバッグ出力)を参照してください。

## 全角文字で表示がずれる

すべての文字を1列分の幅として扱うためです。1列で表示される文字を使ってください。
