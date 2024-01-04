**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Conditional-breakpoint) / ja

[条件付きブレークポイント](https://code.visualstudio.com/docs/editor/debugging#_conditional-breakpoints)は
指定した条件式が真の場合にスクリプトを停止させるブレークポイントです。

条件式の評価はAutoHotkeyデバッガにはない機能なので、代わりに[AELL](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/AELL.ja)（**A**utoHotkey **E**xpression **L**ike **L**anguage）という評価器を使って条件式を評価します。

<blockquote><i><strong>注意:</strong> このブレークポイントは処理コストが大きいのでスクリプトの実行速度を測定したい場合は使用しないでください。</i></blockquote>
