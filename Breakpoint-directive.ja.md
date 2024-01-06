**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Breakpoint-directive) / ja

このディレクティブはデバッグ開始時にその位置にブレークポイントを設置します。このブレークポイントはUI上から確認することも削除することもできない点に注意してください。

以下の例はUI上でブレークポイントを設置したのと同じ効果があります。

```ahk
; @Debug-Breakpoint
```

第一引数に条件式を受け付けます。条件式には[AELL](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/AELL.ja)を指定することができますが、`[`で始まり、`]`で終わる場合は[ヒットカウントブレークポイント](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Hit-count-breakpoint.ja)と同じ条件式を指定できます。

```ahk
; @Debug-Breakpoint a == b
; @Debug-Breakpoint [= 100]
```

第二引数には条件式が真の場合にデバッグコンソールへ出力するメッセージを指定できます。また、`=>`などの文字から始まる場合、第一引数は条件式ではなくメッセージとして受け付けます。これらの細かい仕様は[アウトプットディレクティブ](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Output-directive.ja)と同様です。しかし、メッセージを出力した場合にスクリプトが停止する点のみが異なります。

```
; @Debug-Breakpoint a == b, aはbと同じ値({a})です
; @Debug-Breakpoint => スクリプトを停止させこのメッセージを表示します
```
