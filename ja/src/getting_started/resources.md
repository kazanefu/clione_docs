# Resource

Resourceは、システム間で共有されるデータを格納するための仕組みです。Resourceは、アプリケーション全体で1つだけ存在するデータを表します。

例えば
- 経過時間
- キー入力の状態
- Assets(AA画像や音声などのゲームで使用するデータ)
- プレイヤーのスコア

## Resourceの取得

[ECSの章](./ecs.md)の`movement`システムでは`App`に組み込まれた`Time`リソースを使用していました。リソースは`SystemContext`(or `World`)の`resource`メソッドで取得することができます。
```rust
fn movement(ctx: &mut SystemContext) {
    let mut query = ctx.query_mut::<(&mut Position, &Velocity, With<Name>)>();
    let delta_time = ctx
        .resource::<Time>()
        .expect("Time resource is not found")
        .delta()
        .as_secs_f32();
    for (_entity, (position, velocity, _)) in query.iter_mut() {
        position.x += velocity.x * delta_time;
        position.y += velocity.y * delta_time;
    }
}
```

## Resourceの定義と登録

コンポーネントと同様に、リソースも普通のRustの構造体として定義することができます。リソースを定義したら、`App`の`insert_resource`メソッドで登録することができます。

```rust
use std::time::Duration;
struct PrintTimer {
    elapsed: Duration,
    interval: Duration,
}
```

```rust
fn main() {
    let mut app = App::new();
    app.add_systems(ScheduleStage::Startup, spawn_entities)
        .add_systems(ScheduleStage::Update, movement)
        // register PrintTimer resource with initial values
        .insert_resource(PrintTimer {
            elapsed: Duration::ZERO,
            interval: Duration::from_secs_f32(0.5),
        })
        .add_systems(ScheduleStage::Update, print_positions);

    let first = app.system_id(movement).expect("movement system not found");
    let second = app
        .system_id(print_positions)
        .expect("print_positions system not found");

    app.add_dependency(first, second)
        .expect("failed to add system order")
        .run();
}
```

## Resourceの変更

リソースは、システム内で変更することができます。リソースを変更するには、`SystemContext`(or `World`)の`resource_mut`メソッドを使用します。`print_position`システムを変更して、`PrintTimer`リソースを使用して、0.5秒ごとに位置を出力するようにします。

```rust

fn print_positions(ctx: &mut SystemContext) {
    let query = ctx.query::<(&Position, &Name)>();
    let print_timer = ctx
        .resource_mut::<PrintTimer>()
        .expect("PrintTimer resource is not found");
    let time = ctx.resource::<Time>().expect("Time resource is not found");

    print_timer.elapsed += time.delta();
    if print_timer.elapsed >= print_timer.interval {
        print_timer.elapsed = Duration::ZERO;
    } else {
        return;
    }
    for (_entity, (position, name)) in query.iter() {
        println!(
            "Time: {:.2}, Name: {}, Position: ({}, {})",
            time.elapsed().as_secs_f32(),
            name.0,
            position.x,
            position.y
        );
    }
}
```

`cargo run`コマンドで実行すると、0.5秒ごとに位置が出力されることが確認できます。
