# リソースとアセット

## リソース

リソースは、`World`に型ごとに1つだけ存在する値です。`Send + Sync + 'static`を満たす型なら何でも使えます。

```rust,noplayground
use clione::prelude::*;

struct Score(u32);

let mut app = App::new();
app.insert_resource(Score(0));
app.add_systems(ScheduleStage::Update, |ctx: &mut SystemContext| {
    ctx.resource_mut::<Score>().unwrap().0 += 1;
});
app.update();
assert_eq!(app.world().resource::<Score>().unwrap().0, 1);
```

| 操作 | `App` | `World` | `SystemContext` |
|---|---|---|---|
| 登録、置き換え | `insert_resource` | `insert_resource` | - |
| 参照 | - | `resource::<T>()` | `resource::<T>()` |
| 可変参照 | - | `resource_mut::<T>()` | `resource_mut::<T>()` |
| 変更の確認 | - | `is_resource_changed::<T>()` | - |

- `resource`と`resource_mut`は`Option`を返します。未登録なら`None`です。
- `resource_mut`を呼ぶと、値を変えなくても変更済みとして記録されます。
- リソースを取り除くメソッドはありません。必要であれば`Option<T>`を包む型を登録してください。

## 組み込みリソース

`DefaultPlugin`を使うと、次のリソースが利用できます。

| リソース | 登録元 | 説明 |
|---|---|---|
| [`AppExit`](./app.md#appexit) | `App::new` | 終了の要求 |
| [`Time`](./time.md#time) | `App::new` | 実時間 |
| [`VirtualTime`](./time.md#virtualtime) | `App::new` | 速度変更や一時停止ができる時間 |
| [`FixedTime`](./time.md#fixedtime) | `App::new` | `FixedUpdate`の時間間隔 |
| [`FrameRateLimit`](./time.md#frameratelimit) | `App::new` | tickの速さの上限。`DefaultPlugin`が60 FPSにします |
| [`OutputFrame`](./frame.md#outputframe) | `DefaultRenderPlugin` | 描画結果 |
| `Assets<&'static str, ImageSource>` | `DefaultRenderPlugin` | 画像アセット |
| [`KeyboardInput`](./input.md#keyboardinput) | `InputPlugin` | キーの状態 |
| [`MouseInput`](./input.md#mouseinput) | `InputPlugin` | マウスの状態 |
| [`TextInput`](./input.md#textinput) | `InputPlugin` | 入力されたテキスト |
| [`InputSettings`](./input.md#inputsettings) | `InputPlugin` | 入力の設定 |
| [`TerminalInput`](./terminal.md#terminalinput) | `TerminalInputPlugin` | ターミナル入力の状態とエラー |
| [`TerminalOutput`](./terminal.md#terminaloutput) | `TerminalRenderPlugin` | ターミナルへの出力 |
| [`CollisionState`](./collision.md#collisionstate) | `CollisionPlugin` | 現在の衝突の一覧 |
| [`SpatialHashConfig`](./collision.md#spatialhashconfig) | `CollisionPlugin` | 衝突判定の格子の大きさ |
| [`ParallelCollisionConfig`](./collision.md#並列化) | `CollisionPlugin` | 衝突判定の並列化の設定 |

`AudioPlugin`は、`AudioOutput`、`AudioSettings`、`Assets<&'static str, AudioSource>`を登録します。

## Assets

`Assets<K, T>`は、キーで管理する共有データの集まりです。画像や音声を1つだけ読み込み、多数のエンティティから共有するために使います。

```rust,noplayground
use clione::prelude::*;

fn load_images(ctx: &mut SystemContext) {
    let images = ctx
        .resource_mut::<Assets<&'static str, ImageSource>>()
        .unwrap();
    images.insert("ship", ImageSource::Single(Image::from_raw_text("/^\\")));
    let ship_image = images.get(&"ship").unwrap();

    let ship = ctx.spawn();
    ctx.commands().insert(ship, Sprite::from_image(ship_image));
    ctx.commands().insert(ship, Transform::default());
}
# let mut app = App::new();
# app.add_plugins(clione::DefaultRenderPlugin { output_frame_size: Size::new(8, 8) });
# app.add_systems(ScheduleStage::Startup, load_images);
# app.update();
# assert_eq!(app.world().query::<&Sprite>().len(), 1);
```

| メソッド | 説明 |
|---|---|
| `new()` | 空の集まりを作ります |
| `insert(key, asset)` | 追加、または置き換えます |
| `get(&key) -> Option<Handle<T>>` | ハンドルを返します |
| `remove(&key) -> Option<Handle<T>>` | 取り除き、そのハンドルを返します |

公開フィールドの`assets: HashMap<K, Arc<T>>`を直接操作することもできます。

`&'static str`以外のキーを使いたい場合は、`Assets<MyKey, ImageSource>`のように自分で作ったものをリソースとして登録してください。キーには`Hash + Eq`が必要です。

## Handle

`Handle<T>`は、アセットへの共有参照です。中身は公開フィールドの`asset: Arc<T>`で、クローンしてもデータはコピーされません。

- `Assets`から取り除いても、ハンドルが残っている間はデータが維持されます。
- `insert`で同じキーのアセットを置き換えても、**取得済みのハンドルは古いデータを指したまま**です。反映するには、新しいハンドルを取得し直してください。
