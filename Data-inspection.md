
![data-inspection](https://github.com/zero-plusplus/vscode-autohotkey-debug/blob/master/image/data-inspection.gif)

You can check the data of the variables. Also check the type name by hovering over the variable name.

If the variable is an object, the value is a `ClassName` and summary of its children. e.g. `ClassName {field: "value"}`, `Object(3) [1, 2, 3]`

You can click on it to see its children. The max number of child elements can be set by `maxChildren` in [launch.json](#customize-launchjson).

 `ClassName` is used in the `is` operator for [Conditional breakpoint](#conditional-breakpoint). Note that this name is what the debug adapter is aware of and may be different from the `__Class` field.