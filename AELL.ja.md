**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/AELL) / ja

## AELLとは
AutoHotkeyデバッガは式を評価する機能を持っていません。そのため、条件付きブレークポイントやウォッチ式を実装するためには独自の評価機が必要でした。

この評価機はAutoHotkeyの式構文との互換性を意識して設計された小さな独自言語を評価します。この言語を便宜上**AELL**（**A**utoHotkey **E**xpression **L**ike **L**anguage）と呼びます。

互換性を意識する理由はユーザの学習コストを減らすとともに（実装コストがかなり高いはずなので難しいでしょうが）将来的にデバッガによる式の評価が実装された場合にスムーズに移行できるようにするためです。

また、互換性を高めるためにランタイムのバージョンごとにカスタマイズされたAELLが用意されており、それぞれ**A1ELL**、**A2ELL**と呼ばれます。

これらは元の構文に準拠しており、例えばv2の式構文をベースにしたA2ELLでは[シングルクォーテーションによる文字列リテラル](https://www.autohotkey.com/docs/v2/Language.htm#strings)を有効な構文として扱いますがv1の式構文をベースとしたA1ELLではこれを無効な構文として扱います。

このように互換性を意識して設計されてはいるものの技術的に実現できない構文や不要と判断したものに関しては実装していません。したがって、基本的にAELLはAutoHotkey式のサブセット（下位互換）と見なすことができます。

唯一の例外として、デバッガ内だけで利用されている[&lt;base&gt;](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Data-inspection.ja#baseフィールドについて)のような特殊なフィールド名を許容します。つまり、`obj.<base>`という式はAELL上では有効です。

より細かな仕様については以下のページを確認してください。

* [A1ELL](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/AELL.v1.ja)
* [A2ELL](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/AELL.v2.ja)