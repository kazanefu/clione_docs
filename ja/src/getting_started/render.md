# 描画

先ほど`DefaultPlugin`を追加したことで表示されるようになった真っ暗な画面にPositionの座標にNameの文字列を描画するようにしてみます。

DefaultPluginを使った描画には以下のものが必要です:
- `Camera`コンポーネントと`Transform`コンポーネントを持つエンティティ
- `Sprite`コンポーネント(正確には`RenderableSprite`トレイトを実装したコンポーネント)と`Transform`コンポーネントを持つエンティティ

`spawn_entityes`システムを次のように変更して、カメラをスポーンし、`entity1`と`entity2`に`TextSprite`コンポーネント(1行の文字列を描画することに特化したSprite)と`Transform`コンポーネントを追加します。

```rust
fn spawn_entities(ctx: &mut SystemContext) {
    let commands = ctx.commands();
    let output_frame = ctx
        .resource::<OutputFrame>()
        .expect("OutputFrame resource is not found");

    let camera_entity = ctx.spawn();
    commands.insert(
        camera_entity,
        Camera {
            target_rect: Rect {
                min: Vec2i { x: 0, y: 0 },
                size: output_frame.frame.size(),
            },
            ..Default::default()
        },
    );
    commands.insert(camera_entity, Transform::IDENTITY);

    let entity1 = ctx.spawn();
    commands.insert(entity1, Position { x: 0.0, y: 0.0 });
    commands.insert(entity1, Velocity { x: 1.0, y: 0.5 });
    commands.insert(entity1, Name("Kazane".to_string()));
    commands.insert(entity1, Transform::IDENTITY);
    let mut text_sprite = TextSprite::new("Kazane");
    text_sprite.update_cells_cache();
    commands.insert(entity1, text_sprite);

    let entity2 = ctx.spawn();
    commands.insert(entity2, Position { x: 80.0, y: 40.0 });
    commands.insert(entity2, Velocity { x: -0.5, y: -1.0 });
    commands.insert(entity2, Name("Fu".to_string()));
    commands.insert(entity2, Transform::IDENTITY);
    let mut text_sprite = TextSprite::new("Fu");
    text_sprite.update_cells_cache();
    commands.insert(entity2, text_sprite);
}
```
また、`movement`システムを次のように変更して、Positionの座標に基づいてTransformの位置を更新するようにします。

```rust
fn movement(ctx: &mut SystemContext) {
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
これで、`cargo run`で実行すると、ターミナルに"Kazane"と"Fu"の文字列が描画され、座標に応じて移動するようになります。
