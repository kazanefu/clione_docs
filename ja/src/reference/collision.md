# 衝突判定

`CollisionPlugin`は、`Collider`を持つエンティティ同士の重なりを検出します。`DefaultPlugin`に含まれています。型は`prelude`にないため、`clione::clione_collision`からインポートします。

検出だけを行い、エンティティを押し戻したり動かしたりはしません。

```rust,noplayground
use clione::{clione_collision::*, clione_core::CorePlugins, prelude::*};

struct Enemy;
struct Bullet;

struct HitSet;
impl SystemSet for HitSet {}

fn hit_enemies(ctx: &mut SystemContext) {
    let enemies = ctx.query::<&Enemy>();
    let bullets = ctx.query::<&Bullet>();
    let mut events = ctx.message_reader::<CollisionEvent>().unwrap();
    for event in events.read() {
        let CollisionEvent::Started(pair, _) = event else {
            continue;
        };
        // どちらがaになるかは決まっていないため、両方の組み合わせを調べます
        for (enemy, bullet) in [(pair.a, pair.b), (pair.b, pair.a)] {
            if enemies.get(enemy).is_some() && bullets.get(bullet).is_some() {
                ctx.commands().despawn(enemy);
                ctx.commands().despawn(bullet);
            }
        }
    }
}

let mut app = App::new();
app.add_plugins(CorePlugins).add_plugins(CollisionPlugin);
app.add_set_dependency(CollisionSet, HitSet).unwrap();
app.add_systems_in_set(ScheduleStage::PostUpdate, HitSet, hit_enemies)
    .unwrap();

let world = app.world_mut();
let enemy = world.spawn();
world.insert(enemy, Enemy);
world.insert(enemy, Transform::from_translation(Vec2::new(5.0, 5.0)));
world.insert(enemy, Collider::from_image(&Image::from_raw_text("<O>")));
let bullet = world.spawn();
world.insert(bullet, Bullet);
world.insert(bullet, Transform::from_translation(Vec2::new(6.5, 5.5)));
world.insert(bullet, Collider::new(ColliderShape::Circle(Circle::new(0.4))));

app.update();
assert!(!app.world().is_alive(enemy));
```

## 検出のタイミング

検出は`PostUpdate`の`CollisionSet`で行われます。

| 読み取る場所 | 受け取るタイミング |
|---|---|
| `PostUpdate`で`CollisionSet`より後 | 同じtick |
| `Update` | 次のtick |

位置の決まり方は次のとおりです。

- 親のないエンティティは、最新の`Transform`を使います。`Update`での移動が同じtickに反映されます。
- 親のあるエンティティは、`PreUpdate`で計算された`GlobalTransform`を使います。`Update`での移動は次のtickに反映されます。
- `Transform`のないエンティティは、ワールドの原点にあるものとして扱います。

tickの時点での重なりだけを調べるため、**速く動く物体は薄い壁をすり抜ける**ことがあります。1 tickの移動量を小さくするか、移動を複数回に分けて`colliders_intersect`で調べてください。

## Collider

| フィールド | 型 | 説明 |
|---|---|---|
| `shape` | `ColliderShape` | 形状 |
| `offset` | `Vec2` | エンティティの位置からのずれ |
| `filter` | `CollisionFilter` | 衝突する相手の条件 |

| メソッド | 説明 |
|---|---|
| `new(shape)` | 形状から作ります。ずれはなく、すべてと衝突します |
| `from_image(&image)` | 画像の透明でないセルから作ります。`Collider::from(image)`でも作れます |
| `with_offset(offset)`、`with_filter(filter)` | 値を設定して返します |

スプライトに`center`を設定した場合は、コライダーにも同じだけの`offset`が必要です。`from_image`では`with_offset(-center)`とします。

## 形状

