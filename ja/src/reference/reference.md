# リファレンス

Clione **0.3.0** の公開APIと、その正確な挙動をまとめたリファレンスです。初めてClioneに触れる場合は、先に[始めよう](../getting_started/getting_started.md)を読むことをおすすめします。0.2から更新する場合は、[0.2からの移行](./migration.md)も参照してください。

## 目次

| ページ | 内容 |
|---|---|
| [Appとプラグイン](./app.md) | `App`、1 tickの流れ、`AppExit`、`Plugin`、`DefaultPlugin` |
| [システムとスケジュール](./schedule.md) | システムの種類、`ScheduleStage`、実行順序、`SystemSet` |
| [World、エンティティ、コンポーネント](./world.md) | `World`、`Entity`、`Commands`、変更検知 |
| [クエリ](./query.md) | `Query`、`QueryMut`、フィルタ |
| [SystemContext](./system_context.md) | システムからのデータアクセスと競合のルール |
| [リソースとアセット](./resources.md) | リソース、組み込みリソース一覧、`Assets`、`Handle` |
| [メッセージ](./messages.md) | `Messages`、`MessageReader`、`MessageWriter`、`OnMessage` |
| [ステート](./state.md) | `State`、`OnEnter`、`OnExit` |
| [時間](./time.md) | `Time`、`VirtualTime`、`FixedTime`、`FrameRateLimit` |
| [数学](./math.md) | `Vec2`、`Vec2i`、`Mat2`、`Affine2`、スカラー関数 |
| [Transformと階層](./transform.md) | `Transform`、`GlobalTransform`、`Parent`、`Children` |
| [セルとフレーム](./frame.md) | `Size`、`Rect`、`Color`、`Cell`、`Frame`、`OutputFrame`、文字の幅 |
| [カメラとスプライト](./render.md) | `Camera`、`Sprite`、`TextSprite`、`CellsSprite`、`PixelCanvas`、`Image` |
| [入力](./input.md) | `KeyboardInput`、`MouseInput`、`TextInput`、`Key`、`KeyCode` |
| [ターミナル](./terminal.md) | `TerminalOutput`、`TerminalRenderer`、`TerminalInput`、画面の大きさ、終了時の復元 |
| [衝突判定](./collision.md) | `Collider`、`CollisionEvent`、`CollisionFilter` |
| [画像ファイル](./image_file.md) | `.climage`、`.bclimg`の読み書きと形式 |
| [音声](./audio.md) | `clione_audio`クレート |
| [ピクセル物理](./pxphysics.md) | `clione_pxphysics`クレート。砂、液体、火、爆発 |
| [AAエディタ](./aa_editor.md) | `clione-aa-editor`コマンド |
| [よくある落とし穴](./pitfalls.md) | 症状から原因を探すための一覧 |
| [0.2からの移行](./migration.md) | 0.3.0の新機能と、書き換えが必要な変更 |

## 動作要件

- Rust 1.88以降(edition 2024)
- 対応環境はWindows、Linux、macOS、Android(Linux環境)
- Linuxで`clione_audio`をビルドする場合は、ALSAの開発用ファイル(DebianやUbuntuでは`libasound2-dev`)

```toml
[dependencies]
clione = "0.3"
# 音声を使う場合だけ追加します
clione_audio = "0.3"
# ピクセル物理を使う場合だけ追加します
clione_pxphysics = "0.3"
```

## クレート構成

| クレート | 役割 | `clione`に含まれるか |
|---|---|---|
| `clione` | エンジン全体をまとめたクレート | - |
| `clione_core` | App、ECS、スケジュール、時間、数学、Transform。外部依存なし | 含まれる |
| `clione_input` | キーボード、マウス、テキスト入力の状態 | 含まれる |
| `clione_render` | カメラ、スプライト、画像 | 含まれる |
| `clione_terminal` | ターミナルの入出力 | 含まれる |
| `clione_collision` | 衝突判定 | 含まれる |
| `clione_image` | 画像の読み書き | 含まれる |
| `clione_audio` | 音声の再生 | **含まれない** |
| `clione_pxphysics` | 砂や液体などのピクセル物理 | **含まれない** |
| `clione_aa_editor` | 画像ファイルのエディタ(コマンド) | 含まれない |

`clione`に含まれるクレートは、`clione::clione_core`のように`clione`経由で参照できます。依存関係に個別に追加する必要はありません。

### フィーチャ

| `clione`のフィーチャ | 既定 | 効果 |
|---|---|---|
| `parallel` | 無効 | 衝突判定の詳細なチェックを複数スレッドで行います。[衝突判定](./collision.md#並列化)を参照してください |

## インポート

通常は`prelude`をインポートします。

```rust,noplayground
use clione::prelude::*;
```

次の項目は`prelude`に**含まれません**。必要に応じて個別にインポートしてください。

| 項目 | インポート元 |
|---|---|
| `Camera`、`RenderableSprite`、`render_sprite`、`clear_output_frame` | `clione::clione_render` |
| 衝突判定のすべての型 | `clione::clione_collision` |
| `Parent`、`Children`、`CorePlugins`、`TransformPlugin` | `clione::clione_core` |
| `PI`、`TAU`、`lerp`、`clamp`、`remap`、`sin_cos`など | `clione::clione_core` |
| `terminal_size`、`char_width`、`text_width` | `clione` |
| `TerminalInputSetupSet` | `clione::clione_terminal` |
| `save_binary`、`load_binary`、`to_binary`、`from_binary`、`ImageSourceBinaryError` | `clione::clione_image` |
| `save_ron`、`load_ron`、`to_ron`、`from_ron` | `clione` |
| `DefaultRenderPlugin`、`KeyIdentifier`、`ScheduleTarget` | `clione` |

## 座標と単位の約束

- ワールドの1単位は、ターミナルの1セルです。
- X軸は右向き、**Y軸は下向き**です。
- 角度の単位はラジアンです。正の角度はX軸からY軸の方向、つまり画面上で**時計回り**に回転します。
- 全角文字や多くの絵文字は2セル、それ以外の文字は1セルを占めます。[文字の幅](./frame.md#文字の幅)を参照してください。
- [`PixelCanvas`](./render.md#pixelcanvas)と[ピクセル物理](./pxphysics.md)では、ピクセルを単位にします。1セルは縦に並んだ2ピクセルです。

## このリファレンスのサンプルコード

`app`を使う短いサンプルでは、`use clione::prelude::*;`や`let mut app = App::new();`を省略していることがあります。コードブロックの右上にある目のアイコンを押すと、省略した行を表示できます。
