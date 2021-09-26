This is a variant of a breakpoint that stops the script only if a condition is matched. To learn the basics, look [here](https://code.visualstudio.com/docs/editor/debugging#_advanced-breakpoint-topics).

Since this feature does not exist in the AutoHotkey debugger, it is handled by the debugger adapter. Therefore, please note the following limitations.
* The way to specify conditions is not the pure AutoHotkey language, but a proprietary language
* It takes a little time to interpret the conditions, so it is not suitable for loops that exceed several thousand. In this case, it is recommended to set the condition in the AutoHotkey script and set a normal breakpoint

# Syntax
This language is defined by BNF as follows (Same for v2). However, since this is difficult to understand by itself, [[lessons|Conditional-breakpoint-lesson]] are provided.

```
expressions ::= <expression> { <logical_operator> <expression> }
expression ::= <operand> {<comparison_operator> <operand>}
operand ::= [<prefix_operator>] (<value> | <variable>)
variable ::= <variable_name> { "[" <operand> "]" | "." <variable_name> }
variable_name ::= [\w_#$@]+
value ::= <string> | <number>
comparison_operator ::= "=" | "!=" | "==" | "!==" | "~=" | "!~" | "<" | "<=" | ">" | ">=" | " is " | " is not " | " in " | " not in "
logical_operator ::= "&&" | "||"
prefix_operator ::= "countof"
```