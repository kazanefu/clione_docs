# セットアップ

## 開発環境の準備

ClioneはRustのライブラリとして提供されているため、 Rustの開発環境が必要です。

### Rustが最新バージョンであることを確認してください

ClioneはRustの最新バージョンで動作することを想定しています。Rustのバージョンが古い場合は、 `rustup update`コマンドを使って最新バージョンに更新してください。

もし、まだRustをインストールしていない場合は[Rust公式サイト](https://rust-lang.org/learn/get-started/)の手順に従ってインストールしてください。

これにより`rustc`コンパイラと`cargo`ビルドツールがインストールされ、パスが通った状態になります。

### Rustを学習するための資料

本資料はClioneの使い方を説明することを目的としているため、Rustの基本的な使い方については説明しません。Rustの基本的な使い方については、以下の資料を参考にしてください。

- [The Rust Programming Language](https://doc.rust-lang.org/book/)
- [The Rust Programming Language (日本語版)](https://doc.rust-jp.rs/book-ja/)

## 新しいClioneプロジェクトを作る

Clioneプロジェクトを作る準備ができました。ClioneはただのRustのライブラリであるため、Clioneを既存のプロジェクトに追加することもできますが、ここでは新しいプロジェクトを作る方法について説明します。

### 新しいRustの実行可能プロジェクトを作る

まず新しいプロジェクトを作りたいディレクトリに移動して、以下のコマンドを実行してRustの実行可能プロジェクトを作成してください。

```bash
cargo new my_clione_game
cd my_clione_game
```

今`cargo run`コマンドで作ったプロジェクトをビルドして実行すると、`Hello, World!`がターミナル上に表示されます。`my_clione_game`ディレクトリをコードエディタで開いて、その中にあるファイルを確認してみてください。

`main.rs`はプログラムのエントリーポイントです:
```rust
fn main() {
    println!("Hello, World!");
}
```
`Cargo.toml`はプロジェクトの設定ファイルです。プロジェクトの名前や依存関係やビルド設定などのメタデータが書かれています。
```toml
[package]
name = "my_clione_game"
version = "0.1.0"
edition = "2024"

[dependencies]
```

### Clioneをプロジェクトに追加する

Clioneはcrates.io(Rustの公式パッケージリポジトリ)のライブラリとして公開されています[https://crates.io/crates/clione](https://crates.io/crates/clione)。

最も簡単なClioneをプロジェクトに追加する方法は`cargo add`を使うことです。
```bash
cargo add clione
```

`Cargo.toml`に手動で依存関係を追加することもできます。
```toml
[dependencies]
clione = "0.1"
```
