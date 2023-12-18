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

