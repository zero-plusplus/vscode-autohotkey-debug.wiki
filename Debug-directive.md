**This is a preview version. Specifications are subject to change. Also need to search for directive comments slows down performance at startup.**

Debug directive is special comments that send commands to the debugger adapter. This feature is achieved using [[Advanced breakpoint|Breakpoint#advanced-breakpoint]]. So knowledge of it may be required.

The following two directives are supported.
* [[Breakpoint directive]]
* [[Output directive]]


Each directive can be configured with the following rules.
```md
# Capitalization indicates the part that can be setting
# Only spaces are allowed before directive comment

; @Debug-COMMAND:PARAM1:PARAM2:PARAM3:...(CONDITION)[HITCONDITION] => MESSAGE
```

* `COMMAND`
    * `Breakpoint` - See [[Breakpoint directive]]
    * `Output` - See [[Output directive]]
* `PARAM` - Parameters for the command. Each is described in each directives
* `CONDITION` - See [[Conditional breakpoint]]
* `HITCONDITION` - See [[Hit conditional breakpoint]]
* `=>` - Output operator
    * `->` - Outputs the `MESSAGE` as it is
    * `=>` - A line feed code is placed at the end of the `MESSAGE`
    * `->|` or `=>|` - The same as for each operator, but it suppresses the automatic removal of leading whitespace
* `MESSAGE` - See Log point's [[Embedding value|Log-point#embedding-value]]
