![clearconsole-directive](image/clearconsole-directive.gif)

**See [[Debug directive]] for notes**.

This directive clears all debug console that were previously displayed. It will not stop the script.

# Syntax
This extension recognizes comments that follow the following syntax as ClearConsole directive.
```md
# Capitalization indicates the part that can be setting
# Only spaces are allowed before directive comment

; @Debug-ClearConsole(CONDITION)[HITCONDITION] => MESSAGE
```
* `CONDITION` - See [[Conditional breakpoint]]
* `HITCONDITION` - See [[Hit conditional breakpoint]]
* `=>` - Output operator
    * `->` - Outputs the `MESSAGE` as it is
    * `=>` - A line feed code is placed at the end of the `MESSAGE`
    * `->|` or `=>|` - The same as for each operator, but it suppresses the automatic removal of leading whitespace
* `MESSAGE` - Message to be displayed after clearing. See Log point's [[Embedding value|Log-point#embedding-value]]


Everything after `@Debug-ClearConsole` is optional. The following is an example of a valid directive.
```ahk
; @Debug-ClearConsole
; @Debug-ClearConsole(A_Index == 2)
; @Debug-ClearConsole => console cleared
```
