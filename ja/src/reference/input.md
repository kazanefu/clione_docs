# 入力

`TerminalInputPlugin`がターミナルから読み取った入力を`InputEvent`として送り、`InputPlugin`がそれを`KeyboardInput`、`MouseInput`、`TextInput`に反映します。2つのプラグインは、どちらも`DefaultPlugin`に含まれます。

| 使うもの | 用途 |
|---|---|
| `KeyboardInput` | 移動や決定などの操作 |
| `MouseInput` | マウスの位置、ボタン、ホイール。[有効化](#マウスを有効にする)が必要です |
| `TextInput` | 名前の入力など、文字列の入力 |
| `InputEvent`メッセージ | 修飾キーの判定、リサイズ、フォーカス、入力の順序が必要な処理 |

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
| `just_pressed(key) -> bool` | このtickに押されたかどうか。既定では、長押しによるキーリピートも含みます |
| `pressed(key) -> bool` | 押されているかどうか。押されたtickも含みます |
| `just_released(key) -> bool` | このtickに離されたかどうか |
| `get(key) -> InputState` | キーの状態 |
| `quit_requested() -> bool` | このtickにCtrl+Cなどで終了が要求されたかどうか |

`key`には`Key`または`KeyCode`を渡せます(`KeyIdentifier`トレイト)。

`InputState`は`JustPressed`、`Pressed`、`JustReleased`、`Released`のいずれかです。このtickの変化を優先し、`JustPressed`、`JustReleased`、`Pressed`、`Released`の順に判定します。

### ゲーム向けの操作

既定では、キーリピートのたびに`just_pressed`が`true`になり、`Key::Char('a')`と`Key::Char('A')`は別のキーになります。ゲームの操作では、[`InputSettings::game()`](#inputsettings)を登録すると、どちらも無視できます。

```rust,noplayground
use clione::prelude::*;

let mut app = App::new();
app.add_plugins(InputPlugin); // DefaultPluginを使う場合は、その後に登録します
app.insert_resource(InputSettings::game());

fn jump(ctx: &mut SystemContext) {
    let input = ctx.resource::<KeyboardInput>().unwrap();
    if input.just_pressed(Key::Char('w')) {
        // 1回押すごとに1回だけ。ShiftやCaps Lockの影響も受けません
    }
}
# app.add_systems(ScheduleStage::Update, jump);
# app.update();
```

### キーを離したことの検出

キーを離したことを通知しないターミナルがあります。その場合、一度押したキーの`pressed`は**`true`のまま**になります。

- Windowsでは常に通知されます。
- それ以外では、Kittyキーボードプロトコルに対応したターミナルで通知されます。
- 対応しているかどうかは[`TerminalCapabilities::key_release`](#inputsettings)で確認できます。Windows以外では、**最初にキーが離されるまで`Unknown`**です。

すべての環境で動かしたいゲームでは、`just_pressed`を使ってください。通知のないターミナルではキーリピートが無視されないため、長押しにも反応します。

### フォーカスを失った場合

ターミナルがキーボードのフォーカスを失うと、押されていたキーとマウスのボタンはすべて離されたものとして扱われ、そのtickに`just_released`が`true`になります。フォーカスを通知しないターミナルでは行われません。

### 1 tickの間に押して離した場合

同じtickの中でキーが押されて離されると、`just_pressed`と`just_released`の**両方が`true`**になり、`pressed`は`false`になります。`get`は`JustPressed`を返します。

## MouseInput

マウスの状態を持つリソースです。

### マウスを有効にする

マウスは既定で無効です。有効にすると、ターミナルの文字をマウスで選択できなくなるためです。[`InputSettings`](#inputsettings)の`mouse_capture`を`true`にすると、次の`PreInput`から有効になります。`InputSettings::game()`でも有効になります。

```rust,noplayground
use clione::prelude::*;

fn enable_mouse(ctx: &mut SystemContext) {
    ctx.resource_mut::<InputSettings>().unwrap().mouse_capture = true;
}

fn shoot(ctx: &mut SystemContext) {
    let mouse = ctx.resource::<MouseInput>().unwrap();
    if mouse.just_pressed(MouseButton::Left)
        && let Some(cell) = mouse.position()
    {
        // cellに向けて発射する
#       let _ = cell;
    }
}

let mut app = App::new();
app.add_plugins(InputPlugin)
    .add_systems(ScheduleStage::Startup, enable_mouse)
    .add_systems(ScheduleStage::Update, shoot);
# app.update();
```

| メソッド | 説明 |
|---|---|
| `position() -> Option<Vec2i>` | ポインターの下にあるセル。左上が`(0, 0)`です。最初のイベントが届くまでは`None` |
| `just_moved() -> bool` | このtickに別のセルへ移動したかどうか |
| `scroll() -> Vec2i` | このtickのホイールの回転量。右と**下**が正です |
| `pressed(button) -> bool` | ボタンが押されているかどうか |
| `just_pressed(button) -> bool` | このtickに押されたかどうか |
| `just_released(button) -> bool` | このtickに離されたかどうか |
| `get(button) -> InputState` | ボタンの状態。判定の順序は`KeyboardInput`と同じです |

`button`は`MouseButton::Left`、`Right`、`Middle`のいずれかです。

- 押したボタンは、同じtickに離しても`just_pressed`が`true`になります。
- `mouse_capture`を`false`にすると、押されていたボタンは離された扱いになります。`position`は最後の値のままです。

### ワールドの位置に変換する

`position`は、`OutputFrame`の中の位置と一致します。ワールドの位置に変換するには、`Camera::frame_to_world(camera_position, cell)`を使います。

```rust,noplayground
use clione::{clione_render::Camera, prelude::*};

struct Cursor;

fn move_cursor(ctx: &mut SystemContext) {
    let Some(cell) = ctx.resource::<MouseInput>().unwrap().position() else {
        return;
    };
    let cameras = ctx.query::<(&Camera, &GlobalTransform)>();
    // 画面を分割している場合は、マウスが乗っているカメラを選びます
    let target = cameras
        .iter()
        .find(|(_, (camera, _))| camera.target_rect.contains(cell))
        .map(|(_, (camera, transform))| camera.frame_to_world(transform.translation(), cell));

    if let Some(target) = target {
        let mut cursors = ctx.query_mut::<(&mut Transform, With<Cursor>)>();
        for (_, (transform, _)) in cursors.iter_mut() {
            transform.translation = target;
        }
    }
}
# let mut app = App::new();
# app.add_plugins(clione::clione_core::CorePlugins).add_plugins(InputPlugin);
# app.add_systems(ScheduleStage::Update, move_cursor);
# let world = app.world_mut();
# let camera = world.spawn();
# world.insert(camera, Camera { target_rect: Rect::new(Vec2i::new(10, 0), Size::new(40, 20)), ..Default::default() });
# world.insert(camera, Transform::from_translation(Vec2::new(100.0, 50.0)));
# let cursor = world.spawn();
# world.insert(cursor, Cursor);
# world.insert(cursor, Transform::default());
# world.send_message(InputEvent::Mouse(MouseEvent { position: Vec2i::new(12, 3), kind: MouseEventKind::Moved, modifiers: KeyboardModifiers::default() }));
# app.update();
# assert_eq!(app.world().get::<Transform>(cursor).unwrap().translation, Vec2::new(102.0, 53.0));
```

返されるのは、セルの左上の位置です。1セルに2ピクセルを描く[`PixelCanvas`](./render.md#pixelcanvas)では、キャンバスが画面の左上にあるとき、セル`(x, y)`の上側のピクセルは`(x, y * 2)`です。マウスの位置の細かさはセル単位なので、上下どちらのピクセルを指しているかはわかりません。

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

`Key::Char('a')`と`Key::Char('A')`は**別のキー**です。Caps LockやShiftに左右されないようにするには、[`InputSettings::ignore_letter_case`](#inputsettings)を`true`にします。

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
| `Mouse(MouseEvent)` | マウスが操作された |
| `Resize(Size)` | ターミナルの大きさが変わった |
| `FocusGained` | ターミナルがキーボードのフォーカスを得た |
| `FocusLost` | ターミナルがキーボードのフォーカスを失った |
| `Quit` | 終了が要求された |

今後バリアントが増える可能性があるため(`#[non_exhaustive]`)、`match`には`_ => {}`のような分岐が必要です。

文字を入力すると、`Keyboard`と`Text`の両方が送られます。CtrlまたはAltを押している間は、`Text`は送られません。Ctrl+Cでは`Keyboard`と`Quit`が送られます。

### KeyboardEvent

| フィールド | 型 | 説明 |
|---|---|---|
| `key` | `Key` | 論理的なキー |
| `key_code` | `Option<KeyCode>` | キーの位置。得られなければ`None` |
| `modifiers` | `KeyboardModifiers` | 修飾キー |
| `state` | `ButtonState` | `Pressed`または`Released`。キーリピートは`Pressed`です |

### MouseEvent

| フィールド | 型 | 説明 |
|---|---|---|
| `position` | `Vec2i` | ポインターの下にあるセル |
| `kind` | `MouseEventKind` | 操作の種類 |
| `modifiers` | `KeyboardModifiers` | 押されている修飾キー |

| `MouseEventKind` | 説明 |
|---|---|
| `Pressed(MouseButton)` | ボタンが押された |
| `Released(MouseButton)` | ボタンが離された |
| `Moved` | ポインターが移動した。ドラッグも含みます |
| `Scrolled(Vec2i)` | ホイールが回された。右と下が正です |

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
| `mouse_capture: bool` | マウスのイベントを受け取るかどうか。次の`PreInput`で反映されます |
| `ignore_key_repeat: bool` | キーリピートを`just_pressed`に含めないかどうか |
| `ignore_letter_case: bool` | 大文字と小文字を同じキーとして扱うかどうか |
| `set_mode(mode)` | 入力モードを変更します。次の`PreInput`で反映されます |
| `game()` | 上の3つの`bool`をすべて`true`にした設定を作ります |

3つの`bool`は、既定ではすべて`false`です。

- `ignore_key_repeat`は、`capabilities.key_release`が`Supported`の間だけ効果があります。それ以外では、キーリピートと新しい入力を区別できないためです。
- `ignore_letter_case`は、`KeyboardInput`に渡す`Key`にも適用されます。`Key::Char('W')`と`Key::Char('w')`のどちらで調べても同じ結果になります。
- どちらも`KeyboardInput`にだけ影響し、`InputEvent`や`TextInput`は変わりません。
- `capabilities`は`Startup`で設定されます。設定全体を`InputSettings::game()`で置き換えるのは、**ゲームを開始する前**にしてください。実行中に変更するときは、`resource_mut`で個別のフィールドを書き換えます。

| `InputMode` | 説明 |
|---|---|
| `Raw`(既定) | キーをすぐに受け取ります。入力した文字は画面に表示されません |
| `Line` | 通常のターミナルのモードに戻します。行の読み取りは未実装のため、**イベントは送られません** |

| `TerminalCapabilities`のフィールド | 説明 |
|---|---|
| `key_code` | 拡張キーボード入力が有効かどうか |
| `key_release` | キーを離したことが通知されるかどうか |

どちらの型も`KeyCodeSupport`で、`Supported`、`Unsupported`、`Unknown`のいずれかです。`key_code`は、ターミナルが要求に応答しないため、`Supported`でも実際には対応していないことがあります。`key_release`は、Windowsでは最初から、それ以外では最初にキーが離されたときに`Supported`になります。

## 入力を自分で送る

`InputEvent`を送れば、ターミナル以外の入力元やテストからも操作できます。例は[テスト](./app.md#テスト)を参照してください。

`mouse_capture`が`false`の間は、マウスのボタンがtickごとに離された扱いになります。`InputEvent::Mouse`を送ってボタンの長押しを試す場合は、`true`にしてください。
