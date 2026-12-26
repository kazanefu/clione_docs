# ターミナル

`clione_terminal`は、[crossterm](https://crates.io/crates/crossterm)を使ってターミナルの入出力を行います。通常は`DefaultPlugin`に任せれば、直接操作する必要はありません。

## TerminalRenderPlugin

`Render`ステージで、`OutputFrame`を標準出力に表示します。

- プラグインを追加した時点で、代替画面に切り替え、カーソルを隠し、行の折り返しを無効にします。
- 書き込みは[別のスレッド](#terminaloutput)で行います。ターミナルが遅い場合は途中のフレームを飛ばして最新のフレームを表示するため、**ゲームは遅くなりません**。
- 最初のフレームは全体を、それ以降は**変更されたセルだけ**を出力します。ターミナルの大きさが変わると、全体を描き直します。
- ターミナルからはみ出す部分は出力しません。
- 同期更新(synchronized update)に対応したターミナルでは、描画途中の画面が見えません。
- `OutputFrame`リソースが必要です。`DefaultRenderPlugin`を使わない場合は、自分で登録してください。
- プラグインの追加時に標準出力へ書き込めなければパニックします。実行中の書き込みに失敗した場合は、`AppExit`を要求し、終了後に標準エラー出力へエラーを表示します。

## TerminalInputPlugin

`PreInput`ステージで入力を読み取り、[`InputEvent`](./input.md#inputevent)を送ります。

- 入力を待たないため、ゲームループは止まりません。
- 1 tickに処理するイベントは最大256個です。残りは次のtickで処理します。
- Kittyキーボードプロトコル、ブラケットペースト、フォーカスの通知を有効にします。対応していないターミナルでも、通常のキー入力は使えます。
- [`InputSettings::mouse_capture`](./input.md#inputsettings)が`true`の間は、マウスのイベントも読み取ります。連続した移動は1つにまとめます。
- 読み取りに失敗すると、エラーを記録して`AppExit`を要求します。

### Ctrl+C

rawモードでは、Ctrl+Cは通常のキー入力です。`InputEvent::Quit`が送られ、`KeyboardInput::quit_requested()`が`true`になりますが、**ゲームは自動では終了しません**。終了処理は[`AppExit`](./app.md#appexit)で行ってください。

キーではなくプロセスへのシグナルとして届いた場合は、`InputEvent::Quit`を送るとともに`AppExit`も要求します。

## 終了時の復元

`App::run`が終わると、ターミナルは元の状態に戻ります。`TerminalOutput`と`TerminalInput`が破棄されたときにも復元されるため、途中でパニックした場合も元に戻ります。`panic = "abort"`を設定した場合は、パニックの時点で主なモードを復元します。`std::process::exit`で終了した場合は復元されません。

終了後、標準エラー出力に入力の状態が1行表示されます。

```text
clione_terminal: input status: mode=Raw, raw_mode=used and restored, kitty_keyboard=enabled and restored, bracketed_paste=enabled and restored, ctrl_c_handler=installed, last_error=none
```

### パニックのメッセージ

代替画面を使っている間のパニックのメッセージは保留され、**ターミナルが復元された後に**標準エラー出力へ表示されます。`RUST_BACKTRACE=1`を設定すると、バックトレースも表示されます。

`TerminalRenderPlugin`より前に設定したパニックフックは、保留されたパニックでは呼ばれません。`panic = "abort"`の場合は、復元の後に呼ばれます。

## デバッグ出力

ゲームの実行中に`println!`や`eprintln!`を使うと、画面が乱れます。ログを出力したい場合は、`eprintln!`を使い、標準エラー出力をファイルに保存してください。

```sh
cargo run 2> debug.log
```

## ターミナルの大きさに合わせる

| 使うもの | 役割 |
|---|---|
| `clione::terminal_size() -> io::Result<Size>` | 現在のターミナルの大きさを返します。ターミナルで実行していない場合は失敗します |
| `FrameResizePlugin` | ターミナルの大きさが変わったときに、`OutputFrame`の大きさを合わせます |

起動時の大きさには`terminal_size`を、その後の変化には`FrameResizePlugin`を使います。

```rust,noplayground,no_run
use clione::{prelude::*, terminal_size};

let mut app = App::new();
app.add_plugins(DefaultPlugin {
    output_frame_size: terminal_size().unwrap_or(Size::new(80, 24)),
})
.add_plugins(FrameResizePlugin::default());
```

`FrameResizePlugin`は、`DefaultPlugin`または`DefaultRenderPlugin`より後に追加してください。

- `max_size: Size`フィールドで、フレームの最大の大きさを制限できます。既定では制限しません。
- `target_rect`が**フレーム全体と一致するカメラ**は、大きさも一緒に変わります。それ以外のカメラと、すべてのカメラの`center`は変わりません。
- 大きさは`Input`ステージで変わるため、同じtickの`Update`から新しい大きさを参照できます。

画面の中央を保つ場合や、`PixelCanvas`を画面全体に広げる場合は、フレームの大きさに合わせて更新します。

```rust,noplayground
use clione::{clione_render::Camera, prelude::*};

fn fit_to_frame(ctx: &mut SystemContext) {
    let size = ctx.resource::<OutputFrame>().unwrap().frame.size();

    let mut cameras = ctx.query_mut::<&mut Camera>();
    for (_, camera) in cameras.iter_mut() {
        camera.center = Vec2::new(f32::from(size.width / 2), f32::from(size.height / 2));
    }

    let pixels = Size::new(size.width, size.height * 2);
    let mut canvases = ctx.query_mut::<&mut PixelCanvas>();
    for (_, canvas) in canvases.iter_mut() {
        if canvas.pixel_size() != pixels {
            canvas.resize(pixels); // 内容は消えます
        }
    }
}
# let mut app = App::new();
# app.add_plugins(clione::DefaultRenderPlugin { output_frame_size: Size::new(4, 4) })
#     .add_plugins(InputPlugin)
#     .add_plugins(FrameResizePlugin::default())
#     .add_systems(ScheduleStage::Update, fit_to_frame);
# let camera = app.world_mut().spawn();
# app.world_mut().insert(camera, Camera { target_rect: Rect::new(Vec2i::new(0, 0), Size::new(4, 4)), ..Default::default() });
# let canvas = app.world_mut().spawn();
# app.world_mut().insert(canvas, PixelCanvas::new(Size::new(4, 8)));
# app.world_mut().send_message(InputEvent::Resize(Size::new(9, 7)));
# app.update();
# assert_eq!(app.world().resource::<OutputFrame>().unwrap().frame.size(), Size::new(9, 7));
# assert_eq!(app.world().get::<Camera>(camera).unwrap().target_rect.size, Size::new(9, 7));
# assert_eq!(app.world().get::<Camera>(camera).unwrap().center, Vec2::new(4.0, 3.0));
# assert_eq!(app.world().get::<PixelCanvas>(canvas).unwrap().pixel_size(), Size::new(9, 14));
```

## TerminalOutput

出力用のスレッドを管理するリソースです。`TerminalRenderPlugin`が登録し、毎tick `OutputFrame`を渡します。通常は直接操作する必要はありません。

| メソッド | 説明 |
|---|---|
| `submit(&frame)` | フレームを渡します。まだ書き込まれていないフレームは置き換えられます。書き込みは待ちません |
| `invalidate()` | 次のフレームで画面を消去し、全体を描き直します。ほかのプログラムが画面に書き込んだときに使います |
| `set_terminal_size(size)` | 出力する範囲を設定します。次のフレームで全体を描き直します |
| `flush()` | 最後に渡したフレームが書き込まれるまで待ちます。描画速度の測定用です |
| `is_stopped() -> bool` | エラーまたは`close`でスレッドが終了したかどうか |
| `take_error() -> Option<io::Error>` | スレッドを止めたエラーを取り出します |
| `close(&mut self)` | スレッドを止め、ターミナルを復元します。その後に渡したフレームは無視されます |

## TerminalRenderer

`TerminalRenderer<W: Write>`は、フレームをターミナル用の出力に変換します。`TerminalRenderPlugin`では出力用のスレッドが所有するため、リソースとしては取得できません。

| メソッド | 説明 |
|---|---|
| `new(writer)` | 出力先を指定して作ります |
| `render(&frame) -> io::Result<()>` | フレームを表示します |
| `invalidate()` | 表示内容の記録を消し、次回に画面を消去して全体を描き直します |
| `set_visible_size(size)` | 出力する範囲を`Option<Size>`で制限します。既定の`None`では全体を出力します |
| `set_synchronized(enabled)` | 同期更新を使うかどうか。既定は`false`です |
| `enter_alternate_screen()` | 代替画面に切り替えます |
| `hide_cursor()` | カーソルを隠します |
| `disable_wrap()` | 行の折り返しを無効にします |
| `restore_terminal()` | 変更したモードをすべて元に戻します |

文字のないセルと制御文字は、空白として表示されます。全角文字の扱いは[文字の幅](./frame.md#文字の幅)を参照してください。

任意の`Write`に出力できるため、単独でも使えます。

```rust,noplayground
use clione::prelude::*;

let mut output = Vec::new();
let mut renderer = TerminalRenderer::new(&mut output);
let mut frame = Frame::new(Size::new(10, 2));
frame.set(Vec2i::new(3, 1), Cell::new('@'));
renderer.render(&frame).unwrap();
drop(renderer);
assert!(String::from_utf8(output).unwrap().contains('@'));
```

## TerminalInput

ターミナル入力の状態を持つリソースです。入力モードを変更するときは、このリソースではなく[`InputSettings`](./input.md#inputsettings)を使ってください。プラグインが毎tick、設定の内容で上書きします。

| メソッド | 説明 |
|---|---|
| `is_raw_mode_active() -> bool` | rawモードが有効かどうか |
| `last_error() -> Option<&io::Error>` | 最後に起きたエラー |
| `take_error() -> Option<io::Error>` | 最後に起きたエラーを取り出します |
| `set_mode(mode) -> io::Result<()>` | 入力モードを切り替えます |
| `set_mouse_capture(enabled) -> io::Result<()>` | マウスのイベントを切り替えます。rawモードでだけ有効です |
| `poll_events() -> io::Result<&[InputEvent]>` | 届いているイベントを読み取ります |
| `shutdown() -> io::Result<()>` | 通常の入力モードに戻します |

`set_mode`、`set_mouse_capture`、`poll_events`、`shutdown`は、プラグインを使わずに`TerminalInput::default()`を単独で使う場合のためのものです。
