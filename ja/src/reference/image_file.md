# 画像ファイル

`clione_image`は、[`ImageSource`](./render.md#imagesource)をファイルに保存、または読み込みます。色、透明なセル、アトラスもそのまま保存されます。

| 形式 | 拡張子 | 特徴 |
|---|---|---|
| RON | `.climage` | 読み書きしやすいテキスト。差分の確認にも向いています |
| バイナリ | `.bclimg` | 同じセルの連続をまとめた、小さいファイル |

どちらの形式も[AAエディタ](./aa_editor.md)で編集できます。関数は拡張子を確認しないため、形式に合った関数を選んでください。

## 関数

| 処理 | RON | バイナリ |
|---|---|---|
| ファイルに保存 | `save_ron(path, &source)` | `save_binary(path, &source)` |
| ファイルから読み込み | `load_ron(path)` | `load_binary(path)` |
| メモリ上で変換 | `to_ron(&source)` | `to_binary(&source)` |
| メモリ上で復元 | `from_ron(&str)` | `from_binary(&[u8])` |

RONの関数は`clione`から、バイナリの関数は`clione::clione_image`からインポートします。

```rust,noplayground,no_run
use clione::{ImageSourceFileError, load_ron, prelude::*, save_ron};

fn main() -> Result<(), ImageSourceFileError> {
    let source = ImageSource::Single(Image::from_raw_text("Hi!"));
    save_ron("title.climage", &source)?;
    let _loaded = load_ron("title.climage")?;
    Ok(())
}
```

- 保存先のファイルがあれば上書きします。ディレクトリは作成しません。
- 相対パスは、実行時のカレントディレクトリが基準です。
- 読み込み時に、セルの数と画像の大きさが一致するかは**確認しません**。

### 実行ファイルに埋め込む

`include_str!`や`include_bytes!`を使うと、画像ファイルを配布する必要がなくなります。

```rust,ignore
let ship = clione::from_ron(include_str!("../assets/ship.climage")).unwrap();
let boss = clione::clione_image::from_binary(include_bytes!("../assets/boss.bclimg")).unwrap();
```

## エラー

ファイルを扱う関数は`ImageSourceFileError`を返します。

| バリアント | 意味 |
|---|---|
| `Io(io::Error)` | 読み書きに失敗した |
| `Serialize(ron::Error)` | RONへの変換に失敗した |
| `Deserialize(SpannedError)` | RONの内容が不正。位置の情報を含みます |
| `BinarySerialize(ImageSourceBinaryError)` | バイナリへの変換に失敗した |
| `BinaryDeserialize(ImageSourceBinaryError)` | バイナリの内容が不正 |

`ImageSourceBinaryError`のバリアントは次のとおりです。

| バリアント | 意味 |
|---|---|
| `InvalidMagic` | Clioneの画像ではない |
| `UnsupportedVersion(u8)` | 対応していないバージョン |
| `InvalidSourceKind(u8)` | 画像の種類が不正 |
| `InvalidColorTag(u8)` | 色の種類が不正 |
| `InvalidGlyph(u32)` | 文字コードが不正 |
| `InvalidRunLength` | 繰り返しの回数がゼロ、または多すぎる |
| `CountOverflow` | 数がこの環境で扱える範囲を超えている |
| `UnexpectedEnd` | データが途中で終わっている |
| `TrailingData` | 余分なデータがある |
| `AllocationFailed` | メモリを確保できない |

## RON形式

`Single`または`Atlas`で始まります。`Atlas`には`index`フィールドが加わります。

```text
Single((
    size: (
        width: 2,
        height: 1,
    ),
    cells: [
        (
            glyph: Some('A'),
            foreground: Indexed(2),
            background: Transparent,
        ),
        (
            glyph: None,
            foreground: Transparent,
            background: Rgb(
                r: 0,
                g: 255,
                b: 255,
            ),
        ),
    ],
))
```

`cells`は、左上から行ごとに並べます。色は`Default`、`Indexed(番号)`、`Rgb(r: 赤, g: 緑, b: 青)`、`Transparent`のいずれかです。

全角文字は2セル分の幅で表示されます。右隣のセルの`glyph`は`None`にしてください。[文字の幅](./frame.md#文字の幅)を参照してください。

## バイナリ形式

整数はすべてリトルエンディアンです。ヘッダーの後に、同じセルの連続(ラン)が並びます。

| ヘッダー | 型 |
|---|---|
| 識別子 `CLIONIMG` | 8バイト |
| バージョン(現在は`1`) | `u8` |
| 種類。`0`は1枚の画像、`1`はアトラス | `u8` |
| 幅、高さ | `u16`、`u16` |
| セルの総数 | `u64` |
| 現在の画像の番号(アトラスのみ) | `u64` |

| ラン | 型 |
|---|---|
| 繰り返しの回数 | `u64` |
| 文字のUnicodeスカラー値。文字なしは`u32::MAX` | `u32` |
| 文字色 | 色 |
| 背景色 | 色 |

| 色 | バイト列 |
|---|---|
| `Default` | `0` |
| `Indexed` | `1`、番号 |
| `Rgb` | `2`、赤、緑、青 |
| `Transparent` | `3` |
