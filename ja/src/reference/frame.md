# セルとフレーム

描画の基礎になる型です。すべて`prelude`に含まれます。

## Size

セル単位の大きさです。公開フィールドは`width: u16`と`height: u16`で、`Size::new(width, height)`で作ります。

## Rect

セル単位の長方形です。公開フィールドは左上の位置`min: Vec2i`と、大きさ`size: Size`です。

| メソッド | 説明 |
|---|---|
| `new(min, size)` | 長方形を作ります |
| `contains(point) -> bool` | 点が内側にあるかどうか。右端と下端は含みません |

## Color

| バリアント | 説明 |
|---|---|
| `Default` | ターミナルの既定の色。**不透明**です |
| `Indexed(u8)` | 256色パレットの番号 |
| `Rgb { r, g, b }` | RGBカラー。`Color::rgb(r, g, b)`でも作れます |
| `Transparent` | 色を持たず、下に描かれた色が見えます |

| メソッド | 説明 |
|---|---|
| `convert_transparent_to_default()` | `Transparent`を`Default`に変換します |
| `convert_to_rgb()` | `Rgb`に変換します。`Default`と`Transparent`は`Default`になります |

`convert_to_rgb`は、`Indexed`の番号を赤3ビット、緑3ビット、青2ビットとして解釈します。これは一般的なターミナルの256色パレットとは異なるため、見た目の色とは一致しません。

RGBカラーに対応していないターミナルでは、`Indexed`を使ってください。

## Cell

1マス分の文字と色です。

