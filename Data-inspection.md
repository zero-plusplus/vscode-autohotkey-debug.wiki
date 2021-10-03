![data-inspection](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/image/data-inspection.gif)

Displays the current variables. By selecting the [[call stack]], you can see the variables at that time.

# About class name
If the value is an object, the class name and a summary of the value will be displayed to the right of the variable name, such as `ClassName {field: "value"}`, `Object(3) [1, 2, 3]`. Note that this class name is managed by the debugger and does not necessarily correspond to `__Class` field.

This name is used in the `is` operator for [[Conditional breakpoint|Conditional-breakpoint#is-operator]].

