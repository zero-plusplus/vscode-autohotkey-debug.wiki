1. Install [VSCode](https://code.visualstudio.com/) with version `1.45.0` or higher
2. Install [AutoHotkey](https://www.autohotkey.com/)
3. **Install an another extension to support AutoHotkey** (the famous [slevesque.vscode-autohotkey](https://marketplace.visualstudio.com/items?itemName=slevesque.vscode-autohotkey), If you use v2, use [dudelmoser.vscode-autohotkey2](https://marketplace.visualstudio.com/items?itemName=dudelmoser.vscode-autohotkey2), etc.)
4. Open VSCode, press `Ctrl + P` then type `ext install zero-plusplus.vscode-autohotkey-debug`

This extension will look for the AutoHotkey runtime to use for debugging as follows.
* v1: `C:/Program Files/AutoHotkey/AutoHotkey.exe`
* v2: `C:/Program Files/AutoHotkey/v2/AutoHotkey.exe`

If you want to place the runtime in a different location, or use a different variant of the runtime such as AutoHotkey_H, set the [[runtime|Launch-Mode]] attribute in launch.json.