# ECS

Clioneの全てのロジックはECS（Entity-Component-System）を使って構築されます。ECSは、ゲームの状態を管理するためのパターンであり、エンティティ、コンポーネント、システムの3つの要素から構成されます。

例えば、あるエンティティは`Position`と`Velocity`という2つのコンポーネントを持っていて、`movement`というシステムが全ての`Position`と`Velocity`を持つエンティティに対して処理を行うことで、エンティティの位置を更新することができます。


ECSはアプリケーションのデータとロジックの分離を強制することで、クリーンで疎結合な設計を可能にします。また、CPUキャッシュの効率的な利用や並列処理が容易になるため、高速な処理が可能になります。

# Clione ECS

- **コンポーネント**: 実体はただのRustの構造体です。
```rust
struct Position {
    x: f32,
    y: f32,
}
```

- **システム**: ただのRustの関数です。
```rust
fn movement(ctx: &mut SystemContext) {
    let mut query = ctx.query_mut::<(&mut Position, &Velocity)>();
    let delta_time = ctx
        .resource::<Time>()
        .expect("Time resource is not found")
        .delta()
        .as_secs_f32();
    for (_entity, (position, velocity)) in query.iter_mut() {
        position.x += velocity.x * delta_time;
        position.y += velocity.y * delta_time;
    }
}
```

- **エンティティ**: ユニークなIDを持つ簡単な構造体です。
```rust
struct Entity {
    index: u32,
    generation: u32,
}
```

# シンプルな例

シンプルなEntity, Component, Systemから成るアプリケーションを作ります。

## コンポーネントの定義

```rust
struct Position {
    x: f32,
    y: f32,
}

struct Velocity {
    x: f32,
    y: f32,
}

struct Name(String);
```
見ての通り、コンポーネントは普通にRustの構造体として定義することができます。

## システムの定義

```rust
fn spawn_entities(ctx: &mut SystemContext) {
    let commands = ctx.commands();
    let entity1 = ctx.spawn();
    commands.insert(entity1, Position { x: 0.0, y: 0.0 });
    commands.insert(entity1, Velocity { x: 1.0, y: 0.5 });
    commands.insert(entity1, Name("Kazane".to_string()));

    let entity2 = ctx.spawn();
    commands.insert(entity2, Position { x: 5.0, y: 5.0 });
    commands.insert(entity2, Velocity { x: -0.5, y: -1.0 });
    commands.insert(entity2, Name("Fu".to_string()));
}
```

引数に`SystemContext`を受け取る関数を定義することで、システムを定義することができます。`SystemContext`はシステムの実行に必要な情報を提供します。
```rust
let entity1 = ctx.spawn();
```
で新しいエンティティを生成し、
```rust
commands.insert(entity1, Position { x: 0.0, y: 0.0 });
```
のようにして、エンティティにコンポーネントを追加することができます。

システムは、`App`に追加することで実行されます。システムは、各`ScheduleStage`に追加することで、実行順序を制御することができます。`Startup`ステージでは、アプリケーションの起動時に一度だけ実行されます。

```rust
fn main() {
    let mut app = App::new();
    app.add_systems(ScheduleStage::Startup, spawn_entities).run();
}
```

## Queryを使ったコンポーネントの取得

`Position`と`Name`コンポーネントを持つエンティティを`SystemContext`(or `World`からも取得可能)から`Query`で取得します。`Query`の`iter()`メソッドは`(Entity, (&Position, &Name))`のタプルのイテレータを返します。
```rust
fn print_positions(ctx: &mut SystemContext) {
    let query = ctx.query::<(&Position, &Name)>();
    for (_entity, (position, name)) in query.iter() {
        println!(
            "Name: {}, Position: ({}, {})",
            name.0, position.x, position.y
        );
    }
}
```
このシステムでは、`Position`と`Name`コンポーネントを持つ全てのエンティティに対して、名前と位置をターミナルに出力します。

## QueryMutを使ったコンポーネントの変更

`Position`と`Velocity`と`Name`コンポーネントを持つエンティティを`SystemContext`(or `World`からも取得可能)から`QueryMut`で取得します。`QueryMut`の`iter_mut()`メソッドは`(Entity, (&mut Position, &Velocity, With<Name>))`のタプルのイテレータを返します。一つのシステム内で同じコンポーネントに対して`QueryMut`で一度取得してしまうと、同じコンポーネントに対して`Query`と`QueryMut`で再度取得することはできません。これは、同じコンポーネントに対して複数の可変参照を持つことができないRustの所有権ルールに従っています。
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
このシステムでは、`Position`と`Velocity`と`Name`コンポーネントを持つ全てのエンティティに対して、位置を更新します。`delta_time`は`Time`リソースから取得しています。リソースについては、[リソース](./resources.md)を参照してください。

## Updateステージにシステムを追加と実行順序の制御

`Startup`と同様に、`Update`ステージにシステムを追加することができます。`Update`ステージでは、アプリケーションの実行中に毎フレーム実行されます。実行順序の制御は`App`から`system_id()`でシステムのIDを取得して、`add_dependency()`で依存関係を追加することで制御できます。
```rust
fn main() {
    let mut app = App::new();
    app.add_systems(ScheduleStage::Startup, spawn_entities)
        .add_systems(ScheduleStage::Update, movement)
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

ここまでのを`main.rs`に書き込んだものをまとめると以下のようになります。
```rust
use clione::prelude::*;

struct Position {
    x: f32,
    y: f32,
}

struct Velocity {
    x: f32,
    y: f32,
}

struct Name(String);

fn main() {
    let mut app = App::new();
    app.add_systems(ScheduleStage::Startup, spawn_entities)
        .add_systems(ScheduleStage::Update, movement)
        .add_systems(ScheduleStage::Update, print_positions);

    let first = app.system_id(movement).expect("movement system not found");
    let second = app
        .system_id(print_positions)
        .expect("print_positions system not found");

    app.add_dependency(first, second)
        .expect("failed to add system order")
        .run();
}

fn spawn_entities(ctx: &mut SystemContext) {
    let commands = ctx.commands();
    let entity1 = ctx.spawn();
    commands.insert(entity1, Position { x: 0.0, y: 0.0 });
    commands.insert(entity1, Velocity { x: 1.0, y: 0.5 });
    commands.insert(entity1, Name("Kazane".to_string()));

    let entity2 = ctx.spawn();
    commands.insert(entity2, Position { x: 5.0, y: 5.0 });
    commands.insert(entity2, Velocity { x: -0.5, y: -1.0 });
    commands.insert(entity2, Name("Fu".to_string()));
}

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

fn print_positions(ctx: &mut SystemContext) {
    let query = ctx.query::<(&Position, &Name)>();
    for (_entity, (position, name)) in query.iter() {
        println!(
            "Name: {}, Position: ({}, {})",
            name.0, position.x, position.y
        );
    }
}
```

`cargo run`コマンドで実行すると、以下のような出力がターミナルに表示されます。
```
...
Name: Kazane, Position: (1.2054067, 0.60270333)
Name: Fu, Position: (4.3973145, 3.7945848)
Name: Kazane, Position: (1.2054855, 0.60274273)
Name: Fu, Position: (4.397275, 3.7945058)
Name: Kazane, Position: (1.2055671, 0.60278356)
Name: Fu, Position: (4.397234, 3.794424)
Name: Kazane, Position: (1.2056488, 0.6028244)
Name: Fu, Position: (4.397193, 3.7943423)
...
```
