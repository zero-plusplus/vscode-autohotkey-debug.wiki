**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Data-inspection) / ja

![data-inspection](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/image/data-inspection.gif)

[データインスペクション](https://code.visualstudio.com/docs/editor/debugging#_data-inspection)では[コールスタック](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Call-stack.ja)で選択したスタックフレームの各変数とその値を確認できます。

## `<base>`フィールドについて
この見慣れないフィールドはオブジェクトの子要素に（v1では一部に）定義されています。これはベースオブジェクト([v1](https://www.autohotkey.com/docs/v1/Objects.htm#Custom_Objects) / [v2](https://www.autohotkey.com/docs/v2/Objects.htm#Custom_Objects))を表し、デバッガ内でユーザ定義の`base`フィールドと区別されるために使用されます。<br />
<br />
<i><strong>ヒント:</strong> このフィールドは[AELL](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/AELL.ja)上でアクセスできます。

## クラス名について
ここでのクラス名とはスクリプト内のクラスに定義されている`__Class`フィールドの値ではなく、デバッガが内部的に定義しているクラス名を指します。

クラス名はオブジェクトを値に持つ変数名の横に表示されています。例えば`Object(3) [1, 2]`や`Object {key: "value"}`と表示されている場合は`Object`がクラス名です。

<i><strong>ヒント:</strong> クラス名はlaunch.jsonの`variableCategories`属性や[AELL](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/AELL.ja)などで求められる場合があります。</i>

## コンテキストメニュー
変数に対して右クリックすることで以下のコマンドを持つコンテキストメニューを表示できます。

* `値を表示` - 専用エディタに値を表示します
* `値のコピー` - 値をクリップボードへコピーします
* `式としてコピー` - 値にアクセスするための式をクリップボードへコピーします。例えばオブジェクトを値に持つ`obj`変数の`key`フィールドに対して使用した場合、`obj.key`をコピーします
* `ウォッチに追加` - ウォッチ式に今選択している変数またはフィールドを追加します

以下は文字列として扱える値を持つ変数またはフィールドに対してのみ有効です。

* `テキストとして表示` - AutoHotkey文字列をテキストに変換して専用エディタに表示します
* `テキストとしてコピー` - AutoHotkey文字列をテキストに変換してクリップボードにコピーします

以下は数値として扱える値を持つ変数またはフィールドに対してのみ有効です。

* `各形式で値を表示` - 2進数、10進数、16進数、科学的表記の4つの型式を専用エディタにに表示します
* `2進数としてコピー` - 2進数に変換してクリップボードにコピーします
* `10進数としてコピー` - 10進数に変換してクリップボードにコピーします
* `16進数としてコピー` - 16進数に変換してクリップボードにコピーします
* `科学的表記としてコピー` - 科学的表記に変換してクリップボードにコピーします