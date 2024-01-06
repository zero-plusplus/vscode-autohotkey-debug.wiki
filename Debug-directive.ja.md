**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Debug-directive) / ja

<blockquote><i><strong>注意:</strong> この機能は今後仕様が変更される可能性があります。</i></blockquote>

デバッグディレクティブはスクリプトコンパイラディレクティブ([v1](https://www.autohotkey.com/docs/v1/misc/Ahk2ExeDirectives.htm) / [v2](https://www.autohotkey.com/docs/v2/misc/Ahk2ExeDirectives.htm))に似た特殊なコメントで、スクリプトの停止やログの出力などのアクションを実行させることができます。

この機能は内部的にブレークポイントが使われていてそれらの代用としても利用されます。例えばUI上では条件付きブレークポイントの位置を変更することはできませんが、コメントであるデバッグディレクティブは移動させることも容易で他人と共有することもできます。

デバッグディレクティブには以下の種類があります。

* [ブレークポイントディレクティブ](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Breakpoint-directive.ja)
* [アウトプットディレクティブ](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Output-directive.ja)
* [クリアコンソールディレクティブ](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/ClearConsole-directive.ja)

# 条件式
デバッグディレクティブでは指定した条件がマッチした場合にのみアクションを実行させることができます。条件式は[AELL](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/AELL.ja)の他に以下で説明される特殊な条件式を指定できます。

## ヒットカウント条件式
`[`で始まり、`]`で終わる場合は[ヒットカウントブレークポイント](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Hit-count-breakpoint.ja)と同様の条件式を指定できます。

```ahk
; @Debug-Output [= 2], 2回ヒットした場合にこのメッセージを表示します
```