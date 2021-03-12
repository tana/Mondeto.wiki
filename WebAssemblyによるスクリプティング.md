# 概要
Mondetoでは、[WebAssembly](https://webassembly.org/)（WASM）で書かれたプログラムを用いて、VR空間内のオブジェクトを制御することができます（この機能を**スクリプティング**と呼びます）。

WASMは様々なプログラミング言語から出力できますが、Mondetoでは現在[AssemblyScript](https://www.assemblyscript.org/)向けのライブラリが提供されています。

# プログラムの例
簡単なプログラムを見てみましょう。
```typescript
import "wasi";
import { getField, readQuat, Quat, Vec, setField, makeQuat } from "mondeto-as";

export function init(): void {
    trace("Earth init");
}

export function update(dt: f32): void {
    const rotation = readQuat(getField("rotation") as u32);
    const newRotation = Quat.fromAngleAxis(0.25 * dt, new Vec(0, 1, 0)) * rotation;
    setField("rotation", makeQuat(newRotation));
}
```

このプログラムは下記のGIF画像のように、オブジェクトを回転させるというものです。

![Rotating earth](https://github.com/tana/Mondeto/wiki/imgs/earth.gif)

# プログラムの構成
## `init`関数
Mondetoで用いるWASMプログラムでは、少なくとも次の関数がエクスポートされている必要があります。
- `init(): void`

この関数は、プログラムがオブジェクトに追加された際に一度だけ呼ばれます。

上記の例では最初にログを出力しています。

## `update`関数
`update`関数は毎フレーム呼ばれます。引数`dt`は、前のフレームと現在のフレームの時間差です（単位は秒）。
- `update(dt: f32): void`

上記の例では、オブジェクトを少しずつ回転させるという動作を行っています。

# API
プログラムからオブジェクトを操作するため、Mondetoでは様々なAPIが用意されています。
APIリファレンスは https://luftmensch.info/Mondeto/as-lib/docs/index.html にあります。

## フィールドの操作
WebAssemblyやAssemblyScriptでは変数の型は事前に決まっている必要がありますが（静的型付け）、Mondetoのフィールドは様々な型の値が入ります（動的型付け）。

そのためMondeto APIでは、フィールドの値は**Value ID**を介して扱います（フィールドに関しては[こちら](https://github.com/tana/Mondeto/wiki/%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA%E6%A6%82%E5%BF%B5#%E3%82%AA%E3%83%96%E3%82%B8%E3%82%A7%E3%82%AF%E3%83%88%E3%81%A8%E3%83%95%E3%82%A3%E3%83%BC%E3%83%AB%E3%83%89)を参照）。
Value IDは32ビット符号なし整数（AssemblyScriptの`u32`型）で表されています。

⚠️注意：Value IDは、`init`や`update`などの関数がMondetoコアから呼ばれるたびに新しく割り振られます。ですのでグローバル変数などには保存しないでください。

オブジェクトのフィールドは次の関数で操作できます。
- [`getField(name: string): i64`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_wrapper_.html#getfield)
  - `name`で指定されたフィールドの値のValue IDを取得します。
  - 取得できた場合はu32の範囲の非負整数を返しますが、指定されたフィールドがない場合など失敗の場合は負の値を返します。
    - 上記のサンプルコードでは簡単のため、`getField("rotation") as u32`として戻り値を`u32`にキャストしています。
- [`setField(name: string, valueID: u32): void`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_wrapper_.html#setfield)
  - `name`で指定されたフィールドに、`valueID`が示す値を設定します。

AssemblyScriptからMondetoの値（Value ID）を生成するには次のような関数を使います。
- [`make_int(value: i32): u32`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_mondeto_.html#make_int)
- [`make_long(value: i64): u32`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_mondeto_.html#make_long)
- [`make_float(value: f32): u32`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_mondeto_.html#make_float)
- [`make_double(value: f64): u32`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_mondeto_.html#make_double)
- [`makeString(str: string): u32`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_wrapper_.html#makestring)
  - それぞれAssemblyScriptの`i32`、`i64`、`f32`、`f64`、`string`型から、Mondetoにおける`int`、`long`、`float`、`double`、`string`型の値を作成してValue IDを返します。
- [`makeVec(v: Vec): u32`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_wrapper_.html#makevec)
- [`makeQuat(q: Quat): u32`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_wrapper_.html#makequat)
  - それぞれ`Vec`オブジェクトや`Quat`オブジェクトから、Mondetoにおけるベクトル（`vec`）やクォータニオン（`quat`）を作成してValue IDを返します。
  - `Vec`や`Quat`については後述します。

逆に、Value IDからAssemblyScriptの値に変換するには次のような関数を使います。
- [`read_int(value_id: u32): i32`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_mondeto_.html#read_int)
- [`read_long(value_id: u32): i64`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_mondeto_.html#read_long)
- [`read_float(value_id: u32): f32`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_mondeto_.html#read_float)
- [`read_double(value_id: u32): f64`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_mondeto_.html#read_double)
- [`readString(valueID: u32): string`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_wrapper_.html#readstring)
  - それぞれValue IDから、AssemblyScriptの`i32`、`i64`、`f32`、`f64`、`string`型の値に変換します。
- [`readVec(valueID: u32): Vec`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_wrapper_.html#readvec)
- [`readQuat(valueID: u32): Quat`](https://luftmensch.info/Mondeto/as-lib/docs/modules/_wrapper_.html#readquat)
  - それぞれValue IDから、`Vec`や`Quat`オブジェクトを取得します。
  - `Vec`や`Quat`については後述します。

## ベクトルとクォータニオン
Mondeto APIでは、3次元物体の動作を表すためによく使われる3次元ベクトルやクォータニオン（四元数）を扱うためのクラスを用意しています。
- [`Vec`クラス](https://luftmensch.info/Mondeto/as-lib/docs/classes/_math_.vec.html)
  - 物体の位置や速度などに使われる、3次元ベクトルです。
  - `new Vec(x, y, z)`のようにすることで作成できます。
  - 数値と同じように、`+`、`-`の演算子で加算と減算が可能です。
- [`Quat`クラス](https://luftmensch.info/Mondeto/as-lib/docs/classes/_math_.quat.html)
  - 物体の回転を表現するのに使われる、クォータニオン（四元数）です。
  - `new Quat(w, x, y, z)`で直接生成することもできますが、静的メソッド`Quat.fromAngleAxis(angle, axis)`を使えば回転軸と角度（ラジアン）からも生成できます。
  - `*`演算子で乗算が可能です。

上記のサンプルコードでは、`Quat.fromAngleAxis(0.25 * dt, new Vec(0, 1, 0)) * rotation`という式において、「y軸周りに1秒あたり0.25ラジアン回転するような微小回転を、現在の回転に追加する」という処理を行っています。

# その他
上で紹介した以外にもMondeto APIには様々な機能があります。
詳しくは、[`example`ディレクトリ](https://github.com/tana/Mondeto/tree/main/examples)内のサンプルをご覧ください。

🚧工事中・・・