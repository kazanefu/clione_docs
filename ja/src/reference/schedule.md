# システムとスケジュール

## システムの種類

システムは普通の関数またはクロージャです。引数の型によって3種類に分かれます。

| 引数 | 用途 | 登録メソッド |
|---|---|---|
| `&mut SystemContext` | 通常のシステム。複数のクエリやリソースを同時に使えます | `add_systems`、`add_param_system`、`add_systems_in_set` |
| `&mut World` | `World`全体を操作するシステム | `add_systems`、`add_system`、`add_systems_in_set` |
| `&World` | 読み取り専用。同じステージ内で並列に実行されます | `add_read_only_system` |

```rust,noplayground
use clione::prelude::*;

fn with_context(ctx: &mut SystemContext) {
    let _delta = ctx.resource::<Time>().unwrap().delta();
}

fn with_world(world: &mut World) {
    world.spawn();
}

let mut app = App::new();
app.add_systems(ScheduleStage::Update, with_context)
    .add_systems(ScheduleStage::Update, with_world)
    // クロージャでは引数の型を書く必要があります
    .add_systems(ScheduleStage::Update, |_ctx: &mut SystemContext| {});
app.update();
```

クロージャは`FnMut`でよいため、キャプチャした変数をシステム固有の状態として使えます。

```rust,noplayground
# use clione::prelude::*;
# let mut app = App::new();
let mut count = 0;
app.add_systems(ScheduleStage::Update, move |_: &mut SystemContext| {
    count += 1;
});
```

### 対応するトレイト

上の3種類の関数には、次のトレイトが自動で実装されます。独自の構造体に実装してシステムとして登録することもできます。

| トレイト | 必須メソッド |
|---|---|
| `ParamSystem` | `run(&mut self, world: &mut World)` |
| `System` | `run(&mut self, world: &mut World)` |
| `ReadOnlySystem` | `run(&self, world: &World)` |

## 登録メソッドの違い

| メソッド | 同じ関数の重複 | `system_id`で検索 | 戻り値 |
|---|---|---|---|
| `add_systems` | **黙って無視** | できる | `&mut Self` |
| `try_add_systems` | エラー | できる | `Result<&mut Self, _>` |
| `add_system` | エラー | できる | `Result<SystemId, _>` |
| `add_systems_in_set` | エラー | できる | `Result<SystemId, _>` |
| `add_param_system` | 許可 | できない | `SystemId` |
| `add_read_only_system` | 許可 | できない | `&mut Self` |

重複はステージに関係なく判定されます。同じ関数を`Startup`と`Update`の両方に`add_systems`で登録すると、**2つ目は実行されません**。両方で実行したい場合は、クロージャで包んでください。

```rust,noplayground
# use clione::prelude::*;
fn count(world: &mut World) {
    *world.resource_mut::<u32>().unwrap() += 1;
}

let mut app = App::new();
app.insert_resource(0_u32);
app.add_systems(ScheduleStage::Startup, count)
    .add_systems(ScheduleStage::Update, |world: &mut World| count(world));
app.update();
assert_eq!(app.world().resource::<u32>(), Some(&2));
```

重複は関数の型で判定されます。`fn(&mut World)`のような関数ポインタに変換して渡すと、別々の関数でも同じシステムとみなされます。関数は変換せずにそのまま渡してください。

`OnEnter`、`OnExit`、`OnMessage`への登録では重複が許可され、`system_id`では検索できません。

## 登録先

`add_systems`と`try_add_systems`の第1引数には、次の値を渡せます。

