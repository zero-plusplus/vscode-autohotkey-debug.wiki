**I am currently working on the page. Please note that some links, etc. are not yet functional.**

**This document has been written using the [DeepL translation](https://www.deepl.com/translator).**

# Overview
This extension is a debugger adapter for [VSCode](https://code.visualstudio.com/) that provides many advanced features in addition to the basic debugging features.

# Installation
1. Install [VSCode](https://code.visualstudio.com/) with version `1.45.0` or higher
2. Install [AutoHotkey](https://www.autohotkey.com/)
3. **Install an another extension to support AutoHotkey** (the famous [slevesque.vscode-autohotkey](https://marketplace.visualstudio.com/items?itemName=slevesque.vscode-autohotkey), If you use v2, use [dudelmoser.vscode-autohotkey2](https://marketplace.visualstudio.com/items?itemName=dudelmoser.vscode-autohotkey2), etc.)
4. Open VSCode, press `Ctrl + P` then type `ext install zero-plusplus.vscode-autohotkey-debug`

# Usage
For basic debugging, you can start by following the steps below.
1. Open a file with the extension `.ahk`, `.ahk2` or `.ah2`.
2. Set [Breakpoint](#breakpoint) where you want them
3. Press `F5`

If you want to enable more advanced features and make more detailed settings, please refer to [[Debug configurations]].


If you need to run the script without debugging, choose `Run -> Run Without Debugging` from the menu or press `Ctrl + F5`.