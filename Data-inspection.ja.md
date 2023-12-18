**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Data-inspection) / ja

![data-inspection](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/image/data-inspection.gif)

[データインスペクション](https://code.visualstudio.com/docs/editor/debugging#_data-inspection)では[コールスタック](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Call-stack.ja)で選択したスタックフレームの各変数とその値を確認できます。

## `<base>`フィールドについて
この見慣れないフィールドはオブジェクトの子要素に（v1では一部に）定義されています。これはベースオブジェクト([v1](https://www.autohotkey.com/docs/v1/Objects.htm#Custom_Objects) / [v2](https://www.autohotkey.com/docs/v2/Objects.htm#Custom_Objects))を表し、デバッガ内でユーザ定義の`base`フィールドと区別されるために使用されます。<br />
<br />
<i><strong>ヒント:</strong> このフィールドは[AELL](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/AELL.ja)上でアクセスできます。

