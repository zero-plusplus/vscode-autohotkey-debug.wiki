**This document has been written using the [DeepL translation](https://www.deepl.com/translator).**

**Language**: en / [ja](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Installation.ja)

1. Install [VSCode](https://code.visualstudio.com/). Version must be `1.63.0` or higher
2. Install [AutoHotkey](https://www.autohotkey.com/). Recommended installer version
3. **Install your preferred VSCode extension that supports AutoHotkey**. Basically, you can choose any extension, but in some cases there may be conflicts
4. Open VSCode, press `Ctrl + P` then type `ext install zero-plusplus.vscode-autohotkey-debug`. You can also install extensions from the [Activity Bar](https://code.visualstudio.com/docs/getstarted/userinterface)->[Extension View](https://code.visualstudio.com/docs/editor/extension-marketplace) as usual

Debugging can be started without configuration if installed to the default location using the AutoHotkey installer.

Default locations specifically refer to.
* v1 - `C:/Program Files/AutoHotkey/AutoHotkey.exe`
* v2 - `C:/Program Files/AutoHotkey/v2/AutoHotkey.exe`

If you want to place the AutoHotkey runtime in a location other than the above, you need to specify the [runtime](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Launch-Mode) attribute in [launch.json](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Debug-configurations)
