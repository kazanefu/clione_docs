# 入力

`TerminalInputPlugin`がターミナルから読み取った入力を`InputEvent`として送り、`InputPlugin`がそれを`KeyboardInput`と`TextInput`に反映します。どちらも`DefaultPlugin`に含まれます。

| 使うもの | 用途 |
|---|---|
| `KeyboardInput` | 移動や決定などの操作 |
| `TextInput` | 名前の入力など、文字列の入力 |
| `InputEvent`メッセージ | 修飾キーの判定、リサイズ、入力の順序が必要な処理 |

## KeyboardInput

```rust,noplayground
use clione::prelude::*;

struct Player;

fn move_player(ctx: &mut SystemContext) {
    let input = ctx.resource::<KeyboardInput>().unwrap();
    let mut direction = Vec2::ZERO;
    if input.just_pressed(Key::Left) {
        direction.x -= 1.0;
    }
    if input.just_pressed(Key::Right) || input.just_pressed(Key::Char('d')) {
        direction.x += 1.0;
    }

    let mut players = ctx.query_mut::<(&mut Transform, With<Player>)>();
    for (_, (transform, _)) in players.iter_mut() {
        transform.translate(direction);
    }
}
# let mut app = App::new();
# app.add_plugins(InputPlugin).add_systems(ScheduleStage::Update, move_player);
# app.update();
```

| メソッド | 説明 |
|---|---|
| `just_pressed(key) -> bool` | このtickに押されたかどうか。長押しによるキーリピートも含みます |
| `pressed(key) -> bool` | 押されているかどうか。押されたtickも含みます |
| `just_released(key) -> bool` | このtickに離されたかどうか |
| `get(key) -> InputState` | キーの状態 |
| `quit_requested() -> bool` | このtickにCtrl+Cなどで終了が要求されたかどうか |

`key`には`Key`または`KeyCode`を渡せます(`KeyIdentifier`トレイト)。

`InputState`は`JustPressed`、`Pressed`、`JustReleased`、`Released`のいずれかです。

### キーを離したことの検出

キーを離したことを通知しないターミナルがあります。その場合、一度押したキーの`pressed`は**`true`のまま**になります。

