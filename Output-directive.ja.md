**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Output-directive) / ja

アウトプットディレクティブはデバッグ時に[ログポイント](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Log-point.ja)として扱われる特殊なコメントです。このログポイントはUI上に表示されず、変更や削除ができない点に注意してください。

このディレクティブは第一引数に条件式、第二引数にデバッグコンソールへ出力するメッセージを受け付けます。メッセージにはログポイントと同様に[埋め込み式](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Log-point.ja#埋め込み式)を利用できます。

以下は変数`a`と`b`が同じ値の時にメッセージを出力する例です。この例では埋め込み式(`{a, Jo}`)を使って`a`をJSON文字列として出力しています。

```ahk
; @Debug-Output a == b, aはbと同じ値({a, Jo})です
```

条件式を指定したくない場合は以下の接頭辞から始めることで第一引数をメッセージとして扱うことができます。

* `->` : 前後の空白を削除します。
* `->|` : 前後の空白を残します。
* `=>` : 前後の空白を削除し、末尾に改行を付与します
* `=>|` : 前後の空白を残し、末尾に改行を付与します

第二引数として渡す場合は接頭辞を省略できます。省略した場合は`=>`を指定した場合と同じ意味を持ちます。

つまり、以下の3つは同じ意味を持ちます。

```ahk
; @Debug-Output => メッセージ
; @Debug-Output true, メッセージ
; @Debug-Output true, => メッセージ
```

接頭辞を出力したい場合は`=> =>`のようにすることで`=>`だけを出力することができます。

```ahk
; @Debug-Output => =>
; @Debug-Output => ->
```