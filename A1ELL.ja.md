**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/AELL.v1) / ja

# A1ELLとは
A1ELL（AutoHotkey v1 Expression Like Languageの略）とはv1ランタイムを使用しているときにデバッグアダプタ上で利用できる[AELL](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/AELL.ja)のことを指します。

# 構文
A1ELLはv1の[AutoHotkey式構文](https://www.autohotkey.com/docs/v1/Variables.htm#Expressions)と高い互換性を持ちますが以下の構文には対応していません。

* [`{}`オブジェクトリテラル](https://www.autohotkey.com/docs/v1/Objects.htm#Usage_Associative_Arrays)
* [`[]`配列リテラル](https://www.autohotkey.com/docs/v1/Objects.htm#Usage_Simple_Arrays)
* [`//`演算子](https://www.autohotkey.com/docs/v1/Variables.htm#MulDiv)
* [`//=`代入演算子](https://www.autohotkey.com/docs/v1/Variables.htm#AssignOp)
* [`new`演算子](https://www.autohotkey.com/docs/v1/Variables.htm#new)
* [`*`単項演算子](https://www.autohotkey.com/docs/v1/Variables.htm#unary)
* `Func(), etc...`[すべての組み込み関数](https://www.autohotkey.com/docs/v1/Functions.htm#BuiltIn)

また、デバッガの制限によりすべての代入演算子は右の式が文字列または数値の場合のみ機能します。

# 型とシグネチャ
このドキュメントでは以下の型を扱います。
* `any` : 任意の値
* `string` : 文字列
* `number` : 数値または数値として扱うことのできる文字列
* `boolean` : AutoHotkeyと同じく、0または空文字は`false`として、それ以外は`true`として扱われます。
* `object` : クラスや配列も含んだすべてのオブジェクト
* `""` : 空文字であることを示します
* `string[]`, `number[]`, etc... : 型名の後に`[]`がつく場合はその型の配列であることを示します
* `string | number` : 型名が`|`で区切られている場合、そのいずれかの型であることを示します

次に説明される[組み込み関数](#組み込み関数)ではその引数や返り値を表すシグネチャをTypeScriptに似た構文で表現します。以下は[ObjHasKey](#objhaskey⭐)での例です。

```ts
ObjHasKey(obj: object, key: string) => boolean
```

まず、`ObjHasKey`は関数名を表します。次に第一引数にはオブジェクトを、第二引数には文字列を期待することが説明されています。ここでの`obj`と`key`は引数名を表します。また、`boolean`は返り値の型を表します。

例えばAutoHotkey内で`foo := { bar: "baz"}`と変数が宣言されている場合、A1ELLで`ObjHasKey(foo, "bar")`という式を評価した場合の結果は`true`となります。

# 組み込み関数
A1ELLでは組み込み関数が用意されています。

組み込み関数にはAutoHotkeyと互換性を意識したものも含まれます。このページではそれらが一目でわかるように関数名の横に⭐の絵文字がマークされています（v2準拠の関数は✨）。なるべく互換性を保つように努力していますが、完全な互換性を保証するわけではありません。

もし、AutoHotkeyで同名の関数が新規追加された場合はその関数の仕様で再実装されます。つまり、A1ELLオリジナルの関数は将来的に仕様変更が行われる可能性があることを意味します。

以下は利用できる関数の一覧です。数学関数については[こちら](#数学関数)を見てください。

* [IsObject⭐](#isobject⭐)
* [IsSet⭐](#isset⭐)
* [KindOf](#kindof)
* [ObjCount](#objcount)
* [ObjGetBase⭐](#objgetbase⭐)
* [ObjHasKey⭐](#objhaskey⭐)

---

## IsObject⭐
```ts
IsObject(value: any) => boolean
```

指定した値がオブジェクトの場合は`true`を、それ以外は`false`を返します。

---

## IsSet⭐
```ts
IsSet(variable: any) => boolean
```

指定された変数に値がセットされている場合は`true`を、それ以外は`false`を返します。

---

## KindOf
```ts
KindOf(obj: object) => string | ""
```

デバッガ上で認識されている[クラス名](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Data-inspection.ja)を返します。クラス名が設定されていない場合は空文字を返します。

---

## ObjCount
```ts
ObjCount(obj: object) => number | ""
```

指定したオブジェクトのフィールド数を返します。オブジェクト以外が指定された場合は空文字を返します。

---

## ObjGetBase⭐
```ts
ObjGetBase(obj: object) => object | ""
```

指定した値のベースオブジェクトを返します。ベースオブジェクトが存在しない場合は空文字を返します。

---

## ObjHasKey⭐
```ts
ObjHasKey(obj: object, key: string) => boolean
```

オブジェクトに指定されたキーが存在する場合`true`を、それ以外は`false`を返します。

---

# 数学関数

以下は利用可能な数学関数の一覧です。これらはすべてAutoHotkeyと同名の関数に準拠していますが、完全な互換性は保証していません。

* [Abs⭐](#abs⭐)
* [Ceil⭐](#ceil⭐)
* [Exp⭐](#exp⭐)
* [Floor⭐](#floor⭐)
* [Ln⭐](#ln⭐)
* [Log⭐](#log⭐)

---

## Abs⭐
```ts
Abs(num: number) => number | ""
```

指定した数値の絶対値を返します。数値以外が指定された場合は空文字を返します。

---

## Ceil⭐
```ts
Ceil(num: number) => number | ""
```

指定した数値に最も近い切り上げた整数値を返します。数値以外が指定された場合は空文字を返します。

---

## Exp⭐
```ts
Exp(num: number) => number | ""
```

指定した数値を自然対数の底(e)のべき乗として計算した数値を返します。数値以外が指定された場合は空文字を返します。

---

## Floor⭐
```ts
Floor(num: number) => number | ""
```

指定した数値以下の最大の整数を返します。数値以外が指定された場合は空文字を返します。

---

## Ln⭐
```ts
Ln(num: number) => number | ""
```

指定した数値の自然対数を返します。数値以外が指定された場合は空文字を返します。

---

## Log⭐
```ts
Log(num: number) => number | ""
```

指定した数値の10を底とした常用対数を返します。数値以外が指定された場合は空文字を返します。

