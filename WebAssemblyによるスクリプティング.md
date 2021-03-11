# 概要
Mondetoでは、[WebAssembly](https://webassembly.org/)（WASM）で書かれたプログラムを用いて、VR空間内のオブジェクトを制御することができます（この機能を**スクリプティング**と呼びます）。

WASMは様々なプログラミング言語から出力できますが、Mondetoでは現在[AssemblyScript](https://www.assemblyscript.org/)向けのライブラリが提供されています。

# プログラムを書く
## プログラムの例


Mondetoで用いるWASMプログラムでは、少なくとも次の関数がエクスポートされている必要があります。
- `init(): void`

🚧工事中・・・