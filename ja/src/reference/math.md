# 数学

すべて`clione_core`の型です。`Vec2`、`Vec2i`、`Mat2`、`Affine2`は`prelude`に含まれます。定数とスカラー関数は`clione::clione_core`からインポートします。

## Vec2

`f32`の2次元ベクトルです。公開フィールドは`x`と`y`です。

| 定数 | 値 |
|---|---|
| `ZERO` | `(0, 0)` |
| `ONE` | `(1, 1)` |
| `X` | `(1, 0)`(右) |
| `Y` | `(0, 1)`(**下**) |

| メソッド | 説明 |
|---|---|
| `new(x, y)` | ベクトルを作ります |
| `splat(value)` | 両方の成分が同じベクトルを作ります |
| `length()`、`length_squared()` | 長さ、長さの2乗 |
| `distance(rhs)`、`distance_squared(rhs)` | 距離、距離の2乗 |
| `dot(rhs)` | 内積 |
| `cross(rhs)` | 外積(スカラー)。`rhs`が時計回りの側にあると正になります |
| `normalize()` | 長さを1にします。長さがゼロ、または有限でなければ`ZERO`を返します |
| `normalize_or_zero()` | `normalize`の別名 |
| `perpendicular()` | 画面上で時計回りに90度回転します |
| `lerp(rhs, t)` | 線形補間。`t`は制限されません |
| `abs()` | 各成分の絶対値 |
| `min(rhs)`、`max(rhs)` | 成分ごとの最小、最大 |
| `clamp(min, max)` | 成分ごとに範囲内に収めます |
| `component_mul(rhs)`、`component_div(rhs)` | 成分ごとの乗算、除算 |
| `is_finite()` | 両方の成分が有限かどうか |

演算子は`+`、`-`、`+=`、`-=`、単項の`-`、`f32`との`*`、`/`、`*=`、`/=`が使えます。`f32 * Vec2`とも書けます。ベクトル同士の`*`はありません。

```rust,noplayground
use clione::prelude::*;

let direction = Vec2::new(3.0, 4.0);
assert_eq!(direction.length(), 5.0);

let velocity = direction.normalize() * 10.0;
assert!((velocity.length() - 10.0).abs() < 0.001);
assert_eq!(Vec2::ZERO.normalize(), Vec2::ZERO);
```

## Vec2i

`i32`の2次元ベクトルで、セルの位置を表します。公開フィールドは`x`と`y`です。`Eq`と`Hash`を実装しているため、`HashMap`のキーに使えます。

`new(x, y)`で作ります。演算子は`+`、`-`、`+=`、`-=`、単項の`-`、`i32`との`*`、`/`、`*=`、`/=`です。

### 変換

| 変換 | 説明 |
|---|---|
| `Vec2i::from(vec2)` | 各成分を**切り下げ**ます。`-0.5`は`-1`になります |
| `Vec2::from(vec2i)` | そのまま変換します |
| `Vec2i::from(size)` | 幅と高さを`x`と`y`にします |

## Mat2

回転と拡大縮小を表す、列優先の2×2行列です。公開フィールドは`x_axis`と`y_axis`です。

| 項目 | 説明 |
|---|---|
| `IDENTITY` | 単位行列 |
| `from_cols(x_axis, y_axis)` | 列から作ります |
| `from_angle(angle)` | 回転行列 |
| `from_scale(scale)` | 拡大縮小の行列 |
| `determinant()` | 行列式 |
| `transpose()` | 転置行列 |
| `inverse() -> Option<Mat2>` | 逆行列。存在しなければ`None` |
| `transform_vector(vector)` | ベクトルを変換します。`matrix * vector`と同じです |
| `mul_mat2(rhs)` | 行列の積。`matrix * rhs`と同じで、`rhs`が先に適用されます |
| `is_finite()` | 全要素が有限かどうか |

## Affine2

行列に平行移動を加えた変換です。公開フィールドは`matrix2`と`translation`です。

| 項目 | 説明 |
|---|---|
| `IDENTITY` | 何も変えない変換 |
| `new(matrix2, translation)` | 行列と平行移動から作ります |
| `from_translation(translation)` | 平行移動だけの変換 |
| `from_rotation(angle)` | 回転だけの変換 |
| `from_scale(scale)` | 拡大縮小だけの変換 |
| `from_scale_rotation_translation(scale, rotation, translation)` | 拡大縮小、回転、平行移動の順に適用する変換 |
| `transform_point(point)` | 点を変換します |
| `transform_vector(vector)` | 方向を変換します。平行移動は無視します |
| `inverse() -> Option<Affine2>` | 逆変換 |
| `inverse_transform_point(point) -> Option<Vec2>` | 逆変換で点を変換します |
| `mul_affine2(rhs)` | 変換の合成。`a * rhs`と同じで、`rhs`が先に適用されます |
| `determinant()` | 行列部分の行列式 |
| `is_finite()` | 全成分が有限かどうか |

多くの点を逆変換する場合は、`inverse()`の結果を使い回すと効率的です。

## 定数とスカラー関数

| 項目 | 説明 |
|---|---|
| `PI`、`TAU` | π、2π |
| `FRAC_PI_2`、`FRAC_PI_4` | π/2、π/4 |
| `clamp(value, min, max)` | 値を範囲内に収めます |
| `lerp(a, b, t)` | 線形補間。`t`は制限されません |
| `remap(value, in_min, in_max, out_min, out_max) -> Option<f32>` | 範囲を別の範囲に変換します。入力範囲の長さがゼロなら`None` |
| `sin_cos(angle) -> (f32, f32)` | サインとコサインの**近似値**。角度が有限でなければ両方`NaN` |

```rust,noplayground
use clione::clione_core::{lerp, remap};

assert_eq!(lerp(0.0, 10.0, 0.5), 5.0);
// HP 30/120 を幅20のゲージに変換します
assert_eq!(remap(30.0, 0.0, 120.0, 0.0, 20.0), Some(5.0));
```
