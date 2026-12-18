# 導入

## Clioneをインストール

Clioneはcrates.ioのライブラリとして公開されています[https://crates.io/crates/clione](https://crates.io/crates/clione)。

`cargo init`か`cargo new my_project`で新しいRustプロジェクトを作成した後, プロジェクトに最も簡単なClioneを追加する方法は`cargo add`を使うことです。
```
cargo add clione
```
他の方法として, 自分で`Cargo.toml`に依存関係を追加することもできます。
```toml
[dependencies]
clione = "0.1"
```


