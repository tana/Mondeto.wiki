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

🚧工事中・・・