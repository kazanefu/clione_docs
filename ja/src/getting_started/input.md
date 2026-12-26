# 入力

`DefaultPlugin`は入力機能を含むため、`DefaultPlugin`を使用する場合は、入力機能を使用することができます。ここではEnterキーが押されたときに動き出して、もう一度Enterキーが押されたときに停止するようにしてみます。

動いているかどうかの状態を保持するリソースを定義,登録します。

```rust
#[derive(PartialEq, Eq)]
enum MoveState {
    Moving,
    Stopping,
}
```

Enterキーが押されたときにMoveStateを切り替える`switch_move_state`システムを作り、Updateに登録します

```rust
fn switch_move_state(ctx: &mut SystemContext) {
    let input = ctx.resource::<KeyboardInput>().unwrap();
    if !input.just_pressed(Key::Enter) {
        return;
    }
    let state = ctx.resource_mut::<MoveState>().unwrap();
    match state {
        MoveState::Moving => {
            *state = MoveState::Stopping;
        }
        MoveState::Stopping => {
            *state = MoveState::Moving;
        }
    }
}
```

また、`movement`システムも`MoveState`が`Stopping`だったら動かないようにします。
```rust
fn movement(ctx: &mut SystemContext) {
    // ここを追加
    let state = ctx.resource::<MoveState>().unwrap();
    if *state == MoveState::Stopping {
        return;
    }
    
    let mut query = ctx.query_mut::<(&mut Transform, &mut Position, &Velocity, With<Name>)>();
    let delta_time = ctx
        .resource::<Time>()
        .expect("Time resource is not found")
        .delta()
        .as_secs_f32();
    for (_entity, (transform, position, velocity, _)) in query.iter_mut() {
        position.x += velocity.x * delta_time;
        position.y += velocity.y * delta_time;
        transform.translation.x = position.x;
        transform.translation.y = position.y;
    }
}
```