| `ColliderShape` | 作り方 | 基準の位置 | 回転 |
|---|---|---|---|
| `Circle` | `Circle::new(radius)` | 円の中心 | - |
| `Aabb` | `Aabb::new(min, max)` | `min`と`max`で指定 | しない |
| `Rectangle` | `Rectangle::new(size)` | 長方形の**中心** | する |
| `Cells` | `Cells::new(&positions)`、`Cells::from_image(&image)` | 各セルの左上 | しない |

- 回転しない四角形には、計算の軽い`Aabb`が適しています。
- `Rectangle`の`with_rotation(rotation)`で指定した回転は、エンティティの回転に加算されます。`Rectangle`だけは、`offset`もエンティティと一緒に回転します。
- `Cells`の位置は、セルに合わせて切り下げられます。
- エンティティの拡大率は、すべての形状で無視されます。
- **面積のある重なり**だけが衝突です。辺や点で接しているだけでは衝突しません。面積がゼロの形状は、何とも衝突しません。

1行の文字列など、セルに合わせた四角形の例です。

```rust,noplayground
use clione::{clione_collision::*, prelude::*};

// 左上がエンティティの位置にある、幅5、高さ1の四角形
let label = Collider::new(ColliderShape::Aabb(Aabb::new(
    Vec2::ZERO,
    Vec2::new(5.0, 1.0),
)));

// エンティティを中心に振り回される剣
let sword = Collider::new(ColliderShape::Rectangle(Rectangle::new(Vec2::new(6.0, 1.0))))
    .with_offset(Vec2::new(3.0, 0.0));
```

### Cellsのメソッド

| メソッド | 説明 |
|---|---|
| `new(&[Vec2i])` | セルの位置から作ります。重複は無視します |
| `from_image(&image)` | 透明でないセルから作ります |
| `cells() -> &[Vec2i]` | セルの一覧 |
| `len()`、`is_empty()` | セルの数、空かどうか |
| `contains(position) -> bool` | セルを含むかどうか |
| `add_cell(position)`、`remove_cell(position)` | セルを追加、削除します |

`from_image`は、文字のないセルでも、色が`Transparent`でなければ対象にします。`Image::from_raw_text`の空白文字も対象になります。

## CollisionEvent

衝突しているペアごとに、毎tick必ず1つ送られます。

| バリアント | 送られるとき |
|---|---|
| `Started(pair, context)` | 重なり始めた |
| `Persisted(pair, context)` | 前のtickから重なり続けている |
| `Ended(pair, context)` | 重ならなくなった。またはコライダーやエンティティが削除された |

`event.pair()`で、種類に関係なく`CollisionPair`を取り出せます。

`Ended`は、エンティティが削除された後にも届きます。ペアのエンティティがまだ有効とは限りません。

### CollisionPair

公開フィールドは`a`と`b`です。`(a, b)`と`(b, a)`は同じペアとして扱われます。どちらのエンティティが`a`になるかに**意味はありません**。

`CollisionPair::new(a, b)`は、同じエンティティを2つ渡すと`None`を返します。

### CollisionContext

`point: Vec2`は、2つの形状を囲む四角形の中心同士の中点です。目安の位置であり、実際に重なっている場所とは限りません。

## CollisionState

現在の衝突を調べるためのリソースです。

| メソッド | 説明 |
|---|---|
| `is_colliding(pair) -> bool` | ペアが衝突しているかどうか |
| `collisions()` | 衝突しているペアのイテレータ。順序は決まっていません |
| `collision_count() -> usize` | 衝突しているペアの数 |

## CollisionFilter

コライダーが属するレイヤーと、衝突する相手のレイヤーを指定します。

| フィールド | 説明 |
|---|---|
| `membership: CollisionLayers` | 自分が属するレイヤー |
| `filters: CollisionLayers` | 衝突する相手のレイヤー |

衝突するのは、**お互いが相手のレイヤーを受け入れる**場合だけです。既定では、すべてのレイヤーに属し、すべてのレイヤーと衝突します。

