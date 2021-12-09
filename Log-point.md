
![log-point](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/image/log-point.gif)

This feature unlike [[Breakpoint]] do not stop the script. Instead, they output a message to the [[Debug console]].

What makes them different from traditional log output is that you don't have to modify your script. Also, you can embed variable value. See [Embedding value](#embedding-value) for details.

However, you need to use VSCode's UI to use this feature, so some people may prefer to embed logging process in scripts the traditional way.
Debug directive's [[Output directive]] is useful in this case.

#### Embedding value
The log-point can embed the values of [[AutoHotkey variable|Conditional-breakpoint#variable]] and [[Meta variable]].
This is enclosed in curly brackets, as in the following example.

* `count: {A_Index}`
* `{object}`
* `name: {person.name}`
* `{{elapsedTime_s}}`

If the embedded value is an object, you can specify the `depth` of the child elements to be retrieved as follows.
Note that specifying a large value for `depth` will result in a significant performance degradation (especially v2). I recommend limiting it to around `10` for AutoHotkey v1 and around `5` for v2.
```ahk
{obj:5}
```

The `depth` specification can also be used for some meta variables.
```
{{variableCategories:3}}
{{variableCategories[1]:3}}
```

If the output contains more than one object, they will be grouped. If the output contains a string in addition to that, the string will be treated as a label as follows
```ahk
; str := "label"
; obj := { key: "value" }

label{obj}      ; => label
{str}{obj}      ; => label
{str}{obj}{str} ; => labellabel
{obj}           ; => obj
{obj}{obj}      ; => obj, obj
```

If you want to output curly brackets directly, prefix it with `\`. e.g. `\{A_ThisFunc}`, `\{{A_ThisFunc}}`