# Transformと階層

| コンポーネント | 意味 | 変更する人 |
|---|---|---|
| `Transform` | 親から見た位置、回転、拡大率 | ゲーム |
| `GlobalTransform` | ワールドでの位置、回転、拡大率 | `TransformPlugin` |

`TransformPlugin`は、`PreUpdate`で`Transform`から`GlobalTransform`を計算します。`GlobalTransform`を自分で追加する必要はありません。

## Transform

| フィールド | 型 | 説明 |
|---|---|---|
| `translation` | `Vec2` | 位置 |
| `rotation` | `f32` | 回転(ラジアン)。正の値は画面上で時計回り |
| `scale` | `Vec2` | 拡大率 |

| 項目 | 説明 |
|---|---|
| `IDENTITY` | 原点、回転なし、等倍。`Transform::default()`と同じです |
| `new(translation, rotation, scale)` | すべてを指定して作ります |
| `from_translation(translation)` | 位置だけを指定して作ります |
| `from_rotation(rotation)` | 回転だけを指定して作ります |
| `from_scale(scale)` | 拡大率だけを指定して作ります |
| `translate(translation)` | 親の座標系で移動します |
| `rotate(rotation)` | 回転を加えます |
| `scale_by(scale)` | 拡大率を成分ごとに掛けます |
| `compute_affine() -> Affine2` | アフィン変換に変換します |
| `transform_point(point)` | ローカル座標の点を親の座標に変換します |
| `is_finite()` | すべての値が有限かどうか |

`translate`、`rotate`、`scale_by`は`&mut Self`を返すため、続けて呼び出せます。

> 回転と拡大率は、**スプライトの見た目を変えません**。子エンティティの位置と、`Rectangle`コライダーの回転にだけ影響します。衝突判定では、エンティティの拡大率は無視されます。

## GlobalTransform

読み取り専用として扱います。書き換えても、次の`PreUpdate`で上書きされます。

| 項目 | 説明 |
|---|---|
| `IDENTITY` | ワールドの原点 |
| `translation() -> Vec2` | ワールドでの位置 |
| `affine() -> &Affine2`、`compute_affine() -> Affine2` | アフィン変換 |
| `transform_point(point)` | ローカル座標の点をワールド座標に変換します |
| `transform_vector(vector)` | 方向をワールド座標に変換します |
| `inverse_transform_point(point) -> Option<Vec2>` | ワールド座標の点をローカル座標に変換します |
| `inverse() -> Option<GlobalTransform>` | 逆変換 |
| `determinant()`、`is_finite()` | 行列式、有限かどうか |
| `from_transform(&transform)` | 親のないエンティティの値を計算します |
| `from_parent(&parent, &local)` | 親の値から子の値を計算します |

`Update`で`Transform`を変更した場合、`GlobalTransform`に反映されるのは次のtickです。スポーンした直後のエンティティは、次の`PreUpdate`まで`GlobalTransform`を持ちません。

## 親子関係

`add_child(parent, child)`で親子関係を作ります。`World`と`Commands`の両方にあります。

```rust,noplayground
use clione::{clione_core::CorePlugins, prelude::*};

let mut app = App::new();
app.add_plugins(CorePlugins);

let world = app.world_mut();
let ship = world.spawn();
world.insert(ship, Transform::from_translation(Vec2::new(10.0, 5.0)));
let turret = world.spawn();
world.insert(turret, Transform::from_translation(Vec2::new(2.0, 0.0)));
world.add_child(ship, turret);

app.update();
let global = app.world().get::<GlobalTransform>(turret).unwrap();
assert_eq!(global.translation(), Vec2::new(12.0, 5.0));
```

| コンポーネント | 説明 |
|---|---|
| `Parent(pub Entity)` | 親。子に付きます |
| `Children(pub Vec<Entity>)` | 子の一覧。親に付きます |

どちらも`clione::clione_core`からインポートします。

- 計算は、`Transform`を持ち`Parent`を持たないエンティティから始まり、`Children`をたどって進みます。
- 最上位の親は`Transform`を持つ必要があります。持たない場合、その子孫は計算されません。
- `Transform`を持たない子は、親と同じ位置に置かれます。
- 関係を循環させないでください。

## 削除と付け替え

階層には、自動で行われないことがいくつかあります。

- 親を`despawn`しても、**子は残ります**。残った子は`Parent`を持ち続けるため、`GlobalTransform`が更新されなくなります。
- 子を`despawn`しても、親の`Children`からは取り除かれません。描画や計算に影響はありませんが、一覧には無効なエンティティが残ります。
- すでに親がいる子に`add_child`を呼んでも、**親は変わりません**。新しい親の`Children`には追加されるため、両方の親に属した状態になります。

子孫ごと削除する関数と、親を付け替える関数の例を示します。

```rust,noplayground
use clione::{clione_core::{Children, Parent}, prelude::*};

fn despawn_recursive(world: &mut World, entity: Entity) {
    let children = world
        .get::<Children>(entity)
        .map(|children| children.0.clone())
        .unwrap_or_default();
    for child in children {
        despawn_recursive(world, child);
    }
    world.despawn(entity);
}

fn set_parent(world: &mut World, child: Entity, parent: Entity) {
    if let Some(Parent(old)) = world.remove::<Parent>(child)
        && let Some(children) = world.get_mut::<Children>(old)
    {
        children.0.retain(|&entity| entity != child);
    }
    world.add_child(parent, child);
}
#
# let mut world = World::new();
# let (a, b, c) = (world.spawn(), world.spawn(), world.spawn());
# world.add_child(a, c);
# set_parent(&mut world, c, b);
# assert_eq!(world.get::<Parent>(c).unwrap().0, b);
# assert!(world.get::<Children>(a).unwrap().0.is_empty());
# despawn_recursive(&mut world, b);
# assert!(!world.is_alive(c) && world.is_alive(a));
```

`SystemContext`を使うシステムで子孫ごと削除する場合は、`Children`のクエリをたどって`commands().despawn`を呼びます。
