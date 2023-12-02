**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Debug-configurations) / ja

launch.jsonを編集することでデバッグ構成を変更することができます。

launch.jsonはデバッグ構成を保持するjsonc(コメントを含むことができるjson)ファイルです。`runtime`などのデバッグ構成に関するキーを`属性`と呼びます。詳しくは[こちら](https://code.visualstudio.com/docs/editor/debugging#_launch-configurations)(公式/英語)を見てください。

[起動](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Launch-Mode.ja)と[アタッチ](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Attach-Mode.ja)の2つのデバッグモードがあります。各モードで設定できる属性が多少異なるのでそれぞれのページで確認してください。

各属性の値には[VSCode変数](https://code.visualstudio.com/docs/editor/variables-reference)(公式/英語)が利用できます。必須と言えるほど便利なので一度確認することをおすすめします。