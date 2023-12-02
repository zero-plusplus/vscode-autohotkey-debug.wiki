1. [VSCode](https://code.visualstudio.com/)をインストール。バージョンは`1.63.0`以上である必要があります
2. [AutoHotkey](https://www.autohotkey.com/)インストール。(インストーラ版をおすすめします)
3. **AutoHotkeyをサポートするお好みの拡張機能をインストール**。基本的にどの拡張機能を選んでもいいですが、場合によっては競合が発生する場合があります
4. VSCodeを開き、`Ctrl + P`を押して`ext install zero-plusplus.vscode-autohotkey-debug`を入力してエンターキーを押します。通常通りサイドバーから拡張機能をインストールすることも可能です

AutoHotkeyインストーラを利用してデフォルトの場所にインストールした場合は設定なしにデバッグを開始できます。

デフォルトの場所とは具体的には以下を指します。
* v1の場合 - `C:/Program Files/AutoHotkey/AutoHotkey.exe`
* v2の場合 - `C:/Program Files/AutoHotkey/v2/AutoHotkey.exe`

しかし、ポータブル版のAutoHotkeyを利用している場合は上記以外の場所に配置することになるでしょう。その場合は[[launch.json|Debug-configurations]]の[[runtime|Launch-Mode]]属性を設定する必要があります。
