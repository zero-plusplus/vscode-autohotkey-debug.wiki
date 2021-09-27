![output-directive](image/output-directive.gif)

**This is a preview version. Specifications are subject to change. Also need to search for directive comments slows down performance at startup.**

Similar to the [[Breakpoint directive]], but limited to [[Log point]]. Instead, a grouping feature has been added.

This extension recognizes comments that follow the following rules as Output directive.
```md
; @Debug-Output:GROUPING(CONDITION)[HITCONDITION] => MESSAGE
```
* `GROUPPING` - Group the log. **Be sure to ungroup with `end` as this will affect all subsequent outputs**
    * `start` - Starting a new group
    * `startCollapsed` - Same as `start`, but the created groups will be collapsed
    * `end` - Ending the group
* `CONDITION` - See [[Conditional breakpoint]]
* `HITCONDITION` - See [[Hit conditional breakpoint]]
* `=>` - Output operator
    * `->` - Outputs the `MESSAGE` as it is
    * `=>` - A line feed code is placed at the end of the `MESSAGE`
    * `->|` or `=>|` - The same as for each operator, but it suppresses the automatic removal of leading whitespace
* `MESSAGE` - See Log point's [[Embedding value|Log-point#embedding-value]]
e.g.

The following is an example of a valid directive.
```md
; @Debug-Output:start => {person.name}
; @Debug-Output => name: {person.name}
; @Debug-Output => age: {person.age}
; @Debug-Output:end
```