- Windowsでは常に通知されます。
- それ以外では、Kittyキーボードプロトコルに対応したターミナルで通知されます。
- 判定の結果は[`TerminalCapabilities::key_release`](#inputsettings)で確認できますが、実際より楽観的な値になることがあります。

すべての環境で動かしたいゲームでは、`just_pressed`を使ってください。ターミナルがキーリピートを送るため、長押しにも反応します。

### 1 tickの間に押して離した場合

同じtickの中でキーが押されて離されると、`just_released`だけが`true`になり、**`just_pressed`は`false`**になります。tickの間隔が長いゲームで入力の取りこぼしが問題になる場合は、`InputEvent`を直接読み取ってください。

## TextInput

キーボードの配列や貼り付けを反映したテキストです。

| メソッド | 説明 |
|---|---|
| `just_received() -> Option<&str>` | このtickに入力されたテキスト |
| `received() -> &str` | 最後に入力されたテキスト。過去のtickのものを含みます |

```rust,noplayground
# use clione::prelude::*;
struct PlayerName(String);

fn edit_name(ctx: &mut SystemContext) {
    let text = ctx.resource::<TextInput>().unwrap();
    let keys = ctx.resource::<KeyboardInput>().unwrap();
    let name = ctx.resource_mut::<PlayerName>().unwrap();
    if let Some(text) = text.just_received() {
        name.0.push_str(text);
    }
    if keys.just_pressed(Key::Backspace) {
        name.0.pop();
    }
}
# let mut app = App::new();
# app.add_plugins(InputPlugin).insert_resource(PlayerName(String::new()));
# app.add_systems(ScheduleStage::Update, edit_name);
# app.world_mut().send_message(InputEvent::Text("abc".into()));
# app.update();
# assert_eq!(app.world().resource::<PlayerName>().unwrap().0, "abc");
```

貼り付けたテキストには、改行などの制御文字が含まれることがあります。

## Key

キーボード配列や修飾キーを反映した、論理的なキーです。

| バリアント | キー |
|---|---|
| `Char(char)` | 文字キー。スペースは`Key::Char(' ')` |
| `Enter`、`Escape`、`Backspace` | 各キー |
| `Up`、`Down`、`Left`、`Right` | 矢印キー |
| `Code(KeyCode)` | それ以外のキー。例: `Key::Code(KeyCode::Tab)`、`Key::Code(KeyCode::F1)` |

`Key::Char('a')`と`Key::Char('A')`は**別のキー**です。Caps LockやShiftに左右されないようにするには、両方を調べます。

## KeyCode

キーの物理的な位置を、USキーボードの名前で表します。

**ターミナルからの入力では、文字キーの`KeyCode`は得られません**。`KeyCode::KeyA`や`KeyCode::Space`を調べても常に`false`になるので、`Key::Char`を使ってください。ターミナル入力で得られる`KeyCode`は、次のものだけです。

- `Escape`、`Enter`、`Backspace`、`Tab`、`Delete`、`Insert`
- `ArrowUp`、`ArrowDown`、`ArrowLeft`、`ArrowRight`、`Home`、`End`、`PageUp`、`PageDown`
- `F1`〜`F35`
- `CapsLock`、`ScrollLock`、`NumLock`、`PrintScreen`、`Pause`、`ContextMenu`、`Numpad5`

実際にどのキーが届くかは、ターミナルによって異なります。Shift+Tabも`Tab`として届きます。

すべてのバリアントは次のとおりです。

| 分類 | バリアント |
|---|---|
| 文字 | `KeyA`〜`KeyZ`、`Digit0`〜`Digit9`、`Space` |
| 記号 | `Backquote`、`Backslash`、`BracketLeft`、`BracketRight`、`Comma`、`Equal`、`Minus`、`Period`、`Quote`、`Semicolon`、`Slash`、`IntlBackslash`、`IntlRo`、`IntlYen` |
| 修飾 | `ShiftLeft`、`ShiftRight`、`ControlLeft`、`ControlRight`、`AltLeft`、`AltRight`、`SuperLeft`、`SuperRight`、`CapsLock`、`Fn`、`FnLock`、`Meta`、`Hyper` |
| 編集 | `Enter`、`Tab`、`Backspace`、`Delete`、`Insert`、`ContextMenu`、`Help` |
| 移動 | `ArrowUp`、`ArrowDown`、`ArrowLeft`、`ArrowRight`、`Home`、`End`、`PageUp`、`PageDown` |
| 日本語、韓国語 | `Convert`、`NonConvert`、`KanaMode`、`Hiragana`、`Katakana`、`Lang1`〜`Lang5` |
| テンキー | `NumLock`、`Numpad0`〜`Numpad9`、`NumpadAdd`、`NumpadSubtract`、`NumpadMultiply`、`NumpadDivide`、`NumpadDecimal`、`NumpadComma`、`NumpadEnter`、`NumpadEqual`、`NumpadBackspace`、`NumpadClear`、`NumpadClearEntry`、`NumpadHash`、`NumpadStar`、`NumpadParenLeft`、`NumpadParenRight`、`NumpadMemoryAdd`、`NumpadMemoryClear`、`NumpadMemoryRecall`、`NumpadMemoryStore`、`NumpadMemorySubtract` |
| ファンクション | `Escape`、`F1`〜`F35`、`PrintScreen`、`ScrollLock`、`Pause` |
| ブラウザ | `BrowserBack`、`BrowserFavorites`、`BrowserForward`、`BrowserHome`、`BrowserRefresh`、`BrowserSearch`、`BrowserStop` |
| メディア | `MediaPlayPause`、`MediaSelect`、`MediaStop`、`MediaTrackNext`、`MediaTrackPrevious`、`AudioVolumeDown`、`AudioVolumeMute`、`AudioVolumeUp` |
| システム | `Eject`、`LaunchApp1`、`LaunchApp2`、`LaunchMail`、`Power`、`Sleep`、`WakeUp`、`Turbo`、`Abort`、`Resume`、`Suspend` |
| Sunキーボード | `Again`、`Copy`、`Cut`、`Find`、`Open`、`Paste`、`Props`、`Select`、`Undo` |

## InputEvent

| バリアント | 説明 |
|---|---|
| `Keyboard(KeyboardEvent)` | キーが押された、または離された |
| `Text(String)` | テキストが入力された、または貼り付けられた |
| `Resize(Size)` | ターミナルの大きさが変わった |
| `Quit` | 終了が要求された |

文字を入力すると、`Keyboard`と`Text`の両方が送られます。CtrlまたはAltを押している間は、`Text`は送られません。Ctrl+Cでは`Keyboard`と`Quit`が送られます。

### KeyboardEvent

| フィールド | 型 | 説明 |
|---|---|---|
| `key` | `Key` | 論理的なキー |
| `key_code` | `Option<KeyCode>` | キーの位置。得られなければ`None` |
| `modifiers` | `KeyboardModifiers` | 修飾キー |
| `state` | `ButtonState` | `Pressed`または`Released`。キーリピートは`Pressed`です |

### KeyboardModifiers

| 項目 | 説明 |
|---|---|
| `SHIFT`、`CONTROL`、`ALT`、`SUPER`、`HYPER`、`META` | 修飾キー |
| `CAPS_LOCK`、`NUM_LOCK` | ロックの状態 |
| `KEYPAD` | テンキーからの入力 |
| `contains(other) -> bool` | `other`のフラグをすべて含むかどうか |
| `a \| b`、`a \|= b` | フラグを組み合わせます |
| `bits()`、`from_bits_truncate(bits)` | ビット値との変換 |

`KeyboardInput`は修飾キーの状態を持ちません。Ctrl+Sのような組み合わせは、イベントから判定します。

```rust,noplayground
# use clione::prelude::*;
fn shortcuts(ctx: &mut SystemContext) {
    let Some(mut events) = ctx.message_reader::<InputEvent>() else {
        return;
    };
    for event in events.read() {
        if let InputEvent::Keyboard(keyboard) = event
            && keyboard.state == ButtonState::Pressed
            && keyboard.modifiers.contains(KeyboardModifiers::CONTROL)
            && keyboard.key == Key::Char('s')
        {
            // 保存の処理
        }
    }
}
# let mut app = App::new();
# app.add_plugins(InputPlugin).add_systems(ScheduleStage::Update, shortcuts);
# app.update();
```

## InputSettings

入力の設定を持つリソースです。

| 項目 | 説明 |
|---|---|
| `mode: InputMode` | 入力モード |
| `capabilities: TerminalCapabilities` | 検出されたターミナルの機能 |
| `set_mode(mode)` | 入力モードを変更します。次の`PreInput`で反映されます |

| `InputMode` | 説明 |
|---|---|
| `Raw`(既定) | キーをすぐに受け取ります。入力した文字は画面に表示されません |
| `Line` | 通常のターミナルのモードに戻します。行の読み取りは未実装のため、**イベントは送られません** |

| `TerminalCapabilities`のフィールド | 説明 |
|---|---|
| `key_code` | 拡張キーボード入力が有効かどうか |
| `key_release` | キーを離したことが通知されるかどうか |

どちらの型も`KeyCodeSupport`で、`Supported`、`Unsupported`、`Unknown`のいずれかです。`Startup`で設定されます。ターミナルは要求に応答しないため、`Supported`でも実際には対応していないことがあります。

## 入力を自分で送る

`InputEvent`を送れば、ターミナル以外の入力元やテストからも操作できます。例は[テスト](./app.md#テスト)を参照してください。
