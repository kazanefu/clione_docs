# 音声

音声は`clione_audio`クレートが担当します。`clione`には含まれないため、依存関係とプラグインの両方を追加します。

```toml
[dependencies]
clione = "0.3"
clione_audio = "0.3"
```

対応形式は、WAV、Ogg Vorbis、FLAC、MP3です。

```rust,noplayground,no_run
use clione::prelude::*;
use clione_audio::{AudioPlayer, AudioPlugin, AudioSource, PlaySound};

fn main() {
    let mut app = App::new();
    app.add_plugins(DefaultPlugin {
        output_frame_size: Size::new(80, 24),
    })
    .add_plugins(AudioPlugin)
    .add_systems(ScheduleStage::Startup, setup)
    .add_systems(ScheduleStage::Update, shoot);
    app.run();
}

fn setup(ctx: &mut SystemContext) {
    let assets = ctx
        .resource_mut::<Assets<&'static str, AudioSource>>()
        .unwrap();
    assets.insert("music", AudioSource::load("music.ogg").unwrap());
    assets.insert("laser", AudioSource::load("laser.wav").unwrap());

    let music = assets.get(&"music").unwrap();
    let entity = ctx.spawn();
    ctx.commands().insert(
        entity,
        AudioPlayer::new(music).with_looped(true).with_volume(0.5),
    );
}

fn shoot(ctx: &mut SystemContext) {
    let input = ctx.resource::<KeyboardInput>().unwrap();
    if input.just_pressed(Key::Char(' ')) {
        let assets = ctx
            .resource::<Assets<&'static str, AudioSource>>()
            .unwrap();
        let laser = assets.get(&"laser").unwrap();
        ctx.message_writer::<PlaySound>().write(PlaySound::new(laser));
    }
}
```

## 再生方法の選び方

| 方法 | 用途 |
|---|---|
| `AudioPlayer`コンポーネント | BGMなど、再生中に音量の変更や停止をしたい音 |
| `PlaySound`メッセージ | 短い効果音。重ねて再生でき、途中では止められません |

どちらも`PostUpdate`の`AudioSet`で処理されます。

## AudioSource

音声データです。クローンしてもデータは共有されます。

| メソッド | 説明 |
|---|---|
| `load(path) -> Result<Self, AudioError>` | ファイルを読み込みます |
| `from_bytes(bytes) -> Result<Self, AudioError>` | メモリ上のファイルから作ります。`&include_bytes!(...)[..]`も渡せます |
| `from_samples(channels, sample_rate, samples) -> Result<Self, AudioError>` | `-1.0..=1.0`のサンプルから作ります。複数チャンネルのサンプルは交互に並べます |
| `channels() -> u16`、`sample_rate() -> u32` | チャンネル数、サンプリング周波数 |

```rust,noplayground
use clione_audio::AudioSource;

// 440Hzのサイン波を0.1秒
let samples: Vec<f32> = (0..4_410)
    .map(|i| (i as f32 / 44_100.0 * 440.0 * std::f32::consts::TAU).sin() * 0.2)
    .collect();
let beep = AudioSource::from_samples(1, 44_100, samples).unwrap();
assert_eq!(beep.channels(), 1);
```

| `AudioError` | 意味 |
|---|---|
| `Io(io::Error)` | ファイルを読み込めない |
| `Decode(String)` | 対応していない形式、または壊れたデータ |
| `InvalidSamples` | チャンネル数かサンプリング周波数がゼロ、またはサンプル数がチャンネル数の倍数でない |

## AudioPlayer

コンポーネントを追加すると再生が始まり、取り外すかエンティティを削除すると止まります。フィールドの変更は、再生中の音に反映されます。

| フィールド | 型 | 初期値 | 説明 |
|---|---|---|---|
| `source` | `Handle<AudioSource>` | - | 再生する音。置き換えると、新しい音を最初から再生します |
| `volume` | `f32` | `1.0` | 音量 |
| `speed` | `f32` | `1.0` | 再生速度。音の高さも変わります。`0.05`〜`16.0`に制限されます |
| `looped` | `bool` | `false` | 繰り返すかどうか |
| `paused` | `bool` | `false` | 一時停止するかどうか |
| `on_finish` | `FinishAction` | `Keep` | 最後まで再生したときの動作 |

`AudioPlayer::new(source)`で作ります。`source`以外の各フィールドには、対応する`with_volume`などのメソッドがあります。`restart()`を呼ぶと、最初から再生し直します。

| `FinishAction` | 動作 |
|---|---|
| `Keep` | コンポーネントを残します。`restart()`で再び再生できます |
| `Remove` | `AudioPlayer`を取り外します |
| `Despawn` | エンティティを削除します |

## PlaySound

フィールドは`source`、`volume`、`speed`です。`PlaySound::new(source)`で作り、`with_volume`と`with_speed`で設定します。

## AudioFinished

`AudioPlayer`が最後まで再生されると送られるメッセージです。フィールドは`entity`です。

- 繰り返し再生の場合、途中で止めた場合、`PlaySound`の場合は送られません。
- `FinishAction::Despawn`では、受け取った時点でエンティティがすでに削除されていることがあります。

## AudioSettings

すべての音に適用される設定のリソースです。

| フィールド | 型 | 既定値 | 説明 |
|---|---|---|---|
| `master_volume` | `f32` | `1.0` | 各音の音量に掛けられます |
| `muted` | `bool` | `false` | 消音するかどうか。再生は進み続けます |

## AudioOutput

出力デバイスと再生中の音を管理するリソースです。

| メソッド | 説明 |
|---|---|
| `open_default()` | 既定のデバイスを開きます。`AudioPlugin`が自動で呼びます |
| `silent()` | デバイスを使わない無音の出力を作ります |
| `is_silent() -> bool` | 無音の出力かどうか |
| `last_error() -> Option<String>` | デバイスの最後のエラー |
| `is_playing(entity) -> bool` | エンティティの`AudioPlayer`が再生中かどうか |
| `active_sounds() -> usize` | 終わっていない音の数。一時停止中の音も含みます |

デバイスを開けなかった場合は、自動的に無音の出力になります。その場合も再生は進み、`AudioFinished`も送られます。デバイスを開くのは起動時だけで、途中で切断されても開き直しません。

`AudioPlugin`は、すでに登録されている`AudioOutput`、`AudioSettings`、`Assets`を上書きしません。テストでは、先に無音の出力を登録します。

```rust,noplayground
use clione::prelude::*;
use clione_audio::*;
use std::time::Duration;

let mut app = App::new();
app.insert_resource(AudioOutput::silent())
    .add_plugins(AudioPlugin);

let source = AudioSource::from_samples(1, 1_000, vec![0.0; 100]).unwrap(); // 0.1秒
let mut assets = Assets::new();
assets.insert("beep", source);
let entity = app.world_mut().spawn();
app.world_mut().insert(
    entity,
    AudioPlayer::new(assets.get(&"beep").unwrap()).with_on_finish(FinishAction::Despawn),
);

for _ in 0..5 {
    app.update_with_delta(Duration::from_millis(100));
}
assert!(!app.world().is_alive(entity));
```
