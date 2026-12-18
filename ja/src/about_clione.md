# Clione

ESC(Entity Component System)アーキテクチャを使ったCLIゲーム用のゲームエンジンです。Rust言語のライブラリとしてcrates.ioに公開しています[https://crates.io/crates/clione](https://crates.io/crates/clione)。

## 名前の由来

CLI + oneでClione(クリオネ)です。貝殻を持たない貝ということで、軽量でシンプルなゲームエンジンを目指していることも表しています。

## 特徴

- データ指向設計
- モジュラー設計
- 超軽量
- 文字ベースの描画
- クロスプラットフォームサポート
- フリーでオープンソース

### データ指向設計

ECSアーキテクチャを採用しています。

- 高速な処理が可能: CPUキャッシュの効率的な利用が可能, 並列処理が容易, オーバーヘッドが少ない
- 疎結合: コンポーネントはデータのみを保持し、システムはコンポーネントのデータを処理するだけで、コンポーネントとシステムは疎結合であるため、柔軟な設計が可能

```rust
struct Player;

fn system(ctx: &mut SystemContext) {
    let player_query = ctx.query::<&Player>();
    for (entity, player) in player_query.iter() {
    }
}
```

### モジュラー設計

- 必要な機能だけを選択して使える: 依存関係が少なく、必要な機能だけを選択して使えるため、軽量で柔軟な設計が可能
- 拡張性が高い: 新しい機能を追加するのが容易で、既存の機能に影響を与えずに拡張可能

```rust
struct MyPlugin;

impl Plugin for MyPlugin {
    fn build(&self, app: &mut App) {
        app.add_systems(ScheduleStage::Update,my_system);
    }
}

fn main() {
    let mut app = App::new();
    app.add_plugins(MyPlugin);
}
```

### 文字ベースの描画

- Sprite描画: AAのスプライトをTransformに基づいて描画することが可能。異なるレイヤー,優先度を指定して描画することが可能
- Camera: カメラの位置に基づいて描画することが可能。カメラの位置を変更することで、描画される範囲を変更することが可能。複数のカメラを使って、異なる視点から描画することが可能
- カラー描画: 文字色, 背景色を指定して描画することが可能。ANSIエスケープシーケンスを使って描画するため、クロスプラットフォームで動作する
- 最適化された描画:
  - 差分描画で前のフレームとの差分だけを描画することで、描画のオーバーヘッドを減らすことが可能
  - ANSIエスケープシーケンスが入る量が最小になるように描画することで、描画のオーバーヘッドを減らすことが可能
- カスタマイズ可能: デフォルトの描画を利用せずに、独自の描画を実装することが可能。描画のカスタマイズが可能

![描画の例](https://raw.githubusercontent.com/kazanefu/clione/main/docs/images/rendering_image.png)

### クロスプラットフォームサポート

- Windows, Linux(Androidを含む)で動作することを確認済み, macOSでも動作するはず(未検証)
