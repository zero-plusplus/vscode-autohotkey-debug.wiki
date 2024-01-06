**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Breakpoint-directive) / ja

アウトプットディレクティブはデバッグ時に[ブレークポイント](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Breakpoint.ja)として扱われる特殊なコメントです。このブレークポイントはUI上に表示されず、変更や削除ができない点に注意してください。

以下の例はUI上でブレークポイントを設置したのと同じ効果があります。

```ahk
; @Debug-Breakpoint
```

[条件付きブレークポイント](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Conditional-breakpoint.ja)として使いたい場合は第一引数に[条件式](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Debug-directive.ja#条件式)を指定します。

```ahk
; @Debug-Breakpoint a == b
; @Debug-Breakpoint [= 100]
```

第二引数にはデバッグコンソールへ出力するメッセージを指定できます。メッセージを出力する点はログポイントと似ていますが条件式が一致する限り必ずスクリプトを停止させる点が異なります。メッセージの指定方法は[アウトプットディレクティブ](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Output-directive.ja)と同様です。

```
; @Debug-Breakpoint a == b, aはbと同じ値({a})です
; @Debug-Breakpoint => スクリプトを停止させこのメッセージを表示します
```
