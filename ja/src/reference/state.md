# ステート

`State<S>`は、「メニュー」「プレイ中」のような画面や状態の切り替えを管理するリソースです。`S`には`Clone + PartialEq + Send + Sync + 'static`が必要です。

```rust,noplayground
use clione::prelude::*;

#[derive(Clone, PartialEq)]
enum GameState {
    Menu,
    Playing,
}

fn start_game(ctx: &mut SystemContext) {
    ctx.resource_mut::<State<GameState>>()
        .unwrap()
        .set(GameState::Playing);
}

fn spawn_stage(ctx: &mut SystemContext) {
    let stage = ctx.spawn();
    ctx.commands().insert(stage, Transform::default());
}

fn play(ctx: &mut SystemContext) {
    // 特定のステートでだけ処理したい場合は、値を確認します
    if *ctx.resource::<State<GameState>>().unwrap().get() != GameState::Playing {
        return;
    }
    // ゲームの処理
}

let mut app = App::new();
app.init_state(GameState::Menu)
    .add_systems(ScheduleStage::Startup, start_game)
    .add_systems(OnEnter(GameState::Playing), spawn_stage)
    .add_systems(ScheduleStage::Update, play);
app.update();
assert_eq!(app.world().query::<&Transform>().len(), 1);
```

## 登録

`App::init_state(state)`で、初期値とともに登録します。`init_state(&mut app, state)`という同じ働きの関数と、`World::init_state`もあります。

## Stateのメソッド

| メソッド | 説明 |
|---|---|
| `new(initial)` | ステートを作ります。通常は`init_state`を使います |
| `get() -> &S` | 現在の値を返します |
| `set(next) -> bool` | 値を変更します。現在と同じ値なら何もせず`false`を返します |

`set`を呼ぶと、`get`はすぐに新しい値を返します。

## OnEnterとOnExit

| 登録先 | 実行されるとき |
|---|---|
| `OnExit(state)` | 値が`state`から別の値に変わったとき |
| `OnEnter(state)` | 値が`state`に変わったとき。初期値の場合は最初のtick |

- 実行されるのは、`set`を呼んだ**次のtickの最初**です。`Startup`で変更した場合は同じtickに実行されます。
- `OnExit`は`OnEnter`より先に実行されます。`OnExit`の時点で、`get`はすでに新しい値を返します。
- 同じ値への`set`では実行されません。

### 遷移の前に複数回変更した場合

`OnExit`と`OnEnter`が実行される前に`set`を複数回呼ぶと、**最後の変更だけ**が遷移として扱われます。`Menu`から`Playing`、続けて`GameOver`に変更すると、実行されるのは`OnExit(Playing)`と`OnEnter(GameOver)`です。`OnExit(Menu)`と`OnEnter(Playing)`は実行されません。

同様に、最初のtickより前、または`Startup`で初期値から変更すると、初期値の`OnEnter`は実行されず、`OnExit`だけが実行されます。

## 画面ごとにエンティティを片付ける

ステートに属するエンティティに目印のコンポーネントを付け、`OnExit`でまとめて削除します。

```rust,noplayground
# use clione::prelude::*;
# #[derive(Clone, PartialEq)]
# enum GameState { Menu, Playing }
struct MenuEntity;

fn close_menu(ctx: &mut SystemContext) {
    let entities = ctx.query::<&MenuEntity>();
    for (entity, _) in entities.iter() {
        ctx.commands().despawn(entity);
    }
}

# let mut app = App::new();
# app.init_state(GameState::Menu);
# let e = app.world_mut().spawn();
# app.world_mut().insert(e, MenuEntity);
app.add_systems(OnExit(GameState::Menu), close_menu);
# app.update();
# app.world_mut().resource_mut::<State<GameState>>().unwrap().set(GameState::Playing);
# app.update();
# assert!(!app.world().is_alive(e));
```
