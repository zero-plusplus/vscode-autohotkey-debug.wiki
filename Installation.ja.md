**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Installation) / ja

1. [VSCode](https://code.visualstudio.com/)をインストール。バージョンは`1.63.0`以上である必要があります
2. [AutoHotkey](https://www.autohotkey.com/)インストール。(インストーラ版をおすすめします)
3. **AutoHotkeyをサポートするお好みの拡張機能をインストール**。基本的にどの拡張機能を選んでもいいですが、場合によっては競合が発生する場合があります
4. VSCodeを開き、`Ctrl + P`を押して`ext install zero-plusplus.vscode-autohotkey-debug`を入力してエンターキーを押します。通常通り[アクティビティバー](https://code.visualstudio.com/docs/getstarted/userinterface)->[拡張機能ビュー](https://code.visualstudio.com/docs/editor/extension-marketplace)からインストールすることも可能です

AutoHotkeyインストーラを利用してデフォルトの場所にインストールした場合は設定なしにデバッグを開始できます。

デフォルトの場所とは具体的には以下を指します。
* v1の場合 - `C:/Program Files/AutoHotkey/AutoHotkey.exe`
* v2の場合 - `C:/Program Files/AutoHotkey/v2/AutoHotkey.exe`

上記以外の場所にAutoHotkeyランタイムを配置したい場合は[launch.json](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Debug-configurations)の[runtime](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Launch-Mode)属性を設定する必要があります。
