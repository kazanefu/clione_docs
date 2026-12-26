# World、エンティティ、コンポーネント

## World

`World`は、エンティティ、コンポーネント、リソース、メッセージをすべて保持します。システムの外では`App::world()`と`App::world_mut()`で参照できます。

```rust,noplayground
use clione::prelude::*;

#[derive(Debug, PartialEq)]
struct Position {
    x: i32,
    y: i32,
}

let mut world = World::new();
let entity = world.spawn();
world.insert(entity, Position { x: 1, y: 2 });
assert_eq!(world.get::<Position>(entity), Some(&Position { x: 1, y: 2 }));

world.despawn(entity);
assert!(!world.is_alive(entity));
```

## Entity

エンティティを指す小さなハンドルです。`Copy`なので、コンポーネントのフィールドにも保存できます。

| メソッド | 説明 |
|---|---|
| `index(self) -> u32` | スロット番号。削除後に再利用されます |
| `generation(self) -> u32` | 世代番号。スロットが再利用されるたびに変わります |

削除されたエンティティのハンドルが、後から作られた別のエンティティを指すことはありません。

## コンポーネント

`Send + Sync + 'static`を満たす型は、すべてコンポーネントとして使えます。トレイトの実装やderiveは不要です。1つのエンティティが持てるのは、型ごとに1つだけです。

コンポーネントは型で区別されるため、`u32`のような汎用の型をそのまま使うと用途が衝突します。`struct Health(u32);`のように専用の型を作ってください。

## エンティティの操作

| メソッド | 説明 |
|---|---|
| `spawn() -> Entity` | コンポーネントを持たないエンティティを作ります |
| `spawn_deferred() -> Entity` | エンティティを予約します。`flush_commands`の後に有効になります |
| `despawn(entity) -> bool` | エンティティと全コンポーネントを削除します。存在しなければ`false`を返します |
| `try_despawn(entity) -> Result<(), WorldError>` | 同上。失敗時にエラーを返します |
| `is_alive(entity) -> bool` | エンティティが有効かどうかを返します |
| `entities_with::<T>() -> Vec<Entity>` | `T`を持つエンティティをスロット番号順に返します |

`despawn`は**子エンティティを削除しません**。詳しくは[Transformと階層](./transform.md#削除と付け替え)を参照してください。

## コンポーネントの操作

| メソッド | 説明 |
|---|---|
| `insert(entity, component) -> bool` | 追加、または置き換えます。エンティティが無効なら`false`を返します |
| `try_insert(entity, component) -> Result<(), WorldError>` | 同上。失敗時にエラーを返します |
| `remove::<T>(entity) -> Option<T>` | 取り外して返します |
| `try_remove::<T>(entity) -> Result<T, WorldError>` | 同上。失敗した理由がわかります |
| `get::<T>(entity) -> Option<&T>` | 参照を返します |
| `get_mut::<T>(entity) -> Option<&mut T>` | 可変参照を返し、変更済みとして記録します |
| `add_child(parent, child)` | [親子関係](./transform.md#親子関係)を作ります |

### WorldError

| バリアント | 意味 |
|---|---|
| `InvalidEntity(Entity)` | エンティティが存在しないか、すでに削除されています |
| `MissingComponent { entity, component }` | エンティティが対象のコンポーネントを持っていません |

## そのほかの操作

| 分類 | メソッド |
|---|---|
| [クエリ](./query.md) | `query::<Q>()`、`query_mut::<Q>()`、`query2::<A, B>()`(互換用) |
| [リソース](./resources.md) | `insert_resource`、`resource`、`resource_mut` |
| [メッセージ](./messages.md) | `add_messages`、`send_message`、`messages`、`messages_mut`、`update_messages` |
| [ステート](./state.md) | `init_state` |
| [SystemContext](./system_context.md) | `system_context()` |
| Commands | `commands()`、`flush_commands()` |

## Commands

`Commands`は、エンティティの構成の変更を後でまとめて適用するためのバッファです。`SystemContext::commands()`で取得します。変更は積んだ順に、**そのシステムの直後**に適用され、次のシステムから見えるようになります。

```rust,noplayground
use clione::prelude::*;

struct Health(i32);

fn remove_dead(ctx: &mut SystemContext) {
    let query = ctx.query::<&Health>();
    for (entity, health) in query.iter() {
        if health.0 <= 0 {
            ctx.commands().despawn(entity);
        }
    }
}

let mut app = App::new();
app.add_systems(ScheduleStage::Update, remove_dead);
let entity = app.world_mut().spawn();
app.world_mut().insert(entity, Health(0));
app.update();
assert!(!app.world().is_alive(entity));
```

| メソッド | 説明 |
|---|---|
| `insert(entity, component)` | コンポーネントを追加、または置き換えます |
| `remove::<T>(entity)` | コンポーネントを取り外します |
| `despawn(entity)` | エンティティを削除します |
| `add_child(parent, child)` | 親子関係を作ります |
| `spawn(&mut world) -> Entity` | エンティティを予約します。システムでは代わりに`SystemContext::spawn()`を使います |
| `apply(&mut world)` | 積まれた変更を適用します。通常は自動で呼ばれます |
| `is_empty() -> bool` | 積まれた変更がないかどうかを返します |

- 適用する時点で無効になっているエンティティへの操作は、無視されます。
- リソースを追加するメソッドはありません。システムの中で追加する場合は、`&mut World`を受け取るシステムを使います。

## 変更検知

コンポーネントとリソースの変更は、tickの間だけ記録されます。クエリからは[`Added`と`Changed`](./query.md#フィルタ)で利用できます。

| メソッド | `true`または`Some`になる条件 |
|---|---|
| `is_component_added::<T>(entity)` | このtickに`T`が新しく追加された |
| `is_entity_component_changed::<T>(entity)` | このtickに`T`が追加、置き換え、可変参照、または削除された |
| `is_component_changed::<T>()` | いずれかのエンティティで、上の変更があった |
| `component_change_generation::<T>(entity)` | 最後の変更の世代番号。大きいほど新しい変更です |
| `is_resource_changed::<T>()` | このtickに`T`が登録、または可変参照された |

次の点に注意してください。

- 値が変わったかどうかではなく、**可変参照を取得したかどうか**で記録されます。`&mut T`を含むクエリを反復すると、値を変えなくても変更として扱われます。
- 記録はtickの最後にすべて消えます。システムが実行された**後**に起きた変更は、そのシステムからは次のtickでも見えません。変更を読むシステムは、変更するシステムより後に実行してください。
- tickとtickの間(`App::update`の外)に行った変更は、次のtickで見えます。

記録を手動で消すには、`clear_component_changes()`、`clear_resource_changes()`、`clear_resource_changed::<T>()`を使います。
