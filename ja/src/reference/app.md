# Appとプラグイン

## App

`App`は`World`(データ)と`Schedule`(システムの実行順序)を所有し、ゲームループを実行します。

```rust,noplayground,no_run
use clione::prelude::*;

fn main() {
    let mut app = App::new();
    app.add_plugins(DefaultPlugin {
        output_frame_size: Size::new(80, 24),
    })
    .add_systems(ScheduleStage::Update, quit);
    app.run();
}

fn quit(ctx: &mut SystemContext) {
    if ctx.resource::<KeyboardInput>().unwrap().quit_requested() {
        ctx.resource_mut::<AppExit>().unwrap().request();
    }
}
```

`App::new()`は、`AppExit`、`Time`、`VirtualTime`、`FixedTime`、`FrameRateLimit`の各リソースを最初から登録します。

### 実行

| メソッド | 説明 |
|---|---|
| `run(&mut self)` | `AppExit`が要求されるまでtickを繰り返し、その後に終了フックを実行します |
| `update(&mut self)` | 前回からの実時間を使って1 tickだけ実行します |
| `update_with_delta(&mut self, delta: Duration)` | 指定した経過時間で1 tickだけ実行します。テストに便利です |

`run`の速さは[`FrameRateLimit`](./time.md#frameratelimit)リソースで決まります。`App::new`の時点では制限がなく、`DefaultPlugin`を追加すると**最大60 tick/秒**になります。[フレームレートを制限する](#フレームレートを制限する)を参照してください。

### 登録

メソッドチェーンに使えるものは`&mut Self`を返します。

| メソッド | 戻り値 | 説明 |
|---|---|---|
| `add_plugins(plugin)` | `&mut Self` | プラグインの`build`をその場で呼び出します |
| `insert_resource(resource)` | `&mut Self` | リソースを追加、または置き換えます |
| `init_state(state)` | `&mut Self` | [ステート](./state.md)を初期値とともに登録します |
| `add_message::<T>()` | `&mut Self` | [メッセージ](./messages.md)の型を登録します。登録済みなら何もしません |
| `add_exit_hook(hook)` | `&mut Self` | `run`の終了時に呼ばれる`FnMut(&mut World)`を登録します |
| `add_systems(target, system)` | `&mut Self` | システムを登録します。**登録エラーは無視されます** |
| `try_add_systems(target, system)` | `Result<&mut Self, ScheduleError>` | `add_systems`と同じですが、エラーを返します |
| `add_system(stage, system)` | `Result<SystemId, ScheduleError>` | `&mut World`を受け取るシステムを登録し、IDを返します |
| `add_param_system(stage, system)` | `SystemId` | `&mut SystemContext`を受け取るシステムを登録し、IDを返します |
| `add_systems_in_set(stage, set, system)` | `Result<SystemId, ScheduleError>` | システムを[`SystemSet`](./schedule.md#systemset)に入れて登録します |
| `add_read_only_system(stage, system)` | `&mut Self` | `&World`を受け取る[読み取り専用システム](./schedule.md#読み取り専用システム)を登録します |
| `add_dependency(before, after)` | `Result<&mut Self, ScheduleError>` | 2つのシステムの順序を指定します |
| `add_set_dependency(before, after)` | `Result<&mut Self, ScheduleError>` | 2つのセットの順序を指定します |

各登録メソッドの違いは[システムとスケジュール](./schedule.md)で説明します。

### 参照

| メソッド | 戻り値 |
|---|---|
| `world()` / `world_mut()` | `&World` / `&mut World` |
| `schedule()` / `schedule_mut()` | `&Schedule` / `&mut Schedule` |
| `system_id(system)` | `Result<SystemId, ScheduleError>` |

## 1 tickの流れ

1回の`update`は、次の順に進みます。

1. 予約済みの`Commands`を適用し、`Time`、`VirtualTime`、`FixedTime`を進めます。
2. `Startup`のシステムを実行します(最初のtickのみ)。
3. ステートの遷移があれば、`OnExit`、`OnEnter`の順に実行します。
4. `FixedTime`にたまった時間の分だけ、`FixedUpdate`を0回以上実行します。
5. `PreInput` → `Input` → `PreUpdate` → `Update` → `PostUpdate` → `RenderPrepare` → `Render`の順に実行します。
6. 該当するメッセージが残っていれば、`OnMessage`のシステムを実行します。
7. 古いメッセージを破棄し、変更フラグをすべてリセットします。

`Commands`に積んだ変更は、**各システムの直後**に適用されます。

`DefaultPlugin`を使うと、各ステージでは次の処理が行われます。

| ステージ | 処理 |
|---|---|
| `Startup` | ターミナルをrawモードに切り替え、対応機能を調べます |
| `PreInput` | 前tickの入力状態をリセットし、入力モードとマウスの設定を反映して、ターミナルから入力を読み取ります |
| `Input` | 入力イベントを`KeyboardInput`、`MouseInput`、`TextInput`に反映します |
| `PreUpdate` | `Transform`から`GlobalTransform`を計算します |
| `PostUpdate` | 衝突を検出します |
| `RenderPrepare` | `OutputFrame`を消去し、スプライトを描き込みます |
| `Render` | フレームを出力用のスレッドに渡します。スレッドは、変わったセルだけをターミナルに書き込みます |

このため、`Update`での変更には次のような遅れが生じます。

| `Update`での操作 | 反映されるタイミング |
|---|---|
| `Transform`を変更する | 画面には**次のtick**で反映されます |
| 描画対象をスポーンする | **次のtick**で初めて表示されます |
| 親のないエンティティを動かす | 衝突判定には**同じtick**で反映されます |
| `State::set`を呼ぶ | 値はすぐに変わり、`OnExit`と`OnEnter`は**次のtick**の最初に実行されます |

## AppExit

`run`を止めるためのリソースです。

| メソッド | 説明 |
|---|---|
| `request(&mut self)` | 終了を要求します。実行中のtickは最後まで実行されます |
| `is_requested(&self) -> bool` | 終了が要求されたかどうかを返します |

終了の要求は取り消せません。`DefaultPlugin`を使うと、Ctrl+Cは通常のキー入力として届きます。**自動では終了しない**ため、このページ冒頭の`quit`のようなシステムを用意してください。

## 終了フック

`add_exit_hook`で登録した関数は、`run`が終了するときに登録順に呼ばれます。`update`や`update_with_delta`で実行している場合は呼ばれません。

`DefaultPlugin`より**後**に登録したフックは、ターミナルが元の画面に戻った後に呼ばれます。最終スコアなどを`println!`で表示する場所に適しています。

```rust,noplayground
# use clione::prelude::*;
struct Score(u32);

# let mut app = App::new();
app.insert_resource(Score(0));
app.add_exit_hook(|world| {
    println!("SCORE: {}", world.resource::<Score>().unwrap().0);
});
```

## Plugin

`Plugin`は、リソースやシステムの登録を1つにまとめるトレイトです。

```rust,ignore
pub trait Plugin {
    fn build(&self, app: &mut App);
}
```

```rust,noplayground
use clione::prelude::*;

struct Score(u32);

struct ScorePlugin {
    initial: u32,
}

impl Plugin for ScorePlugin {
    fn build(&self, app: &mut App) {
        app.insert_resource(Score(self.initial))
            .add_systems(ScheduleStage::Update, add_score);
    }
}

fn add_score(ctx: &mut SystemContext) {
    ctx.resource_mut::<Score>().unwrap().0 += 1;
}

let mut app = App::new();
app.add_plugins(ScorePlugin { initial: 10 });
app.update();
assert_eq!(app.world().resource::<Score>().unwrap().0, 11);
```

- `add_plugins`には、1回につき1つのプラグインを渡します。
- `build`はその場で実行されます。ほかのプラグインのリソースを使うプラグインは、そのプラグインより後に追加してください。
- 組み込みのプラグインを2回追加しないでください。システムの重複登録でパニックするものがあります。

## 組み込みプラグイン

| プラグイン | 内容 |
|---|---|
| `DefaultPlugin` | 次の6つを上から順に追加し、`FrameRateLimit::fps(60.0)`を登録します |
| `CorePlugins` | `TransformPlugin`を追加します |
| `DefaultRenderPlugin` | カメラとスプライトを`OutputFrame`に描画します |
| `CollisionPlugin` | 衝突を検出します |
| `InputPlugin` | 入力イベントから`KeyboardInput`、`MouseInput`、`TextInput`を更新します |
| `TerminalInputPlugin` | ターミナルから入力を読み取ります |
| `TerminalRenderPlugin` | `OutputFrame`をターミナルに表示します |
| `FrameResizePlugin` | フレームを[ターミナルの大きさに追従](./terminal.md#ターミナルの大きさに合わせる)させます。`DefaultPlugin`には含まれません |
| `AudioPlugin` | 音声を再生します(`clione_audio`)。`DefaultPlugin`には含まれません |
| `PixelPhysicsPlugin` | [ピクセル物理](./pxphysics.md)を実行します(`clione_pxphysics`)。`DefaultPlugin`には含まれません |

### DefaultPlugin

| フィールド | 型 | 説明 |
|---|---|---|
| `output_frame_size` | `Size` | 描画するフレームの大きさ(セル単位)。`FrameResizePlugin`を追加しない限り、ターミナルの大きさには追従しません |

追加した時点でターミナルが代替画面に切り替わります。失敗する可能性がある初期化は、先に済ませておくとエラーを表示しやすくなります。

`DefaultPlugin`が登録するリソースを置き換えるときは、**`DefaultPlugin`より後**に`insert_resource`を呼んでください。先に登録すると、`DefaultPlugin`の値で上書きされます。

### ゲーム向けの設定

次の設定では、マウスを有効にし、キーリピートと大文字小文字の違いを無視し、画面をターミナル全体に広げます。

```rust,noplayground,no_run
use clione::{prelude::*, terminal_size};

let mut app = App::new();
app.add_plugins(DefaultPlugin {
    output_frame_size: terminal_size().unwrap_or(Size::new(80, 24)),
})
.add_plugins(FrameResizePlugin::default())
.insert_resource(InputSettings::game())
.insert_resource(FrameRateLimit::fps(120.0));
```

それぞれの詳細は、[ターミナルの大きさに合わせる](./terminal.md#ターミナルの大きさに合わせる)、[`InputSettings`](./input.md#inputsettings)、[`FrameRateLimit`](./time.md#frameratelimit)を参照してください。

## フレームレートを制限する

`FrameRateLimit`リソースを登録します。`DefaultPlugin`を使う場合は、その後に登録してください。

```rust,noplayground
# use clione::prelude::*;
# let mut app = App::new();
app.insert_resource(FrameRateLimit::fps(30.0));
```

制限をなくすには`FrameRateLimit::UNLIMITED`を登録します。`update`と`update_with_delta`には影響しません。

## テスト

`DefaultPlugin`は実際のターミナルを操作するため、テストには向きません。必要なプラグインだけを追加し、`update_with_delta`で時間を進めます。

```rust,noplayground
use clione::{DefaultRenderPlugin, clione_core::CorePlugins, prelude::*};
use std::time::Duration;

let mut app = App::new();
app.add_plugins(CorePlugins)
    .add_plugins(DefaultRenderPlugin {
        output_frame_size: Size::new(80, 24),
    })
    .add_plugins(InputPlugin);

// キー入力はメッセージとして送れます
app.world_mut().send_message(InputEvent::Keyboard(KeyboardEvent {
    key: Key::Enter,
    key_code: None,
    modifiers: KeyboardModifiers::default(),
    state: ButtonState::Pressed,
}));
app.update_with_delta(Duration::from_millis(16));

let input = app.world().resource::<KeyboardInput>().unwrap();
assert!(input.just_pressed(Key::Enter));
```
