# カメラとスプライト

`DefaultRenderPlugin`は、有効なカメラに映るすべてのスプライトを[`OutputFrame`](./frame.md#outputframe)に描画します。描画には次の2つが必要です。

- `Camera`と`Transform`を持つエンティティ
- スプライトのコンポーネントと`Transform`を持つエンティティ

```rust,noplayground
use clione::{DefaultRenderPlugin, clione_core::CorePlugins, clione_render::Camera, prelude::*};

const VIEW: Size = Size::new(80, 24);

fn setup(ctx: &mut SystemContext) {
    let camera = ctx.spawn();
    let label = ctx.spawn();
    let commands = ctx.commands();

    commands.insert(
        camera,
        Camera {
            target_rect: Rect::new(Vec2i::new(0, 0), VIEW),
            ..Default::default()
        },
    );
    commands.insert(camera, Transform::default());

    let mut text = TextSprite::new("HELLO");
    text.update_cells_cache();
    commands.insert(label, text);
    commands.insert(label, Transform::from_translation(Vec2::new(10.0, 5.0)));
}

let mut app = App::new();
app.add_plugins(CorePlugins)
    .add_plugins(DefaultRenderPlugin { output_frame_size: VIEW })
    .add_systems(ScheduleStage::Startup, setup);
app.update();

let frame = &app.world().resource::<OutputFrame>().unwrap().frame;
assert_eq!(frame.get(Vec2i::new(10, 5)).unwrap().glyph, Some('H'));
```

`DefaultPlugin`には`CorePlugins`と`DefaultRenderPlugin`が含まれています。

## Camera

`clione::clione_render::Camera`は`prelude`に含まれません。

| フィールド | 型 | 既定値 | 説明 |
|---|---|---|---|
| `target_rect` | `Rect` | **空** | `OutputFrame`のどこに描くか。大きさは、映るワールドの範囲にもなります |
| `center` | `Vec2` | `(0, 0)` | 映る範囲の左上から、カメラの位置までの距離 |
| `layer` | `HashSet<Layer>` | `{Layer(0)}` | 映すレイヤー |
| `order` | `i32` | `0` | 大きいカメラほど手前に描かれます |
| `is_active` | `bool` | `true` | `false`なら何も描きません |

既定の`target_rect`は大きさがゼロなので、**設定しないと何も表示されません**。

`center`を`target_rect`の半分の大きさにすると、カメラの位置が画面の中央になります。

```rust,noplayground
# use clione::{clione_render::Camera, prelude::*};
# const VIEW: Size = Size::new(80, 24);
let camera = Camera {
    center: Vec2::new(40.0, 12.0),
    target_rect: Rect::new(Vec2i::new(0, 0), VIEW),
    ..Default::default()
};
```

カメラの回転と拡大率は、映り方に影響しません。

`frame_to_world(camera_position, cell) -> Vec2`は、`OutputFrame`のセルの左上に対応するワールドの位置を返します。`camera_position`には、カメラの`GlobalTransform`の位置を渡します。[マウスの位置の変換](./input.md#ワールドの位置に変換する)に使えます。

### 複数のカメラ

カメラごとに`target_rect`を分けると、画面を分割できます。同じ範囲に重ねると、スクロールするゲーム画面の上に固定のUIを表示できます。

```rust,noplayground
# use clione::{clione_render::Camera, prelude::*};
# const VIEW: Size = Size::new(80, 24);
const UI: Layer = Layer(1);

let ui_camera = Camera {
    target_rect: Rect::new(Vec2i::new(0, 0), VIEW),
    layer: [UI].into(),
    order: 1, // ゲーム画面のカメラ(order 0)より手前
    ..Default::default()
};
```

UIのスプライトには`layer: UI`を設定します。UI用のカメラを動かさなければ、UIの位置は固定されます。

## スプライトの共通フィールド

`Sprite`、`TextSprite`、`CellsSprite`、`PixelCanvas`には、次の公開フィールドがあります。

| フィールド | 型 | 説明 |
|---|---|---|
| `priority` | `i32` | 同じカメラの中では、大きいほど手前に描かれます |
| `layer` | `Layer` | このレイヤーを含むカメラにだけ映ります |
| `center` | `Vec2` | スプライトの左上から、エンティティの位置までの距離 |
| `active` | `bool` | `false`なら描かれません |

`Sprite`、`TextSprite`、`PixelCanvas`の初期値は、`priority: 0`、`layer: Layer(0)`、`center: (0, 0)`、`active: true`です。

`center`が`(0, 0)`のとき、エンティティの位置はスプライトの**左上**になります。描画位置の小数部分は切り下げられます。

## Sprite

`Assets`で共有する画像を描きます。

| 固有のフィールド | 型 | 説明 |
|---|---|---|
| `image` | `Handle<ImageSource>` | 描く画像 |
| `atlas_index` | `usize` | アトラスの何番目の画像を描くか。1枚の画像では`0`にします |

| メソッド | 説明 |
|---|---|
| `new()` | 空の画像を持つスプライトを作ります |
| `from_image(handle)` | 画像を指定して作ります |
| `with_image(handle)`、`with_priority(priority)`、`with_center(center)` | 値を設定して返します |
| `cells() -> Option<&[Cell]>` | 選択中の画像のセル |

`atlas_index`が範囲外だと、何も描かれません。

## TextSprite

1行のテキストを描きます。全角文字は2セルを使います。

| 固有のフィールド | 型 | 初期値 | 説明 |
|---|---|---|---|
| `text` | `String` | - | 表示する文字列 |
| `foreground_color` | `Color` | `Default` | 文字色 |
| `background_color` | `Color` | `Default` | 背景色 |
| `cells_cache` | `Option<Vec<Cell>>` | `None` | 実際に描かれるセル |

`TextSprite::new(text)`で作ります。作成した後と、`text`や色を変更した後には、必ず`update_cells_cache()`を呼んでください。**呼ぶまで表示に反映されません**。

```rust,noplayground
# use clione::prelude::*;
struct Score(u32);
struct ScoreLabel;

fn update_score_label(ctx: &mut SystemContext) {
    let score = ctx.resource::<Score>().unwrap().0;
    let mut labels = ctx.query_mut::<(&mut TextSprite, With<ScoreLabel>)>();
    for (_, (sprite, _)) in labels.iter_mut() {
        let text = format!("SCORE {score}");
        if sprite.text != text {
            sprite.text = text;
            sprite.update_cells_cache();
        }
    }
}
# let mut app = App::new();
# app.insert_resource(Score(0)).add_systems(ScheduleStage::Update, update_score_label);
# app.update();
```

改行には対応していません。複数行を表示するには、行ごとにエンティティを作るか、`CellsSprite`を使います。

## CellsSprite

セルを自分で持つスプライトです。内容が動的に変わる絵や、共有する必要のない絵に使います。

| 固有のフィールド | 型 | 説明 |
|---|---|---|
| `cells` | `Vec<Cell>` | 行ごとに並べたセル |
| `size` | `Size` | 大きさ |

`new`や`Default`はないため、全フィールドを指定して作ります。

```rust,noplayground
use clione::prelude::*;

let image = Image::from_raw_text("HP\n##");
let sprite = CellsSprite {
    cells: image.cells,
    size: image.size,
    priority: 0,
    center: Vec2::ZERO,
    layer: Layer(0),
    active: true,
};
```

## PixelCanvas

1セルに縦2つのピクセルを描くスプライトです。半分のブロック文字(`▀`と`▄`)を使うため、縦の解像度が2倍になり、ピクセルはほぼ正方形になります。

```rust,noplayground
use clione::prelude::*;

// 80×48ピクセルで、80×24セルを覆います
let mut canvas = PixelCanvas::new(Size::new(80, 48));
canvas.fill(Color::rgb(10, 12, 20));
canvas.fill_rect(Vec2i::new(4, 4), Size::new(6, 6), Color::rgb(240, 180, 60));
canvas.set(Vec2i::new(20, 9), Color::rgb(255, 255, 255));

assert_eq!(canvas.get(Vec2i::new(5, 5)), Some(Color::rgb(240, 180, 60)));
assert_eq!(canvas.get(Vec2i::new(80, 0)), None);
```

| メソッド | 説明 |
|---|---|
| `new(size)` | 透明なキャンバスを作ります。大きさは**ピクセル単位**です |
| `pixel_size() -> Size` | ピクセル単位の大きさ |
| `resize(size)` | 大きさを変え、全体を透明にします |
| `get(point) -> Option<Color>` | ピクセルの色。範囲外なら`None` |
| `set(point, color) -> bool` | ピクセルの色を変えます。範囲外なら`false` |
| `fill(color)` | 全体を塗ります |
| `fill_rect(min, size, color)` | 長方形を塗ります。はみ出した部分は無視します |
| `clear()` | 全体を透明にします |

- エンティティの位置と`center`は、ほかのスプライトと同じく**セル単位**です。
- `Color::Transparent`のピクセルでは、下に描かれたものが見えます。
- 1セルには2色しか使えません。片方だけが透明なセルを別のキャンバスに重ねると、下のピクセルの色が正しく表示されないことがあります。重なる絵は、**同じキャンバスに描いてください**。
- `Color::Default`は、上側のピクセルでは文字色、下側では背景色になります。ほかの色を使うことをおすすめします。
- 高さが奇数の場合、最後の行の下半分は常に透明です。

色はRGBで指定することが多いため、RGBカラーに対応したターミナルが必要です。対応していない場合は`Color::Indexed`を使ってください。

## Image

1枚の画像です。公開フィールドは`size: Size`と、行ごとに並べた`cells: Vec<Cell>`です。

`Image::from_raw_text(text)`は、テキストの各行を画像の行に変換します。

- 色は文字色、背景色とも`Color::Default`です。
- 空白文字は**不透明**です。透明にするには、変換後にセルを置き換えます。
- 全角文字は[2つのセル](./frame.md#文字の幅)になります。
- 短い行の右側は、透明なセルで埋められます。

```rust,noplayground
use clione::prelude::*;

let mut image = Image::from_raw_text(" ^ \n/|\\");
assert_eq!(image.size, Size::new(3, 2));

for cell in &mut image.cells {
    if cell.glyph == Some(' ') {
        *cell = Cell::transparent();
    } else {
        cell.foreground = Color::rgb(0, 255, 255);
        cell.background = Color::Transparent;
    }
}
```

ファイルから読み込む方法は[画像ファイル](./image_file.md)を参照してください。

## ImageAtlas

同じ大きさの画像を複数まとめたものです。アニメーションに使います。

| 項目 | 説明 |
|---|---|
| `index`、`size`、`cells` | 現在の番号、1枚の大きさ、全画像のセル(公開フィールド) |
| `new(index, size, cells)` | セルから作ります |
| `from_image(index, &image)` | 1枚の画像から作ります |
| `from_images(index, &images)` | 複数の画像から作ります。大きさが違うと**パニック**します |
| `add_image(&image)` | 画像を末尾に追加します。大きさが違うと**パニック**します |
| `cells_at(index) -> Option<&[Cell]>` | 指定した番号の画像のセル |
| `current_cells() -> Option<&[Cell]>` | 現在の番号の画像のセル |
| `step_index()`、`back_index()` | 番号を次、前に動かします。端では反対側に戻ります |
| `iter()` | 各画像のセルのイテレータ |

`Sprite`が描く画像は、アトラスの`index`ではなく**`Sprite::atlas_index`**で決まります。

```rust,noplayground
use clione::prelude::*;
use std::time::Duration;

struct Animation {
    frames: usize,
    interval: Duration,
    elapsed: Duration,
}

fn animate(ctx: &mut SystemContext) {
    let delta = ctx.resource::<Time>().unwrap().delta();
    let mut query = ctx.query_mut::<(&mut Sprite, &mut Animation)>();
    for (_, (sprite, animation)) in query.iter_mut() {
        animation.elapsed += delta;
        if animation.elapsed >= animation.interval {
            animation.elapsed = Duration::ZERO;
            sprite.atlas_index = (sprite.atlas_index + 1) % animation.frames;
        }
    }
}

let atlas = ImageAtlas::from_images(
    0,
    &[Image::from_raw_text("(o)"), Image::from_raw_text("(-)")],
);
let source = ImageSource::Atlas(atlas);
# let mut app = App::new();
# app.add_systems(ScheduleStage::Update, animate);
# app.update();
# assert_eq!(source.size(), Size::new(3, 1));
```

## ImageSource

`Sprite`が使うアセットの型で、`Single(Image)`または`Atlas(ImageAtlas)`です。

| メソッド | 説明 |
|---|---|
| `size()` | 1枚の大きさ |
| `cells() -> Option<&[Cell]>` | 1枚の画像、またはアトラスの現在の画像のセル |
| `cells_at(index) -> Option<&[Cell]>` | 指定した番号の画像のセル。`Single`では`0`だけが有効です |

## 描画順

前後関係は、次の順で決まります。

1. `Camera::order`が大きい方が手前
2. スプライトの`priority`が大きい方が手前
3. どちらも同じなら、後から描いた方が手前。種類が違えば`Sprite`、`TextSprite`、`CellsSprite`、`PixelCanvas`の順、同じ種類ならエンティティのスロット番号順に描かれます

`Layer`の数値は前後関係に影響しません。

文字、文字色、背景色は別々に合成されます。手前のセルの一部が透明なら、その部分だけ下の内容が見えます。

## 独自のスプライト

`RenderableSprite`を実装し、`render_sprite::<T>`を`RenderSpritesSet`に登録します。

```rust,noplayground
use clione::{
    DefaultRenderPlugin,
    clione_render::{RenderableSprite, render_sprite},
    prelude::*,
};

struct Gauge {
    cells: Vec<Cell>,
}

impl RenderableSprite for Gauge {
    fn cells(&self) -> Option<&[Cell]> {
        Some(&self.cells)
    }
    fn size(&self) -> Size {
        Size::new(self.cells.len() as u16, 1)
    }
    fn priority(&self) -> i32 {
        10
    }
    fn center(&self) -> Vec2 {
        Vec2::ZERO
    }
    fn layer(&self) -> Layer {
        Layer(0)
    }
    fn active(&self) -> bool {
        true
    }
}

let mut app = App::new();
app.add_plugins(DefaultRenderPlugin {
    output_frame_size: Size::new(80, 24),
});
app.add_systems_in_set(
    ScheduleStage::RenderPrepare,
    RenderSpritesSet,
    render_sprite::<Gauge>,
)
.unwrap();
# app.update();
```

`cells`が`None`を返すと何も描かれません。`clear_output_frame`は`OutputFrame`を消去するシステムで、`DefaultRenderPlugin`が登録します。
