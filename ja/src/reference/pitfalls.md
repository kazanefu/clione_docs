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

`DefaultPlugin`を使わない場合、`App::run`はフレームレートを制限しません。[フレームレートを制限する](./app.md#フレームレートを制限する)を参照してください。

## `insert_resource`した設定が効かない

`FrameRateLimit`や`InputSettings`は、`DefaultPlugin`が初期値を登録します。`DefaultPlugin`より後に`insert_resource`を呼んでください。

## ゲームが固まる、だんだん遅くなる

`FixedUpdate`の処理が間隔より長くかかっています。[`FixedTime::set_max_steps`](./time.md#実行回数の上限)で上限を設定してください。

## マウスが反応しない

マウスは既定で無効です。[`InputSettings::mouse_capture`](./input.md#マウスを有効にする)を`true`にしてください。

## 長押しで何度も反応する

キーリピートが`just_pressed`に含まれるためです。[`ignore_key_repeat`](./input.md#inputsettings)を`true`にしてください。キーを離したことを通知しないターミナルでは、無視できません。

## パニックのメッセージが見えない

メッセージは、ターミナルが復元された後に標準エラー出力へ表示されます。`std::process::exit`で終了すると表示されません。[パニックのメッセージ](./terminal.md#パニックのメッセージ)を参照してください。

## 全角文字が空白になる

全角文字は2セルを使います。右隣のセルに別の文字がある場合や、画面の右端で右半分がはみ出す場合は、空白で表示されます。[文字の幅](./frame.md#文字の幅)を参照してください。

## ピクセルの色が混ざる、欠ける

1セルに使える色は2色だけです。重なる絵は、同じ[`PixelCanvas`](./render.md#pixelcanvas)に描いてください。
