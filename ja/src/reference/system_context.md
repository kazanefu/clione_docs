# SystemContext

`SystemContext`は、システムがデータにアクセスするための窓口です。複数のクエリやリソースを同時に取得できます。

```rust,noplayground
use clione::prelude::*;

struct Age(f32);

fn aging(ctx: &mut SystemContext) {
    let delta = ctx.resource::<Time>().unwrap().delta().as_secs_f32();
    let mut ages = ctx.query_mut::<&mut Age>();
    for (entity, age) in ages.iter_mut() {
        age.0 += delta;
        if age.0 > 1.0 {
            ctx.commands().despawn(entity);
        }
    }
}
# let mut app = App::new();
# app.add_systems(ScheduleStage::Update, aging);
# app.update();
```

## メソッド

| メソッド | 戻り値 | 説明 |
|---|---|---|
| `query::<Q>()` | `Query<Q>` | 読み取り専用の[クエリ](./query.md) |
| `query_mut::<Q>()` | `QueryMut<Q>` | 変更できるクエリ |
| `resource::<T>()` | `Option<&T>` | [リソース](./resources.md)の参照 |
| `resource_mut::<T>()` | `Option<&mut T>` | リソースの可変参照。変更済みとして記録されます |
| `message_reader::<T>()` | `Option<MessageReader<T>>` | [メッセージ](./messages.md)の読み取り。型が未登録なら`None` |
| `message_writer::<T>()` | `MessageWriter<T>` | メッセージの書き込み。型が未登録なら登録します |
| `commands()` | `&mut Commands` | [`Commands`](./world.md#commands) |
| `spawn()` | `Entity` | エンティティを予約します。システムの直後に有効になります |

`spawn`で予約したエンティティには、同じシステムの中で`commands().insert`を使ってコンポーネントを追加できます。

```rust,noplayground
# use clione::prelude::*;
# struct Player;
fn setup(ctx: &mut SystemContext) {
    let player = ctx.spawn();
    let commands = ctx.commands();
    commands.insert(player, Player);
    commands.insert(player, Transform::default());
}
# let mut app = App::new();
# app.add_systems(ScheduleStage::Startup, setup);
# app.update();
# assert_eq!(app.world().query::<&Player>().len(), 1);
```

## 競合のルール

`SystemContext`は、取得したコンポーネントとリソースの型を記録し、アクセスが競合すると**パニック**します。エラーメッセージは次のとおりです。

```text
system parameters have conflicting access to the same type
```

| 先に取得 | 後に取得 | 結果 |
|---|---|---|
| `query`で`A` | `query`で`A` | ○ |
| `query`で`A` | `query_mut`で`A` | パニック |
| `query_mut`で`A` | `query`または`query_mut`で`A` | パニック |
| `resource::<R>` | `resource::<R>` | ○ |
| `resource::<R>` | `resource_mut::<R>` | パニック |
| `resource_mut::<R>` | `resource::<R>`または`resource_mut::<R>` | パニック |
| `message_reader::<M>` | `message_reader::<M>` | ○ |
| `message_reader::<M>` | `message_writer::<M>`(逆順も同じ) | パニック |

見落としやすい点は次のとおりです。

- `query_mut`は、`&T`や`With<T>`を含め、**指定したすべての型**を排他的に扱います。
- `Without<T>`、`Added<T>`、`Changed<T>`の`T`は記録されません。
- 記録は**システムが終わるまで**残ります。クエリを破棄しても、ブロックを抜けても解除されません。
- フィルタで対象が重ならない場合でも、型が同じなら競合します。

### 競合を避ける方法

次のシステムは、`Transform`を2回可変で取得しているためパニックします。

```rust,noplayground,should_panic
# use clione::prelude::*;
# struct Player;
# struct Enemy;
fn conflicting(ctx: &mut SystemContext) {
    let _players = ctx.query_mut::<(&mut Transform, With<Player>)>();
    let _enemies = ctx.query_mut::<(&mut Transform, With<Enemy>)>(); // パニック
}
# let mut app = App::new();
# app.add_systems(ScheduleStage::Update, conflicting);
# app.update();
```

クエリを1つにまとめ、種類は読み取り専用のクエリで見分けます。

```rust,noplayground
# use clione::prelude::*;
# struct Player;
# struct Enemy;
fn merged(ctx: &mut SystemContext) {
    let players = ctx.query::<&Player>();
    let enemies = ctx.query::<&Enemy>();
    let mut transforms = ctx.query_mut::<&mut Transform>();

    for (entity, _) in players.iter() {
        if let Some(transform) = transforms.get_mut(entity) {
            transform.translate(Vec2::X);
        }
    }
    for (entity, _) in enemies.iter() {
        if let Some(transform) = transforms.get_mut(entity) {
            transform.translate(-Vec2::X);
        }
    }
}
# let mut app = App::new();
# app.add_systems(ScheduleStage::Update, merged);
# app.update();
```

処理が独立している場合は、システムを2つに分ける方法もあります。

## スケジュールの外で使う

`World::system_context()`を使うと、システムの外でも`SystemContext`を作れます。

```rust,noplayground
use clione::prelude::*;

let mut world = World::new();
let mut ctx = world.system_context();
let entity = ctx.spawn();
ctx.commands().insert(entity, Transform::default());

// 自動では適用されません
world.flush_commands();
assert!(world.is_alive(entity));
```

この場合、既読位置を保存できないため、`message_reader`は常に`None`を返します。