```rust,noplayground
use clione::clione_collision::*;

const PLAYER: CollisionLayer = CollisionLayer::new(0);
const ENEMY: CollisionLayer = CollisionLayer::new(1);
const WALL: CollisionLayer = CollisionLayer::new(2);

let player = CollisionFilter {
    membership: PLAYER.into(),
    filters: ENEMY | WALL,
};
let enemy = CollisionFilter {
    membership: ENEMY.into(),
    filters: PLAYER | WALL,
};
assert!(player.allows(enemy));
assert!(!enemy.allows(enemy)); // 敵同士は衝突しません
```

| 型 | 主な項目 |
|---|---|
| `CollisionLayer` | `new(index)`(0〜63。範囲外は**パニック**)、`bits()`、`MAX_LAYERS` |
| `CollisionLayers` | `NONE`、`ALL`、`new(&[layer])`、`from_layer(layer)`、`bits()`、`contains(layer)`、`intersects(other)` |

`CollisionLayers`は、レイヤーや`u64`から`into()`で作れます。`|`で結合し、`&`で共通部分を取り出せます。

なお、描画の`Layer`と`CollisionLayer`は別のものです。

## CollisionError

不正なコライダーは判定から除外され、その間は毎tick `CollisionError`メッセージが送られます。フィールドは`entity`と`kind`です。

| `CollisionErrorKind` | 原因 |
|---|---|
| `NonFiniteBounds` | 位置または計算した範囲が有限でない |
| `InvalidCircleRadius` | 半径が負、または有限でない |
| `InvalidAabbBounds` | `min`が`max`より大きい、または有限でない |
| `InvalidRectangle` | 大きさが負、または大きさか回転が有限でない |

## 直接判定する

`colliders_intersect(&a, a_origin, &b, b_origin) -> bool`は、エンティティやプラグインを使わずに2つの形状の重なりを調べます。移動できるかどうかを事前に確認する場合などに使います。

```rust,noplayground
use clione::{clione_collision::*, prelude::*};

let player = ColliderShape::Aabb(Aabb::new(Vec2::ZERO, Vec2::ONE));
let wall = ColliderShape::Aabb(Aabb::new(Vec2::ZERO, Vec2::new(1.0, 10.0)));

let next_position = Vec2::new(4.5, 2.0);
assert!(colliders_intersect(&player, next_position, &wall, Vec2::new(5.0, 0.0)));
```

`Rectangle`の回転は、形状自身の`rotation`だけが使われます。

## 性能の調整

### SpatialHashConfig

近くにあるコライダーを探すための、格子の大きさを設定するリソースです。結果には影響せず、速度だけが変わります。既定値は`1.0`です。一般的なコライダーの大きさに近い値にしてください。

| メソッド | 説明 |
|---|---|
| `new(cell_size) -> Result<Self, SpatialHashConfigError>` | 正の有限な値で作ります |
| `cell_size() -> f32` | 格子の大きさ |
| `set_cell_size(cell_size) -> Result<(), _>` | 変更します。エラーの場合は元の値を保ちます |

エラーは`NonFinite`(有限でない)または`NonPositive`(ゼロ以下)です。

`CollisionPlugin`は、すでに登録されている設定を上書きしません。

```rust,noplayground
use clione::{clione_collision::*, prelude::*};

let mut app = App::new();
app.insert_resource(SpatialHashConfig::new(4.0).unwrap());
app.add_plugins(CollisionPlugin);
```

### 並列化

`parallel`フィーチャを有効にすると、詳細な形状の判定を複数のスレッドで行います。

```toml
[dependencies]
clione = { version = "0.3", features = ["parallel"] }
```

調べるペアの候補が少ないときは、1スレッドで処理されます。境目は`ParallelCollisionConfig`リソースで設定でき、既定値は64です。

| メソッド | 説明 |
|---|---|
| `new(minimum_candidate_count)` | 境目を指定して作ります |
| `minimum_candidate_count()` | 現在の値 |
| `set_minimum_candidate_count(count)` | 変更します |

フィーチャが無効な場合、この設定は使われません。
