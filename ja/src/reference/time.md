# 時間

Clioneには3種類の時計があり、いずれも`App::new`がリソースとして登録します。時間は`std::time::Duration`で表します。

| リソース | 用途 |
|---|---|
| `Time` | 実時間。UIやアニメーションなど、一時停止の影響を受けたくない処理 |
| `VirtualTime` | ゲーム内の時間。一時停止やスローモーションに対応したい処理 |
| `FixedTime` | `FixedUpdate`の時間間隔 |

## Time

| メソッド | 説明 |
|---|---|
| `delta()` | 前のtickからの経過時間 |
| `elapsed()` | `delta`の合計。アプリケーションの開始からの時間 |
| `zero()` | ゼロの時計を作ります |

移動量には`delta`を掛けます。こうすると、フレームレートが変わっても速さが一定になります。

```rust,noplayground
# use clione::prelude::*;
fn move_right(ctx: &mut SystemContext) {
    let delta = ctx.resource::<Time>().unwrap().delta().as_secs_f32();
    let mut query = ctx.query_mut::<&mut Transform>();
    for (_, transform) in query.iter_mut() {
        // 1秒間に10セル進みます
        transform.translation.x += 10.0 * delta;
    }
}
# let mut app = App::new();
# app.add_systems(ScheduleStage::Update, move_right);
# app.update();
```

最初のtickの`delta`は、`App::new`を呼んでからの時間です。初期化に時間がかかると、大きな値になることがあります。

## VirtualTime

| メソッド | 説明 |
|---|---|
| `delta()` | 速度を反映した、このtickの経過時間。一時停止中はゼロ |
| `elapsed()` | `delta`の合計 |
| `set_speed(speed)` | 時間の速さを設定します。`1.0`が等速で、負の値は`0.0`になります |
| `speed()` | 現在の速さ |
| `set_paused(paused)` | 一時停止、または再開します |
| `is_paused()` | 一時停止中かどうか |

`set_speed`と`set_paused`は、**次のtick**から反映されます。

```rust,noplayground
# use clione::prelude::*;
fn toggle_pause(ctx: &mut SystemContext) {
    let input = ctx.resource::<KeyboardInput>().unwrap();
    if input.just_pressed(Key::Escape) {
        let time = ctx.resource_mut::<VirtualTime>().unwrap();
        time.set_paused(!time.is_paused());
    }
}
# let mut app = App::new();
# app.add_plugins(InputPlugin).add_systems(ScheduleStage::Update, toggle_pause);
# app.update();
```

一時停止しても、`Update`のシステムは実行され続けます。止まるのは`VirtualTime`と、それで動く`FixedUpdate`だけです。`Update`の処理も止めたい場合は、`Time`ではなく`VirtualTime`の`delta`を使うか、[ステート](./state.md)で処理を分けてください。

## FixedTime

`FixedUpdate`は、`VirtualTime`の経過時間を一定間隔に区切って実行されます。既定の間隔は16ミリ秒です。

| メソッド | 説明 |
|---|---|
| `new(step)` | 間隔を指定して作ります。**ゼロを渡さないでください**。tickが終わらなくなります |
| `step()` | 設定されている間隔 |
| `set_step(step)` | 間隔を変更します。ゼロは1ナノ秒になります |
| `delta()` | `FixedUpdate`の1回分の時間 |

```rust,noplayground
use clione::prelude::*;
use std::time::Duration;

let mut app = App::new();
app.insert_resource(FixedTime::new(Duration::from_millis(20)));
app.insert_resource(0_u32);
app.add_systems(ScheduleStage::FixedUpdate, |ctx: &mut SystemContext| {
    // FixedUpdateでは、TimeではなくFixedTimeのdeltaを使います
    let _delta = ctx.resource::<FixedTime>().unwrap().delta();
    *ctx.resource_mut::<u32>().unwrap() += 1;
});

app.update_with_delta(Duration::from_millis(50));
assert_eq!(app.world().resource::<u32>(), Some(&2)); // 残りの10ミリ秒は繰り越されます
```

注意点は次のとおりです。

- 1 tickの実行回数に**上限はありません**。`FixedUpdate`の処理が間隔より長くかかると、遅れが積み重なっていきます。
- 1 tickに0回のことも、複数回のこともあります。`just_pressed`のような1 tickだけの入力を`FixedUpdate`で直接読むと、見落としたり二重に処理したりします。`Update`で読み取り、リソースなどに保存してから使ってください。
