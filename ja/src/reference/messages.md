# メッセージ

メッセージは、システム間でデータを受け渡すためのキューです。`Send + Sync + 'static`を満たす型なら何でも送れます。

```rust,noplayground
use clione::prelude::*;

struct Damage(u32);
struct Health(u32);

fn attack(ctx: &mut SystemContext) {
    ctx.message_writer::<Damage>().write(Damage(3));
}

fn apply_damage(ctx: &mut SystemContext) {
    let mut reader = ctx.message_reader::<Damage>().unwrap();
    let health = ctx.resource_mut::<Health>().unwrap();
    for damage in reader.read() {
        health.0 = health.0.saturating_sub(damage.0);
    }
}

let mut app = App::new();
app.add_message::<Damage>()
    .insert_resource(Health(10))
    .add_systems(ScheduleStage::Update, attack)
    .add_systems(ScheduleStage::Update, apply_damage);
app.update();
assert_eq!(app.world().resource::<Health>().unwrap().0, 7);
```

## 登録

`App::add_message::<T>()`で型を登録します。`message_writer`や`World::send_message`を使ったときにも自動で登録されますが、それより前に`message_reader`を呼ぶと`None`になります。最初に登録しておくことをおすすめします。

## 保持期間

メッセージは、**書き込まれた次のtickの終わりまで**保持されます。このため、読むシステムが書くシステムより先に実行される場合でも、次のtickで受け取れます。2 tick以上読まなかったメッセージは失われます。

## MessageReader

`SystemContext::message_reader::<T>()`で取得します。

| メソッド | 説明 |
|---|---|
| `read()` | このシステムがまだ読んでいないメッセージを、古い順に返します |

- 既読位置は、システムとメッセージの型ごとに保存されます。複数のシステムが、それぞれ同じメッセージを1回ずつ読めます。
- `read()`を呼んだ時点で、すべて既読になります。イテレータを途中で破棄しても、残りは次回に返されません。

## MessageWriter

`SystemContext::message_writer::<T>()`で取得します。

| メソッド | 説明 |
|---|---|
| `write(message)` | メッセージを1つ書き込みます |

同じシステムの中で、同じ型の`message_reader`と`message_writer`を両方使うことはできません。

## Worldから使う

| メソッド | 説明 |
|---|---|
| `add_messages::<T>()` | 型を登録します |
| `send_message(message)` | メッセージを送ります。未登録なら登録します |
| `messages::<T>() -> Option<&Messages<T>>` | キューを参照します |
| `messages_mut::<T>() -> Option<&mut Messages<T>>` | キューを可変参照します |
| `update_messages()` | 全キューを次のtickに進めます。`App`が毎tick呼びます |

## Messages

キューそのものです。内部では`Messages<T>`型のリソースとして保存されています。

| メソッド | 説明 |
|---|---|
| `write(message)` | メッセージを追加します |
| `iter()` | 保持中のメッセージをすべて、古い順に返します。既読位置には影響しません |
| `iter_from_range(start, end)` | これまでに書き込まれた通し番号の範囲で返します |
| `drain()` | 保持中のメッセージをすべて取り出します。ほかのシステムからは読めなくなります |
| `clear()` | 保持中のメッセージをすべて破棄します |
| `update()` | キューを次のtickに進めます |

## OnMessage

`OnMessage::<T>::new()`に登録したシステムは、`T`のメッセージが保持されているtickの最後に実行されます。

```rust,noplayground
# use clione::prelude::*;
struct Explosion;

fn on_explosion(ctx: &mut SystemContext) {
    let Some(mut reader) = ctx.message_reader::<Explosion>() else {
        return;
    };
    for _explosion in reader.read() {
        // 1つのメッセージにつき1回だけ処理されます
    }
}

# let mut app = App::new();
app.add_systems(OnMessage::<Explosion>::new(), on_explosion);
# app.update();
```

メッセージは次のtickの終わりまで保持されるため、**1つのメッセージに対してシステムが2回実行されます**。上の例のように`message_reader`で読み取れば、重複して処理することはありません。

## 組み込みメッセージ

| メッセージ | 送信元 | 説明 |
|---|---|---|
| [`InputEvent`](./input.md#inputevent) | `TerminalInputPlugin` | キー、テキスト、マウス、リサイズ、フォーカス、終了要求 |
| [`CollisionEvent`](./collision.md#collisionevent) | `CollisionPlugin` | 衝突の開始、継続、終了 |
| [`CollisionError`](./collision.md#collisionerror) | `CollisionPlugin` | 不正なコライダー |
| [`PlaySound`](./audio.md#playsound) | ゲーム側が送信 | 効果音の再生要求 |
| [`AudioFinished`](./audio.md#audiofinished) | `AudioPlugin` | 再生の完了 |

## 旧名称

次の名前は、互換性のために残されています。

| 旧名称 | 現在の名称 |
|---|---|
| `Events<T>` | `Messages<T>` |
| `Messages::send` | `Messages::write` |
| `OnEvent<T>` | `OnMessage<T>` |
| `World::add_events` | `World::add_messages` |
| `World::add_event`、`World::send_event` | `World::send_message` |
| `World::events`、`World::events_mut` | `World::messages`、`World::messages_mut` |
