**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Expression) / ja

AutoHotkeyデバッガは式を評価する機能を持っていません。そのため、条件付きブレークポイントやウォッチ式を実装するためには独自の評価機が必要でした。

この評価機はAutoHotkeyの式となるべく互換性を保つように設計された小さな独自言語を評価します。これはユーザの学習コストを減らすとともに将来的にデバッガによる式の評価が実装された場合にスムーズに移行できるようにするためです。

より本当のAutoHotkey式に近づけるために評価機はランタイムのバージョンごとに用意されています。つまり、v2のランタイムを使用している場合は[シングルクォーテーションによる文字列リテラル構文](https://www.autohotkey.com/docs/v2/Language.htm#strings)が有効ですが、v1では無効です。

詳しくは以下のページを参照してください。

* [v1ランタイムを使用した場合の式の仕様](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Expression.v1.ja)
* [v2ランタイムを使用した場合の式の仕様](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Expression.v2.ja)