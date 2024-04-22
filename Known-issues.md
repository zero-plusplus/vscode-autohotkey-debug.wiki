#  About debugger adapter bugs
* [[Data inspection]] bug. Arrays with a length of 101 or more are chunked into 100 elements each. It is a specification that these headings will be displayed as `[0..99]`. The AutoHotkey array starts at 1 and should be `[1..100]`, but I can't find a way to change the headings, so I can't solve this problem at the moment

# About autohotkey debugger bugs
## v1 and v2
~~The following issue have been fixed in [v2.0-beta.2](https://www.autohotkey.com/boards/viewtopic.php?p=425349#p425349). However, this has not yet been fixed in `1.1.33.10`.~~
* ~~If more than one information is displayed on the call stack, the file path and line number information for the bottommost information (i.e. `Auto-execute thread` or `Timer thread`) is incorrect~~ Fixed in [AutoHotkey-v1.1.33.11](https://www.autohotkey.com/docs/v1/AHKL_ChangeLog.htm#v1.1.33.11) / [v2.0-beta.2](https://www.autohotkey.com/boards/viewtopic.php?p=425349#p425349)

## v2 only
* ~~An error occurs when try to overwrite [dynamic property](https://lexikos.github.io/v2/docs/Objects.htm#Custom_Classes_property) in the [[Data inspection]]~~ Fixed in [AutoHotkey-v2-a136](https://www.autohotkey.com/boards/viewtopic.php?f=37&t=2120&sid=e7d43fe09e912b95ab2d1747a47f8bad&start=80#p401370)
* ~~[#105](https://github.com/zero-plusplus/vscode-autohotkey-debug/issues/105) Breakpoints on lines with [Fat arrow function](https://lexikos.github.io/v2/docs/Variables.htm#fat-arrow) assigned to variable do not work~~ Fixed in [AutoHotkey-v2.0.0](https://github.com/AutoHotkey/AutoHotkey/commit/95d36a3)
