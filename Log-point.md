
![log-point](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/image/log-point.gif)

This feature unlike [[Breakpoint]] do not stop the script. Instead, they output a message to the [[Debug console]].

What makes them different from traditional log output is that you don't have to modify your script. Also, you can embed variable value. See [Embedding value](#embedding-value) for details.

However, you need to use VSCode's UI to use this feature, so some people may prefer to embed logging process in scripts the traditional way.
Debug directive's [[Output directive]] is useful in this case.

#### Embedding value
The log-point can embed the values of [[AutoHotkey variable|Conditional-breakpoint#variable]] and [[Meta variable]].
This is enclosed in curly brackets, as in the following example.
```ahk
count: {A_Index}
{object}
name: {person.name}
{{elapsedTime_s}}
```

If the value is an object, it is displayed as a group, like a [[Data inspection]]. Note that this will be output as a separate message. That is, `{primitive}{object}{primitive}` will output three messages.

If you want to output curly brackets directly, prefix it with `\`. e.g. `\{notVariableName}`