| 登録先 | 実行されるとき |
|---|---|
| `ScheduleStage` | 各ステージ |
| `OnEnter(state)` | [ステート](./state.md)が`state`になったとき |
| `OnExit(state)` | ステートが`state`から変わったとき |
| `OnMessage::<T>::new()` | `T`の[メッセージ](./messages.md#onmessage)が残っているtickの最後 |

`OnEvent`は`OnMessage`の旧名です。これらの型は`IntoScheduleTarget`を実装しており、内部で`ScheduleTarget`に変換されます。

## ScheduleStage

実行順に並べています。

| ステージ | 実行回数 | 用途 |
|---|---|---|
| `Startup` | 最初のtickに1回 | 初期化 |
| `FixedUpdate` | 1 tickに0回以上 | 一定の時間間隔で行う処理 |
| `PreInput` | 毎tick | 入力の収集、入力状態のリセット |
| `Input` | 毎tick | 入力の処理 |
| `PreUpdate` | 毎tick | `GlobalTransform`の計算 |
| `Update` | 毎tick | ゲームロジック。迷ったらここに登録します |
| `PostUpdate` | 毎tick | 衝突判定、音声、`Update`の結果への反応 |
| `RenderPrepare` | 毎tick | `OutputFrame`への描画 |
| `Render` | 毎tick | ターミナルへの出力の開始 |

`FixedUpdate`は`PreInput`より前に実行されるため、**1つ前のtickの入力**を参照します。

## 実行順序

同じステージのシステムは、登録順に1つずつ実行されます。順序を明示するには、次の2つの方法があります。

### システム同士の順序

```rust,noplayground
# use clione::prelude::*;
fn movement(_: &mut SystemContext) {}
fn camera_follow(_: &mut SystemContext) {}

let mut app = App::new();
app.add_systems(ScheduleStage::Update, camera_follow)
    .add_systems(ScheduleStage::Update, movement);

let before = app.system_id(movement).unwrap();
let after = app.system_id(camera_follow).unwrap();
app.add_dependency(before, after).unwrap();
```

依存関係は、異なるステージ間の順序を入れ替えるものではありません。後のステージから前のステージへの依存は`InvalidStageOrder`になります。

> `FixedUpdate`は、この検査では`Update`と`PostUpdate`の間にあるものとして扱われます。そのため`FixedUpdate`から`Update`への依存は、実際の実行順と一致していてもエラーになります。`FixedUpdate`はほかの毎tickのステージより必ず先に実行されるので、依存の指定は不要です。

### SystemSet

`SystemSet`は、システムをまとめて順序付けるための目印です。型がセットを表し、同じ型の値は同じセットを指します。

```rust,noplayground
use clione::prelude::*;

struct MovementSet;
struct ScoreSet;
impl SystemSet for MovementSet {}
impl SystemSet for ScoreSet {}

let mut app = App::new();
// セットの順序は、システムの登録より先に指定できます
app.add_set_dependency(MovementSet, ScoreSet).unwrap();
app.add_systems_in_set(ScheduleStage::Update, ScoreSet, |_: &mut World| {})
    .unwrap();
app.add_systems_in_set(ScheduleStage::Update, MovementSet, |_: &mut World| {})
    .unwrap();
```

- 1つのシステムが入れるセットは1つだけです。
- セットに入れても、システムが実行されるステージは変わりません。
- 同じ順序を2回指定してもエラーにはなりません。

### 組み込みのセット

| セット | ステージ | 内容 |
|---|---|---|
| `TerminalInputSetupSet` | `Startup` | 入力モードの設定と対応機能の検出 |
| `InputResetSet` | `PreInput` | 入力状態のリセット |
| `TerminalInputSet` | `PreInput` | ターミナルからの読み取り |
| `InputProcessingSet` | `Input` | 入力状態の更新 |
| `TransformPropagationSet` | `PreUpdate` | `GlobalTransform`の計算 |
| `CollisionSet` | `PostUpdate` | 衝突判定 |
| `AudioSet` | `PostUpdate` | 音声の更新(`clione_audio`) |
| `RenderFrameClearSet` | `RenderPrepare` | `OutputFrame`の消去 |
| `RenderSpritesSet` | `RenderPrepare` | スプライトの描画。`RenderFrameClearSet`の後 |
| `TerminalRenderSet` | `Render` | ターミナルへの出力 |

## 読み取り専用システム

`&World`を受け取る、`Send + Sync`な`Fn`です。各ステージで通常のシステムがすべて終わった後に、1つにつき1つのスレッドで並列に実行されます。

```rust,noplayground
# use clione::prelude::*;
# let mut app = App::new();
app.add_read_only_system(ScheduleStage::PostUpdate, |world: &World| {
    let _count = world.query::<&Transform>().len();
});
# app.update();
```

- `Startup`と`FixedUpdate`に登録しても**実行されません**。
- 実行のたびにスレッドを作るため、重い集計などに向いています。軽い処理では通常のシステムの方が高速です。

## ScheduleError

| バリアント | 意味 |
|---|---|
| `UnknownSystem` | 依存関係に指定したIDのシステムが存在しません |
| `Cycle` | 依存関係が循環するか、すでに登録されています |
| `InvalidStageOrder` | 後のステージから前のステージへの依存です |
| `SystemNotFound` | `system_id`で指定した関数が登録されていません |
| `SystemAlreadyExists` | 同じ関数がすでに登録されています |

## Scheduleを直接使う

`App`を使わずに、`World`と`Schedule`だけで動かすこともできます。

```rust,noplayground
use clione::prelude::*;

let mut world = World::new();
world.insert_resource(0_u32);

let mut schedule = Schedule::new();
schedule
    .add_system(ScheduleStage::Update, |world: &mut World| {
        *world.resource_mut::<u32>().unwrap() += 1;
    })
    .unwrap();
schedule.run(&mut world);
assert_eq!(world.resource::<u32>(), Some(&1));
```

登録用のメソッドは`App`とほぼ同じです。`App::system_id`にあたるメソッドは`Schedule::id`です。このほかに`add_on_enter(state, system)`と`add_on_exit(state, system)`があります。

| 実行用のメソッド | 実行する内容 |
|---|---|
| `run(world)` | `Startup`と`FixedUpdate`を除く全ステージ。読み取り専用システムは実行しません |
| `run_parallel(world)` | `run`に加えて、読み取り専用システムも実行します |
| `run_stage(stage, world)` | 1つのステージ(読み取り専用システムを除く) |
| `run_startup(world)` | `Startup`。2回目以降は何もしません |
| `run_fixed_update(world)` | `FixedUpdate`を1回 |
| `run_on_enter(world)` | ステート遷移の`OnExit`と`OnEnter` |
| `run_on_event(world)` | `OnMessage`のシステム |

時間の更新、メッセージの破棄、変更フラグのリセットは`App`が行う処理です。`Schedule`を直接使う場合は、`World::update_messages`、`World::clear_resource_changes`、`World::clear_component_changes`を自分で呼び出してください。
