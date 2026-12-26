# クエリ

クエリは、指定したコンポーネントを持つエンティティを列挙します。

| 型 | 取得方法 | できること |
|---|---|---|
| `Query<Q>` | `query::<Q>()` | 読み取り |
| `QueryMut<Q>` | `query_mut::<Q>()` | 読み取りと変更 |

どちらも`World`と`SystemContext`から取得できます。

```rust,noplayground
use clione::prelude::*;

struct Player;
struct Position(f32);
struct Velocity(f32);

fn movement(ctx: &mut SystemContext) {
    let mut query = ctx.query_mut::<(&mut Position, &Velocity, With<Player>)>();
    for (_entity, (position, velocity, _)) in query.iter_mut() {
        position.0 += velocity.0;
    }
}
# let mut app = App::new();
# let e = app.world_mut().spawn();
# app.world_mut().insert(e, Player);
# app.world_mut().insert(e, Position(0.0));
# app.world_mut().insert(e, Velocity(2.0));
# app.add_systems(ScheduleStage::Update, movement);
# app.update();
# assert_eq!(app.world().get::<Position>(e).unwrap().0, 2.0);
```

## 指定できる内容

| 要素 | `query` | `query_mut` | 得られる値 |
|---|---|---|---|
| `&T` | ○ | ○ | `&T` |
| `&mut T` | × | ○ | `&mut T` |
| `With<T>`、`Without<T>` | ○ | ○ | フィルタ自身(`_`で受けます) |
| `Added<T>`、`Changed<T>` | ○ | ○ | フィルタ自身(`_`で受けます) |
| 2〜8要素のタプル | ○ | ○ | 各要素の値のタプル |

- タプルのすべての条件を満たすエンティティだけが対象になります。
- 要素が1つの場合はタプルにせず、`query::<&Position>()`のように書きます。
- 9個以上の要素が必要な場合は、`((&A, &B), &C)`のようにタプルを入れ子にできます。
- `Option<&T>`は使えません。省略可能なコンポーネントは、別のクエリの`get`で調べます。
- `query`に渡せる型は`QuerySpec`を、`query_mut`に渡せる型は`QueryMutSpec`を実装しています。どちらも通常は自分で実装する必要はありません。
- エンティティのIDは常に一緒に返されるため、指定は不要です。

```rust,noplayground
# use clione::prelude::*;
struct Name(&'static str);
struct Title(&'static str);

fn print_names(ctx: &mut SystemContext) {
    let names = ctx.query::<&Name>();
    let titles = ctx.query::<&Title>();
    for (entity, name) in names.iter() {
        // Titleは持っていなくてもかまいません
        let title = titles.get(entity).map_or("", |title| title.0);
        println!("{title}{}", name.0);
    }
}
# let mut app = App::new();
# app.add_systems(ScheduleStage::Update, print_names);
# app.update();
```

## フィルタ

| フィルタ | 対象になるエンティティ |
|---|---|
| `With<T>` | `T`を持つ |
| `Without<T>` | `T`を持たない |
| `Added<T>` | このtickに`T`が新しく追加された。置き換えは含みません |
| `Changed<T>` | このtickに`T`が追加、置き換え、または可変参照された |

`Added`と`Changed`の記録はtickの最後に消えます。見えるのは、同じtickでより先に行われた変更と、tickの間に行われた変更だけです。詳しくは[変更検知](./world.md#変更検知)を参照してください。

`Changed<T>`だけを指定すると、`T`が**削除された**エンティティも対象になります。`(&T, Changed<T>)`のように`&T`と組み合わせると除外できます。

## Queryのメソッド

| メソッド | 説明 |
|---|---|
| `iter()` | `(Entity, 値)`のイテレータを返します |
| `get(entity) -> Option<値>` | 1つのエンティティの値を返します。条件に合わなければ`None`です |
| `len() -> usize` | 条件に合うエンティティを数えます。呼ぶたびに全件を調べます |
| `is_empty() -> bool` | 条件に合うエンティティがないかどうかを返します |

## QueryMutのメソッド

| メソッド | 説明 |
|---|---|
| `iter_mut()` | `(Entity, 値)`のイテレータ(`QueryMutIter`)を返します |
| `get_mut(entity) -> Option<値>` | 1つのエンティティの値を返します |
| `len() -> usize` | **候補**の数を返します |
| `is_empty() -> bool` | **候補**がないかどうかを返します |

`QueryMut`の`len`と`is_empty`は、`Without`、`Added`、`Changed`を考慮しません。正確な数が必要な場合は`iter_mut().count()`を使います。ただし、その場合は`&mut T`で指定したコンポーネントが変更済みとして記録されます。

## 挙動の詳細

- 反復の順序は、エンティティのスロット番号順です。スロットは再利用されるため、作成順とは限りません。
- 対象の候補は、クエリを作った時点で決まります。
- `query_mut`に同じコンポーネントを2回指定すると、**パニック**します。`(&mut A, &A)`だけでなく、`(&mut A, With<A>)`も該当します。
- 1つのシステムで複数のクエリを使う場合は、[競合のルール](./system_context.md#競合のルール)に従う必要があります。

## 互換用の型

`Query2<A, B>`は`Query<(&A, &B)>`の別名です。新しいコードでは`Query`を使ってください。