| フィールド | 型 | 説明 |
|---|---|---|
| `glyph` | `Option<char>` | 文字。`None`なら下の文字が見えます。全角文字は[右隣のセルも使います](#文字の幅) |
| `foreground` | `Color` | 文字色 |
| `background` | `Color` | 背景色 |

| 項目 | 文字 | 色 |
|---|---|---|
| `Cell::new('@')` | `'@'` | `Default` |
| `Cell::default()` | なし | `Default` |
| `Cell::transparent()` | なし | `Transparent` |

| メソッド | 説明 |
|---|---|
| `foreground(color)`、`background(color)` | 色を変えたセルを返します |
| `is_glyph_transparent()` | 文字がないかどうか |
| `is_transparent()` | 文字がなく、両方の色が`Transparent`かどうか |

```rust,noplayground
use clione::prelude::*;

let cell = Cell::new('@')
    .foreground(Color::rgb(255, 200, 0))
    .background(Color::Transparent);
assert_eq!(cell.glyph, Some('@'));
```

> `Cell::new`の背景色は`Color::Default`で、下に描かれた背景色を隠します。下の背景を残したい場合は、背景色を`Color::Transparent`にしてください。

### 文字の幅

ひらがな、漢字などの全角文字と多くの絵文字は、ターミナルで2列を占めます。Clioneでは、これらを**2つのセル**で表します。左のセルに文字を、右のセルに`Cell::WIDE_TAIL`を入れてください。

| 項目 | 説明 |
|---|---|
| `Cell::WIDE_TAIL` | 全角文字の右半分を表す文字(`'\0'`)。下のレイヤーの文字を隠します |
| `char_width(character) -> u16` | 文字が占める列数。`1`または`2` |
| `text_width(text) -> usize` | 1行のテキストが占める列数 |

`char_width`と`text_width`は`prelude`に含まれないため、`clione`からインポートします。

```rust,noplayground
use clione::{char_width, prelude::*, text_width};

assert_eq!(char_width('a'), 1);
assert_eq!(char_width('水'), 2);
assert_eq!(text_width("水 25%"), 6);

let cells = [Cell::new('水'), Cell::new(Cell::WIDE_TAIL)];
# let _ = cells;
```

- `TextSprite`と`Image::from_raw_text`は、`WIDE_TAIL`を自動で入れます。自分で入れる必要があるのは、`CellsSprite`や`OutputFrame`にセルを直接書く場合だけです。
- 右のセルが文字なし(`None`)でも表示されます。ただし、そこに下のレイヤーの文字があると、次の項目のとおり空白になります。
- 右のセルに別の文字がある場合や、右のセルが画面の外にある場合、全角文字は**空白**で表示されます。
- 左に全角文字がない`WIDE_TAIL`は、空白で表示されます。
- 結合文字や、複数の文字を組み合わせた絵文字には対応していません。`…`や`■`のようにターミナルの設定で幅が変わる文字は、1列として扱います。

## Layer

`Layer(pub i16)`は、カメラが描画対象を選ぶためのラベルです。**描画の前後関係は決めません**。前後関係については[描画順](./render.md#描画順)を参照してください。

## Frame

セルを並べた長方形の領域です。左上が`(0, 0)`です。

| メソッド | 説明 |
|---|---|
| `new(size)` | `Cell::default()`で埋めたフレームを作ります |
| `new_transparent(size)` | `Cell::transparent()`で埋めたフレームを作ります |
| `size()` | 大きさ |
| `get(point) -> Option<Cell>` | セルを返します。範囲外なら`None` |
| `set(point, cell) -> bool` | セルを置き換えます。範囲外なら`false` |
| `clear()`、`clear_transparent()` | 全体を`Cell::default()`、`Cell::transparent()`で埋めます |
| `cells() -> &[Cell]` | 全セルを行ごとに並べたスライス |
| `index(point) -> Option<usize>` | `cells()`の中での位置 |
| `iter()` | `(Vec2i, Cell)`のイテレータ |
| `project_from_frame(&source)` | 別のフレームの内容と大きさをコピーします |

## OutputFrame

すべてのカメラの描画先になるリソースです。`DefaultRenderPlugin`が登録します。

| フィールド | 説明 |
|---|---|
| `frame: Frame` | 合成された結果 |
| `glyph_order`、`foreground_order`、`background_order` | 各セルの文字、文字色、背景色を書き込んだ`(カメラのorder, 優先度)` |

| メソッド | 説明 |
|---|---|
| `new(size)` | 透明なフレームを作ります |
| `set(point, cell, camera_order, object_priority) -> bool` | 優先度を考慮してセルを描きます。範囲外なら`false` |
| `clear()` | 全体を透明にし、優先度の記録を消します |
| `resize(size)` | 大きさを変え、全体を透明にします |
| `refresh_rendered_order()` | 優先度の記録だけを消します |

`set`は、文字、文字色、背景色を**別々に**判定します。透明な部分と、より高い優先度ですでに描かれた部分は変更しません。優先度が同じなら、後から描いたものが残ります。

### 直接描画する

スプライトを使わずに、`OutputFrame`へ直接描くこともできます。毎tick消去されるため、`RenderPrepare`で消去の後に描きます。

```rust,noplayground
use clione::{DefaultRenderPlugin, prelude::*};

fn draw_border(ctx: &mut SystemContext) {
    let output = ctx.resource_mut::<OutputFrame>().unwrap();
    let size = output.frame.size();
    for x in 0..i32::from(size.width) {
        // カメラのorderを大きくすると、すべてのスプライトより手前になります
        output.set(Vec2i::new(x, 0), Cell::new('-'), i32::MAX, 0);
    }
}

let mut app = App::new();
app.add_plugins(DefaultRenderPlugin {
    output_frame_size: Size::new(10, 3),
});
app.add_systems_in_set(ScheduleStage::RenderPrepare, RenderSpritesSet, draw_border)
    .unwrap();
app.update();

let frame = &app.world().resource::<OutputFrame>().unwrap().frame;
assert_eq!(frame.get(Vec2i::new(9, 0)).unwrap().glyph, Some('-'));
```

## TerminalSize

`TerminalSize(pub Size)`は、ターミナルの大きさを表す型です。0.3.0でも、この型の値をリソースとして登録するプラグインはありません。現在の大きさは[`terminal_size`](./terminal.md#ターミナルの大きさに合わせる)で、大きさの変化は[`InputEvent::Resize`](./input.md#inputevent)で取得できます。
