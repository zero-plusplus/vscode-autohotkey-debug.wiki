![breakpoint-directive](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/image/breakpoint-directive.gif)

**This is a preview version. Specifications are subject to change. Also need to search for directive comments slows down performance at startup.**

Set a `Hidden breakpoint` in the position of the directive. Unlike [Breakpoint](#breakpoint), it is not displayed in the UI and cannot be changed.

This extension recognizes comments that follow the following rules as Breakpoint directive.
```md
# Capitalization indicates the part that can be setting
# Only spaces are allowed before directive comment

; @Debug-Breakpoint(CONDITION)[HITCONDITION] => MESSAGE
```
* `CONDITION` - See [[Conditional breakpoint]]
* `HITCONDITION` - See [[Hit conditional breakpoint]]
* `=>` - Output operator
    * `->` - Outputs the `MESSAGE` as it is
    * `=>` - A line feed code is placed at the end of the `MESSAGE`
    * `->|` or `=>|` - The same as for each operator, but it suppresses the automatic removal of leading whitespace
* `MESSAGE` - See Log point's [[Embedding value|Log-point#embedding-value]]


Everything after `@Debug-Breakpoint` is optional. The following is an example of a valid directive.
```ahk
; @Debug-Breakpoint
; @Debug-Breakpoint(true)
; @Debug-Breakpoint("name" in person) => {person.name}
; @Debug-Breakpoint[% 10] => {A_Index}
; @Debug-Breakpoint("name" in person)[% 10] => {A_Index}: {person.name}
```

