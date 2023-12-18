**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Expression) / ja

## AELL（AutoHotkey Expression Like Language）
AutoHotkeyデバッガは式を評価する機能を持っていません。そのため、条件付きブレークポイントやウォッチ式を実装するためには独自の評価機が必要でした。

この評価機はAutoHotkeyの式構文との互換性を意識して設計された小さな独自言語を評価します。この言語を便宜上**AELL**（AutoHotkey Expression Like Languageの略）と呼びます。

互換性を意識する理由はユーザの学習コストを減らすとともに（実装コストがかなり高いはずなので難しいでしょうが）将来的にデバッガによる式の評価が実装された場合にスムーズに移行できるようにするためです。

また、ランタイムのバージョンごとに評価機をカスタマイズすることで互換性をより高めています。つまり、v2のランタイムを使用している場合は[シングルクォーテーションによる文字列リテラル](https://www.autohotkey.com/docs/v2/Language.htm#strings)は有効な構文ですが、v1では無効な構文として扱われます。

ただし、技術的に実現できない構文や不要と判断したものに関しては実装していません。したがって、この小さな独自言語はAutoHotkey式のサブセット（下位互換）と見なすことができます。

詳しくは以下のページを参照してください。

* [v1ランタイムを使用した場合の式の仕様](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Expression.v1.ja)
* [v2ランタイムを使用した場合の式の仕様](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Expression.v2.ja)