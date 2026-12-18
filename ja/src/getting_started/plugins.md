# Plugin

Clioneはモジュラーな設計を採用しており、プラグインを使用することで機能を拡張できます。プラグインは、Clioneのエコシステムに新しい機能やシステムを追加するための手段です。描画をしたければ描画をするためのプラグインを追加し、音声を再生したければ音声を再生するためのプラグインを追加することができます。サードパーティのプラグインも利用可能であり、Clioneの機能をさらに拡張することができます。逆に言えば、Clioneは描画や入力などの基本的な機能でさえサードパーティのプラグインに置き換えたりすることができるため、必要な機能だけを選択して使用することができます。

## ClioneのDefaultPlugin

`DefaultPlugin`はターミナル描画, 入力, `Transform`, ヒエラルキー, 衝突判定などのようなほとんどの人が必要とする機能をまとめて提供するプラグインです。`DefaultPlugin`は描画機能を含むため、`DefaultPlugin`を使用する場合は、`output_frame_size`を指定する必要があります。`output_frame_size`は描画されるフレームのサイズを指定するためのものであり、ターミナルのサイズに合わせて指定する必要があります。
```rust
fn main() {
    let mut app = App::new();
    // add DefaultPlugin with output frame size of 80x40
    app.add_plugins(DefaultPlugin {
        output_frame_size: Size::new(80, 40),
    })
    .add_systems(ScheduleStage::Startup, spawn_entities)
    .add_systems(ScheduleStage::Update, movement)
    .insert_resource(PrintOutput(String::new()))
    .insert_resource(PrintTimer {
        elapsed: Duration::ZERO,
        interval: Duration::from_secs_f32(0.5),
    })
    .add_systems(ScheduleStage::Update, print_positions)
    // add handle_exit system to handle Ctrl+C input and exit the application
    .add_systems(ScheduleStage::Update, handle_exit);

    let first = app.system_id(movement).expect("movement system not found");
    let second = app
        .system_id(print_positions)
        .expect("print_positions system not found");

    app.add_dependency(first, second)
        .expect("failed to add system order")
        .add_exit_hook(|world| {
            let output = world
                .resource::<PrintOutput>()
                .expect("PrintOutput resource is not found");
            println!("{}", output.0);
        })
        .run();
}
```

`DefaultPlugin`の含む入力機能は`Ctrl+C`でのアプリケーションの強制終了をデフォルトでは無効化しているため、`Ctrl+C`で終了したい場合は以下のような`handle_exit`システムを追加することで、`Ctrl+C`でアプリケーションを終了できるようにする必要があります。

```rust
fn handle_exit(ctx: &mut SystemContext) {
    let input = ctx
        .resource::<KeyboardInput>()
        .expect("KeyboardInput resource is not found");
    let app_exit = ctx
        .resource_mut::<AppExit>()
        .expect("AppExit resource is not found");
    if input.quit_requested() {
        app_exit.request();
    }
}
```

`DefaultPlugin`による描画機能は標準出力を他のファイル等に指定せずに実行した場合`println!`で出力したが描画に影響したり、描画によって上書きされてしまいます。そのため、`println!`を使用する代わりに`PrintOutput`リソースを定義して、そこに出力を溜め込み、アプリケーション終了時にまとめて出力するようにしています。`print_positions`システムを次のように変更し、app.add_exit_hookでアプリケーション終了時にまとめて出力するようにしています。
```rust
struct PrintOutput(String);

use std::fmt::Write;
fn print_positions(ctx: &mut SystemContext) {
    let query = ctx.query::<(&Position, &Name)>();
    let print_timer = ctx
        .resource_mut::<PrintTimer>()
        .expect("PrintTimer resource is not found");
    let time = ctx.resource::<Time>().expect("Time resource is not found");

    let output = ctx
        .resource_mut::<PrintOutput>()
        .expect("PrintOutput resource is not found");

    print_timer.elapsed += time.delta();
    if print_timer.elapsed >= print_timer.interval {
        print_timer.elapsed = Duration::ZERO;
    } else {
        return;
    }
    for (_entity, (position, name)) in query.iter() {
        writeln!(
            &mut output.0,
            "Time: {:.2}, Name: {}, Position: ({}, {})",
            time.elapsed().as_secs_f32(),
            name.0,
            position.x,
            position.y
        )
        .unwrap();
    }
}
```

これで`cargo run`で実行するとゲーム画面が表示され(真っ暗な画面ですが)、`Ctrl+C`で終了すると、ターミナルに座標のログが出力されます。

## Clioneのプラグインの作り方

いろいろと追加したことで`main`関数がごちゃごちゃになってしまいました。そこで、動かして座標を表示する部分を`MovementPlugin`というプラグインにまとめてみましょう。`Plugin`は構造体に`Plugin`トレイトを実装することで作ることができます。`Plugin`トレイトは`build`メソッドを持っており、`build`メソッド内でプラグインが提供するシステムやリソースを追加することができます。

```rust
struct MovementPlugin;

impl Plugin for MovementPlugin {
    fn build(&self, app: &mut App) {
        app.add_systems(ScheduleStage::Startup, spawn_entities)
            .add_systems(ScheduleStage::Update, movement)
            .insert_resource(PrintOutput(String::new()))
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
            .expect("failed to add system order");
    }
}
```

このようにすると、`main`関数は以下のように簡潔になります。

```rust
fn main() {
    let mut app = App::new();
    app.add_plugins(DefaultPlugin {
        output_frame_size: Size::new(80, 40),
    })
    .add_plugins(MovementPlugin)
    .add_systems(ScheduleStage::Update, handle_exit)
    .add_exit_hook(|world| {
        let output = world
            .resource::<PrintOutput>()
            .expect("PrintOutput resource is not found");
        println!("{}", output.0);
    })
    .run();
}
```
