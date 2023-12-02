**This document has been written using the [DeepL translation](https://www.deepl.com/translator).**

**Language**: en / [ja](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Debug-configurations.ja)

Editing launch.json can change the debugging configuration.

launch.json is a jsonc (json which can contain comments) file keeping the debug configuration. Keys related to debug configurations, such as `runtime`, are called `attribute`. See [here](https://code.visualstudio.com/docs/editor/debugging#_launch-configurations) for more information.

There are two debugging modes: [Launch](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Launch-Mode) and [Attach](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Attach-Mode). Each mode has slightly different attributes that can be set, so please check the respective pages.

[VSCode variable](https://code.visualstudio.com/docs/editor/variables-reference) is available for the value of each attribute. It is recommended to check it once as it is so useful that it can be said to be indispensable.