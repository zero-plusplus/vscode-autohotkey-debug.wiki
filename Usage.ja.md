# 使い方

[インストール方法](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Installation.ja)で推奨された手順を踏んでいれば基本的に設定不要でデバッグを開始できます。

具体的には以下の流れでデバッグを開始します。

1. AutoHotkeyスクリプトファイルを開く

    > **ヒント:** これは基本的に拡張子が`.ahk`のテキストファイルのことを指します。どの拡張機能と連携したとしても、公式の拡張子である`.ahk`に言語IDが割り当てられていることが多いです。また、非公式ながらAutoHotkey v2であることを明確にするために`.ahk2`や`.ah2`が使われることもあります。その他、一般的とは言えませんが、設定(`Ctrl + ,`)から`files.associations`を設定することで任意の拡張子に割り当てることもできます。

2. (任意) ブレークポイントを設定する

   > **ヒント:** これは任意ですが、デバッグなのでせっかくなら設定しましょう。設定したいなら行番号のすぐ左をクリックします。赤丸が表示されれば成功です。もっと詳しく知りたい人は[ここ(en)](https://code.visualstudio.com/docs/editor/debugging#_breakpoints)から学べます。もし、クリックしても表示されないのであれば現在の言語IDがAutoHotkeyとは無関係なものに設定されているか、この拡張機能が対応していないかのどちらかだと思います。

3. デバッグを開始する

    > **ヒント:** デバッグビュー(`Ctrl + Shift + D`)から`実行とデバッグ`ボタンを押すことで開始できます。より簡単な方法として`F5`を押すことでも開始することができます。

以上の手順でデバッグを開始できます。実行されたスクリプトはブレークポイントに到達することで一時停止され、その時点での情報をVSCode上に表示します。

  > **ヒント:** 任意のタイミングでデバッグを終了したい場合は、`Alt + F5`を押すか、デバッグ中に表示されるツールバーの停止ボタンを押してください。

# 次のステップ

もし、VSCodeで他の言語のデバッグを経験していれば共通点も多いためここまでの説明でも十分でしょう。しかし、特殊な環境である場合は`launch.json`を変更しなければデバッグを開始できません。

例えばAutoHotkeyをインストーラ以外の方法で使っていて、任意の場所に`AutoHotkey.exe`を配置している場合などがそうです。

`launch.json`における設定を属性と呼びますが、この拡張機能で有効な属性については[デバッグ構成](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Debug-configurations.ja)で確認できます。

> **注意: どのような属性を実装するかは基本的にデバッガアダプタ作成者に任されているため、他のデバッガアダプタとの互換性はありません。そのため、他言語でのデバッグに慣れていても一度は確認しておくことをおすすめします。**

必須となる基本的な説明はここで終わりです。お疲れさまでした。

[各機能](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Features.ja)については個別ページで解説されていますので必要に応じて確認してください。

ㅤ
---
---
ㅤ

[前 (インストール方法)](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Installation.ja)

[次 (デバッグ構成)](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Debug-configurations.ja)
