![data-inspection](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/image/data-inspection.gif)

You can check the data of the variables. Also check the type name by hovering over the variable name.

If the variable is an object, the value is a `ClassName` and summary of its children. e.g. `ClassName {field: "value"}`, `Object(3) [1, 2, 3]`

You can click on it to see its children. The max number of child elements can be set by [[maxChildren|Launch-Mode]] in launch.json.

# Context menu
The following useful actions are available in the menu that appears when you right-click on a variable.

* `View Value` - Show the string displayed in the value
* `Copy Value` - Copy the string displayed in the value
* `Copy as Expression` - Copy the path to the variable
* `Add to Watch` - Add the selected variable to the watch expression

The following will only appear for variables with string.
* `View as Text` - Show the string that removed double quotation marks then escaped characters unescaped to a new editor
* `Copy as Text` - Copy the string that removed double quotation marks then escaped characters unescaped

The following will only appear for variables with number. Note that the conversion of numbers is done in JavaScript and may be different from the AutoHotkey conversion.
* `View as Each Base Numbers` - Show the numbers each base
* `Copy as Binary` - Copy with convert to binary
* `Copy as Decimal` - Copy with convert to decimal
* `Copy as Hex` - Copy with convert to hex
* `Copy as Scientific Notation` - Copy with convert to scientific-notation

# About ClassName
 `ClassName` is used in the `is` operator for [[Conditional breakpoint]]. Note that this name is what the debug adapter is aware of and may be different from the `__Class` field.
