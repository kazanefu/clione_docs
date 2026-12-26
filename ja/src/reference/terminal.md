# ターミナル

`clione_terminal`は、[crossterm](https://crates.io/crates/crossterm)を使ってターミナルの入出力を行います。通常は`DefaultPlugin`に任せれば、直接操作する必要はありません。

## TerminalRenderPlugin

`Render`ステージで、`OutputFrame`を標準出力に表示します。

- プラグインを追加した時点で、代替画面に切り替え、カーソルを隠し、行の折り返しを無効にします。
- 最初のフレームは全体を、それ以降は**変更されたセルだけ**を出力します。
- `OutputFrame`リソースが必要です。`DefaultRenderPlugin`を使わない場合は、自分で登録してください。
- 標準出力に書き込めない場合はパニックします。

## TerminalInputPlugin

`PreInput`ステージで入力を読み取り、[`InputEvent`](./input.md#inputevent)を送ります。

- 入力を待たないため、ゲームループは止まりません。
- 1 tickに処理するイベントは最大256個です。残りは次のtickで処理します。
- Kittyキーボードプロトコルとブラケットペーストを有効にします。対応していないターミナルでも、通常のキー入力は使えます。
- 読み取りに失敗すると、エラーを記録して`AppExit`を要求します。

### Ctrl+C

rawモードでは、Ctrl+Cは通常のキー入力です。`InputEvent::Quit`が送られ、`KeyboardInput::quit_requested()`が`true`になりますが、**ゲームは自動では終了しません**。終了処理は[`AppExit`](./app.md#appexit)で行ってください。

キーではなくプロセスへのシグナルとして届いた場合は、`InputEvent::Quit`を送るとともに`AppExit`も要求します。

## 終了時の復元

`App::run`が終わると、ターミナルは元の状態に戻ります。`TerminalRenderer`と`TerminalInput`が破棄されたときにも復元されるため、途中でパニックした場合も、通常は元に戻ります。ただし、`panic = "abort"`を設定した場合や、`std::process::exit`で終了した場合は復元されません。

終了後、標準エラー出力に入力の状態が1行表示されます。

```text
clione_terminal: input status: mode=Raw, raw_mode=used and restored, kitty_keyboard=enabled and restored, bracketed_paste=enabled and restored, ctrl_c_handler=installed, last_error=none
```

## デバッグ出力

ゲームの実行中に`println!`や`eprintln!`を使うと、画面が乱れます。パニックのメッセージも代替画面に表示されるため、復元とともに消えてしまいます。標準エラー出力をファイルに保存すると、両方を確認できます。

```sh
cargo run 2> debug.log
```

この場合は、`eprintln!`をログの出力に使えます。

## TerminalRenderer

`TerminalRenderer<W: Write>`は、フレームをターミナル用の出力に変換します。`TerminalRenderPlugin`は、`TerminalRenderer<Stdout>`をリソースとして登録します。

| メソッド | 説明 |
|---|---|
| `new(writer)` | 出力先を指定して作ります |
| `render(&frame) -> io::Result<()>` | フレームを表示します |
| `invalidate()` | 表示内容の記録を消し、次回に全体を描き直します |
| `enter_alternate_screen()` | 代替画面に切り替えます |
| `hide_cursor()` | カーソルを隠します |
| `disable_wrap()` | 行の折り返しを無効にします |
| `restore_terminal()` | 変更したモードをすべて元に戻します |

文字のないセルと制御文字は、空白として表示されます。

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

### ターミナルの大きさに合わせる

`OutputFrame`の大きさは自動では変わりません。ターミナルに合わせるには、`InputEvent::Resize`を受け取って更新します。

```rust,noplayground
use clione::{clione_render::Camera, prelude::*};
use std::io::Stdout;

fn follow_terminal_size(ctx: &mut SystemContext) {
    let mut events = ctx.message_reader::<InputEvent>().unwrap();
    let resized = events.read().filter_map(|event| match event {
        InputEvent::Resize(size) => Some(*size),
        _ => None,
    });
    let Some(size) = resized.last() else {
        return;
    };

    *ctx.resource_mut::<OutputFrame>().unwrap() = OutputFrame::new(size);
    if let Some(renderer) = ctx.resource_mut::<TerminalRenderer<Stdout>>() {
        // ターミナル側の表示が崩れている可能性があるため、全体を描き直します
        renderer.invalidate();
    }
    let mut cameras = ctx.query_mut::<&mut Camera>();
    for (_, camera) in cameras.iter_mut() {
        camera.target_rect.size = size;
    }
}
# let mut app = App::new();
# app.add_plugins(clione::DefaultRenderPlugin { output_frame_size: Size::new(4, 4) }).add_plugins(InputPlugin);
# app.add_systems(ScheduleStage::Update, follow_terminal_size);
# app.world_mut().send_message(InputEvent::Resize(Size::new(9, 7)));
# app.update();
# assert_eq!(app.world().resource::<OutputFrame>().unwrap().frame.size(), Size::new(9, 7));
```

`Resize`は大きさが変わったときにだけ送られます。起動時の大きさはClioneからは取得できないため、crosstermの`terminal::size()`などを使ってください。

## TerminalInput

ターミナル入力の状態を持つリソースです。入力モードを変更するときは、このリソースではなく[`InputSettings`](./input.md#inputsettings)を使ってください。プラグインが毎tick、設定の内容で上書きします。

| メソッド | 説明 |
|---|---|
| `is_raw_mode_active() -> bool` | rawモードが有効かどうか |
| `last_error() -> Option<&io::Error>` | 最後に起きたエラー |
| `take_error() -> Option<io::Error>` | 最後に起きたエラーを取り出します |
| `set_mode(mode) -> io::Result<()>` | 入力モードを切り替えます |
| `poll_events() -> io::Result<&[InputEvent]>` | 届いているイベントを読み取ります |
| `shutdown() -> io::Result<()>` | 通常の入力モードに戻します |

`set_mode`、`poll_events`、`shutdown`は、プラグインを使わずに`TerminalInput::default()`を単独で使う場合のためのものです。
