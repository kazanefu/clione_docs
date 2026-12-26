# ピクセル物理

`clione_pxphysics`クレートは、砂、液体、気体、火などが動く「落ちる砂」型の物理シミュレーションを提供します。ワールドの1ピクセルごとに物質があり、落下、流動、上昇、燃焼、反応を行います。`clione`には含まれないため、依存関係とプラグインの両方を追加します。

```toml
[dependencies]
clione = "0.3"
clione_pxphysics = "0.3"

# デバッグビルドでも十分な速さで動かすための設定です
[profile.dev.package.clione_pxphysics]
opt-level = 3
```

## 基本の使い方

次の4つのコンポーネントを、同じエンティティに追加します。

| コンポーネント | 役割 |
|---|---|
| `PixelWorld` | 物質が動くワールド |
| `PixelView(Vec2i)` | キャンバスの左上に表示するワールドの位置。変更するとスクロールします |
| [`PixelCanvas`](./render.md#pixelcanvas) | 描画先 |
| `Transform` | 画面上の位置(セル単位) |

```rust,noplayground,no_run
use clione::{clione_render::Camera, prelude::*};
use clione_pxphysics::{Materials, PixelPhysicsPlugin, PixelView, PixelWorld, standard::*};
use std::time::Duration;

const VIEW: Size = Size::new(80, 24);

fn main() {
    let mut fixed_time = FixedTime::new(Duration::from_micros(16_667));
    fixed_time.set_max_steps(Some(4));

    let mut app = App::new();
    app.add_plugins(DefaultPlugin { output_frame_size: VIEW })
        .add_plugins(PixelPhysicsPlugin)
        .insert_resource(fixed_time)
        .add_systems(ScheduleStage::Startup, setup)
        .add_systems(ScheduleStage::Update, quit);
    app.run();
}

fn setup(ctx: &mut SystemContext) {
    let mut pixels = PixelWorld::new(200, 100, Materials::standard(), 42);
    pixels.fill_rect(Vec2i::new(0, 40), Vec2i::new(199, 99), STONE);
    pixels.fill_circle(Vec2i::new(30, 10), 6, SAND);
    pixels.fill_circle(Vec2i::new(50, 10), 6, WATER);

    let terrain = ctx.spawn();
    let camera = ctx.spawn();
    let commands = ctx.commands();
    commands.insert(terrain, pixels);
    commands.insert(terrain, PixelView::default());
    commands.insert(terrain, PixelCanvas::new(Size::new(80, 48))); // 80×24セル
    commands.insert(terrain, Transform::default());

    commands.insert(
        camera,
        Camera {
            target_rect: Rect::new(Vec2i::new(0, 0), VIEW),
            ..Default::default()
        },
    );
    commands.insert(camera, Transform::default());
}

fn quit(ctx: &mut SystemContext) {
    if ctx.resource::<KeyboardInput>().unwrap().quit_requested() {
        ctx.resource_mut::<AppExit>().unwrap().request();
    }
}
```

## PixelPhysicsPlugin

| 処理 | ステージ | セット |
|---|---|---|
| 一時停止していないすべての`PixelWorld`を1ステップ進める | `FixedUpdate` | `PixelPhysicsSet` |
| `PixelWorld`を`PixelCanvas`に描く | `RenderPrepare` | `PixelDrawSet` |

- シミュレーションの速さは[`FixedTime`](./time.md#fixedtime)で決まります。処理が追いつかないときにゲームが止まらないよう、[`set_max_steps`](./time.md#実行回数の上限)で上限を設定してください。
- `PixelView`がないワールドはシミュレーションだけが行われ、描画されません。
- キャンバスの`active`が`false`の間は描画されません。
- `PixelWorld`はリソースにすることも、プラグインなしで単独で使うこともできます。その場合は、自分で`step`と`draw`を呼びます。

## PixelWorld

ピクセルを単位とする長方形のワールドです。左上が`(0, 0)`で、Y軸は下向きです。ワールドの外は、壊れない固体として扱われます。

### 作成と状態

| 項目 | 説明 |
|---|---|
| `new(width, height, materials, seed)` | 空のワールドを作ります。幅と高さが1〜32768でない場合は**パニック**します |
| `width()`、`height()` | 大きさ(`u32`) |
| `materials()` | 物質の一覧。**作成後は変更できません** |
| `step()` | 1ステップ進めます |
| `is_at_rest() -> bool` | 次のステップで何も動かず、何も変わらないかどうか |
| `paused: bool` | `true`の間は、プラグインが進めません。`step`は直接呼べば進みます |
| `particle_gravity: f32` | 粒子にかかる下向きの加速度。初期値は`0.08`(ピクセル/ステップ²) |

同じシードで同じ操作を同じ順に行うと、常に同じ結果になります。

### ピクセルの読み書き

| メソッド | 説明 |
|---|---|
| `get(point) -> Option<MaterialId>` | 物質を返します。範囲外なら`None` |
| `set(point, material) -> bool` | 物質を置き換えます。範囲外なら`false` |
| `fill_rect(min, max, material)` | 長方形を塗ります。`max`も**含みます** |
| `fill_circle(center, radius, material)` | 円を塗ります。半径`0`なら1ピクセル |
| `contains(point) -> bool` | ワールドの内側かどうか |
| `is_solid(point) -> bool` | 固体または粉かどうか。ワールドの外は`true` |
| `count(material) -> usize` | ワールド全体にある、その物質のピクセル数 |
| `ignite(point) -> bool` | 火をつけます。燃えない物質なら`false` |
| `color(point) -> Color` | 表示する色。空のピクセルと範囲外は`Transparent` |
| `draw(&mut canvas, view)` | ワールドと粒子をキャンバスに描きます。キャンバスの全ピクセルを上書きします |

`fill_rect`の`max`は右下の**位置**です。大きさを渡す`PixelCanvas::fill_rect`とは異なります。

```rust,noplayground
use clione::prelude::*;
use clione_pxphysics::{Materials, PixelWorld, standard::SAND};

let mut world = PixelWorld::new(32, 16, Materials::standard(), 1);
world.set(Vec2i::new(5, 0), SAND);
for _ in 0..20 {
    world.step();
}
// 砂が底に落ちました
assert_eq!(world.get(Vec2i::new(5, 15)), Some(SAND));
```

## 標準の物質

`Materials::standard()`には、`clione_pxphysics::standard`モジュールの次の物質が含まれます。

| 定数 | 名前 | 種類 | 密度 | 硬さ | 性質 |
|---|---|---|---|---|---|
| `EMPTY` | `empty` | 空 | - | - | 何もない状態。`MaterialId::EMPTY`と同じ |
| `BEDROCK` | `bedrock` | 固体 | - | 破壊不可 | 爆発でも酸でも壊れない |
| `STONE` | `stone` | 固体 | - | 20 | 壊れると`GRAVEL`になる |
| `METAL` | `metal` | 固体 | - | 90 | 硬い。壊れると`GRAVEL`になる |
| `WOOD` | `wood` | 固体 | - | 12 | 燃える |
| `COAL` | `coal` | 固体 | - | 12 | 長く燃える |
| `ICE` | `ice` | 固体 | - | 14 | 火や溶岩で`WATER`になる |
| `SAND` | `sand` | 粉 | 180 | 1 | 山を作る |
| `GRAVEL` | `gravel` | 粉 | 190 | 1 | 石や金属の破片 |
| `GUNPOWDER` | `gunpowder` | 粉 | 170 | 1 | 非常に速く燃える。爆発はしない |
| `WATER` | `water` | 液体 | 100 | 1 | 火を消し、`STEAM`にする |
| `OIL` | `oil` | 液体 | 80 | 1 | 水に浮き、燃える |
| `ACID` | `acid` | 液体 | 110 | 1 | 多くの物質を溶かして減る。水に触れると薄まる |
| `LAVA` | `lava` | 液体 | 160 | 1 | ゆっくり流れ、火をつける。水に触れると`STONE`になる |
| `STEAM` | `steam` | 気体 | 2 | - | 時間がたつと60%が`WATER`に戻り、残りは消える |
| `SMOKE` | `smoke` | 気体 | 3 | - | 時間がたつと消える |
| `FLAMMABLE_GAS` | `flammable gas` | 気体 | 1 | - | 速く燃える |
| `FIRE` | `fire` | 火 | - | - | 燃える物質に広がり、30%が`SMOKE`を残す |

固体は、`set`などで支えを取り除いても落ちません。崩すには[`collapse_fragments`](#地形を崩す)を使います。爆発の後は自動で崩れます。

## 独自の物質

`Materials`に物質と反応を追加してから、`PixelWorld::new`に渡します。

```rust,noplayground
use clione::prelude::*;
use clione_pxphysics::{
    Material, MaterialId, Materials, PixelWorld, Reaction, standard::WATER,
};

let mut materials = Materials::standard();
let salt = materials.add(Material::powder("salt", 170, Color::rgb(235, 235, 240)));
let honey = materials.add(Material {
    viscosity: 0.9,
    flow_distance: 2,
    ..Material::liquid("honey", 140, Color::rgb(230, 160, 30))
});
// 水は塩を溶かします
materials.add_reaction(
    WATER,
    salt,
    Reaction::new(0.05).neighbor_becomes(MaterialId::EMPTY),
);
assert_eq!(materials.find("honey"), Some(honey));

let world = PixelWorld::new(200, 100, materials, 1);
# let _ = world;
```

### Materials

| メソッド | 説明 |
|---|---|
| `new()` | `EMPTY`だけを含む一覧を作ります |
| `standard()` | 標準の物質を含む一覧を作ります |
| `add(material) -> MaterialId` | 物質を追加します。`EMPTY`を含めて256種類を超えると**パニック**します |
| `add_reaction(material, neighbor, reaction)` | 2つの物質が触れたときの反応を設定します |
| `reaction(material, neighbor) -> Option<Reaction>` | 設定された反応 |
| `get(id)`、`get_mut(id)` | 物質の参照。未登録なら`None` |
| `find(name) -> Option<MaterialId>` | 名前が一致する最初の物質 |
| `iter()` | `(MaterialId, &Material)`のイテレータ。`EMPTY`も含みます |

`MaterialId`は、`add`の戻り値か`standard`の定数で取得します。`index()`は一覧の中での番号を返します。別の一覧で得たIDを使うと、番号が同じ別の物質を指すか、未登録なら`EMPTY`のように扱われます。

背景に色を付けるには、`EMPTY`の色を変えます。この場合、空のピクセルも不透明になります。

```rust,noplayground
# use clione::prelude::*;
# use clione_pxphysics::{Materials, standard::EMPTY};
let mut materials = Materials::standard();
materials.get_mut(EMPTY).unwrap().color = Color::rgb(14, 16, 26);
```

### Material

| コンストラクタ | 説明 |
|---|---|
| `solid(name, hardness, color)` | 動かない固体 |
| `powder(name, density, color)` | 落ちて山を作る粉 |
| `liquid(name, density, color)` | 落ちて横に広がる液体 |
| `gas(name, density, color)` | 上昇する気体 |
| `fire(name, min_steps, max_steps, color)` | 指定した範囲の寿命で消える火 |

| フィールド | 型 | 初期値 | 説明 |
|---|---|---|---|
| `name` | `String` | - | 名前 |
| `kind` | `MaterialKind` | - | 動き方。`Empty`、`Solid`、`Powder`、`Liquid`、`Gas`、`Fire` |
| `density` | `u8` | 固体は255、火は0 | 粉と液体は、より軽い液体に沈みます。気体は、より重い気体の中を上昇します |
| `color` | `Color` | - | 色 |
| `color_variation` | `u8` | 12(火は60) | ピクセルごとの色のばらつき。`Color::Rgb`でだけ有効です |
| `viscosity` | `f32` | `0.0` | 粉と液体が、1ステップの間に動かずにとどまる確率 |
| `flow_distance` | `u8` | 14 | 液体が低い場所を探す距離。大きいほど水面が平らになりますが、処理が重くなります |
| `hardness` | `u8` | 1 | 爆発への強さ。`Material::INDESTRUCTIBLE`なら壊れません |
| `debris` | `Option<MaterialId>` | `None` | 壊れたときや崩れたときに変わる物質。`None`なら、爆発で固体は消え、粉と液体はそのまま飛びます |
| `ignites` | `bool` | `false` | 隣の燃える物質に火をつけるかどうか。`Fire`は常に火をつけます |
| `flammability` | `Option<Flammability>` | `None` | 燃え方 |
| `decay` | `Option<Decay>` | 火以外は`None` | 時間による変化 |

### Flammability

| フィールド | 説明 |
|---|---|
| `chance: f32` | 隣の火1つにつき、1ステップの間に燃え始める確率 |
| `burn_time: u8` | 燃え続けるステップ数 |
| `fire: MaterialId` | 燃えている間の物質。通常は`FIRE`です |

燃えたピクセルは`fire`に置き換わります。燃え尽きた後に何になるかは、`fire`の`decay`で決まります。

### Decay

| フィールド | 説明 |
|---|---|
| `min_steps: u8`、`max_steps: u8` | 寿命の範囲(ステップ数) |
| `into: MaterialId` | 寿命が尽きたときに変わる物質 |
| `chance: f32` | `into`に変わる確率。外れた場合は消えます |

`Fire`に`decay`がないと、永久に燃え続けます。

### Reaction

| 項目 | 説明 |
|---|---|
| `new(chance)` | 1ステップ、隣のピクセル1つにつき反応する確率を指定して作ります |
| `neighbor_becomes(material)` | 隣のピクセルが変わる物質 |
| `self_becomes(material, chance)` | 反応した側が変わる物質と、反応が起きたときに変わる確率 |

- 公開フィールドは`chance`、`neighbor`、`this`です。
- 隣とは、上下左右の4ピクセルです。
- 反応は、`add_reaction`の第1引数の物質から見て行われます。逆の組み合わせは別の反応なので、片方だけ設定すれば十分です。
- 同じ組み合わせに再び設定すると、置き換わります。

## 破壊

### 爆発

`explode`は、円の中の物質を壊し、一部を周囲に飛ばします。

```rust,noplayground
use clione::prelude::*;
use clione_pxphysics::{Explosion, Materials, PixelWorld, standard::*};

let mut world = PixelWorld::new(64, 64, Materials::standard(), 1);
world.fill_rect(Vec2i::new(0, 30), Vec2i::new(63, 63), STONE);
world.explode(Explosion::new(Vec2i::new(32, 30), 8, 60.0).with_fire(FIRE));
assert_ne!(world.get(Vec2i::new(32, 32)), Some(STONE));
```

| `Explosion`の項目 | 説明 |
|---|---|
| `new(center, radius, power)` | 火を伴わない爆発を作ります |
| `with_fire(fire)` | 燃える物質に火をつけ、穴の一部に火を残すようにします |
| `with_throw_speed(speed)` | 飛ばす速さ(ピクセル/ステップ)。初期値は`1.5` |

公開フィールドは`center`、`radius`、`power`、`throw_speed`、`fire`です。

`power`は、中心で壊せる`hardness`の上限です。端に近づくほど弱くなり、端ではおよそ4分の1になります。石(20)を半径全体で壊すには、`80.0`程度が必要です。

- 粉と液体は、すべて飛ばされます。
- 固体は、`debris`があれば一部がその物質になって飛び、残りは消えます。
- 気体と火は変わりません。
- 爆発の後、支えを失った周囲の地形が自動で崩れます。

### 地形を崩す

`collapse_fragments(center, radius)`は、円に触れている固体のうち、宙に浮いている小さな塊を`debris`に変えます。`set`や`fill_circle`で地形を削った後に呼びます。

次の塊は崩れません。

- 512ピクセルより大きい
- ワールドの端か、`INDESTRUCTIBLE`の物質に触れている

塊の中でも、`debris`がない物質(標準では木、石炭、氷)はそのまま残ります。

### 粒子

`spawn_particle`は、放物線を描いて飛ぶ1ピクセルを放ちます。水しぶきなどに使えます。固体、粉、液体に当たると、その手前で通常の物質に戻ります。近くに空いた場所がなければ真上の空いた場所に移り、それもなければ消えます。

| `Particle`のフィールド | 説明 |
|---|---|
| `position: Vec2` | 位置(ピクセル) |
| `velocity: Vec2` | 速度(ピクセル/ステップ) |
| `material: MaterialId` | 物質 |

飛んでいる粒子は`particles() -> &[Particle]`で取得できます。`get`や`count`には含まれません。

## キャラクターと弾

### move_box

`move_box(position, size, delta, step_height) -> BoxMove`は、長方形のキャラクターを動かし、固体と粉で止めます。`position`は左上の位置です。横に動くときは、`step_height`ピクセルまでの段差を登ります。

| `BoxMove`のフィールド | 説明 |
|---|---|
| `position: Vec2` | 移動後の左上の位置 |
| `hit_x: bool` | 壁で止まったかどうか |
| `hit_y: bool` | 床または天井で止まったかどうか |

`move_box`はワールドを変更しません。結果の`position`を自分で保存してください。

```rust,noplayground
use clione::prelude::*;
use clione_pxphysics::{PixelPhysicsPlugin, PixelWorld};
# use clione_pxphysics::{Materials, standard::STONE};

const PLAYER_SIZE: Vec2 = Vec2::new(3.0, 5.0);

struct Player {
    position: Vec2,
    velocity: Vec2,
    on_ground: bool,
}

// PixelWorldと同じエンティティにPlayerを追加した場合の例です
fn move_player(ctx: &mut SystemContext) {
    let input = ctx.resource::<KeyboardInput>().unwrap();
    let mut players = ctx.query_mut::<(&PixelWorld, &mut Player)>();
    for (_, (world, player)) in players.iter_mut() {
        let right = f32::from(u8::from(input.pressed(Key::Char('d'))));
        let left = f32::from(u8::from(input.pressed(Key::Char('a'))));
        player.velocity.x = (right - left) * 0.9;
        player.velocity.y = (player.velocity.y + 0.09).min(3.0);
        if player.on_ground && input.pressed(Key::Char('w')) {
            player.velocity.y = -1.9;
        }

        let result = world.move_box(player.position, PLAYER_SIZE, player.velocity, 2);
        player.position = result.position;
        player.on_ground = result.hit_y && player.velocity.y > 0.0;
        if result.hit_y {
            player.velocity.y = 0.0;
        }
    }
}

# let mut app = App::new();
# app.add_plugins(clione::clione_core::CorePlugins)
#     .add_plugins(clione::DefaultRenderPlugin { output_frame_size: Size::new(8, 8) })
#     .add_plugins(InputPlugin);
app.add_plugins(PixelPhysicsPlugin)
    .add_systems(ScheduleStage::FixedUpdate, move_player);
# let mut world = PixelWorld::new(32, 32, Materials::standard(), 1);
# world.fill_rect(Vec2i::new(0, 20), Vec2i::new(31, 31), STONE);
# let entity = app.world_mut().spawn();
# app.world_mut().insert(entity, world);
# app.world_mut().insert(entity, Player { position: Vec2::new(4.0, 2.0), velocity: Vec2::ZERO, on_ground: false });
# app.update_with_delta(std::time::Duration::from_secs(2));
# let player = app.world().get::<Player>(entity).unwrap();
# assert!(player.on_ground);
# assert_eq!(player.position, Vec2::new(4.0, 15.0));
```

- 新しく入るピクセルだけを調べます。砂に埋まるなどして内側に固体があっても、そこから抜け出せます。
- 液体、気体、火では止まりません。水中の動きや溶岩のダメージは、`get`で調べて自分で処理してください。
- `is_box_blocked(position, size) -> bool`は、長方形が固体か粉に重なっているかどうかを返します。

### raycast

`raycast(from, to) -> Option<RayHit>`は、線分が最初に当たる固体か粉のピクセルを返します。弾や視線の判定に使います。ワールドの外は固体として扱われます。

| `RayHit`のフィールド | 説明 |
|---|---|
| `pixel: Vec2i` | 当たったピクセル |
| `before: Vec2i` | その直前のピクセル。始点が固体の中にある場合は`pixel`と同じ |
| `distance: f32` | 始点からの距離 |

```rust,noplayground
use clione::prelude::*;
use clione_pxphysics::{Materials, PixelWorld, standard::STONE};

let mut world = PixelWorld::new(40, 40, Materials::standard(), 1);
world.set(Vec2i::new(20, 10), STONE);

let hit = world
    .raycast(Vec2::new(5.5, 10.5), Vec2::new(30.5, 10.5))
    .unwrap();
assert_eq!(hit.pixel, Vec2i::new(20, 10));
assert_eq!(hit.before, Vec2i::new(19, 10));
```

## キャラクターを描く

1セルには2色しか使えないため、キャラクターやエフェクトは地形と**同じ`PixelCanvas`**に描きます。`PixelDrawSet`より後、`RenderSpritesSet`より前に実行されるセットを作ってください。

```rust,noplayground
use clione::prelude::*;
use clione_pxphysics::{PixelDrawSet, PixelPhysicsPlugin, PixelView};
# use clione_pxphysics::{Materials, PixelWorld};

struct Player {
    position: Vec2,
}

struct DrawActorsSet;
impl SystemSet for DrawActorsSet {}

fn draw_player(ctx: &mut SystemContext) {
    let mut players = ctx.query_mut::<(&Player, &PixelView, &mut PixelCanvas)>();
    for (_, (player, view, canvas)) in players.iter_mut() {
        let position = Vec2i::new(
            player.position.x.round() as i32,
            player.position.y.round() as i32,
        );
        // ワールドの位置からキャンバスの位置に変換します
        canvas.fill_rect(position - view.0, Size::new(3, 5), Color::rgb(255, 230, 120));
    }
}

let mut app = App::new();
# app.add_plugins(clione::DefaultRenderPlugin { output_frame_size: Size::new(8, 8) });
app.add_plugins(PixelPhysicsPlugin);
app.add_set_dependency(PixelDrawSet, DrawActorsSet).unwrap();
app.add_set_dependency(DrawActorsSet, RenderSpritesSet).unwrap();
app.add_systems_in_set(ScheduleStage::RenderPrepare, DrawActorsSet, draw_player)
    .unwrap();
# let entity = app.world_mut().spawn();
# app.world_mut().insert(entity, PixelWorld::new(20, 20, Materials::standard(), 1));
# app.world_mut().insert(entity, PixelView(Vec2i::new(2, 2)));
# app.world_mut().insert(entity, PixelCanvas::new(Size::new(8, 16)));
# app.world_mut().insert(entity, Player { position: Vec2::new(4.0, 4.0) });
# app.update();
# let canvas = app.world().get::<PixelCanvas>(entity).unwrap();
# assert_eq!(canvas.get(Vec2i::new(2, 2)), Some(Color::rgb(255, 230, 120)));
# assert_eq!(canvas.get(Vec2i::new(1, 2)), Some(Color::Transparent));
```

文字のUIは、別のエンティティの`TextSprite`で表示できます。`priority`をキャンバスより大きくしてください。

### マウスの位置をワールドの位置に変換する

キャンバスが画面の左上にある場合は、次のように変換します。

```rust,noplayground
# use clione::prelude::*;
# use clione_pxphysics::PixelView;
fn pixel_under_mouse(mouse: &MouseInput, view: PixelView) -> Option<Vec2i> {
    // 1セルは縦に2ピクセルです
    mouse
        .position()
        .map(|cell| view.0 + Vec2i::new(cell.x, cell.y * 2))
}
```

## パフォーマンス

- 最近変わったピクセルとその周囲だけを計算します。静止した物質にはほとんどコストがかかりません。
- 火と、時間で変化する気体は、消えるまで計算され続けます。
- `count`はワールド全体を、`draw`はキャンバス全体を調べます。
- `cargo run --release`で実行するか、このページの冒頭の`profile`設定を使ってください。

Clioneのリポジトリにある`sandbox_pxphysics`は、マウスで物質を描いて試せるデモです。

```sh
cargo run --release -p sandbox_pxphysics
```
