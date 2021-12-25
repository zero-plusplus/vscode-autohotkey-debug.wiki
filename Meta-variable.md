The debugger adapter may have more useful information than the AutoHotkey debugger.

Meta variable is a variable to access this information and is enclosed in curly brackets such as `{hitCount}` to distinguish it from AutoHotkey variable.

It can be used for the following features.
* [[Watch expression]]
* [[Log point]]
* [[PerfTips]]
* [[Debug directive]]
    * [[Breakpoint directive]]
    * [[Output directive]]
    * [[ClearConsole directive]]

Meta variables with some child elements can specify the child element as in `{callstack[1].name}`.
If the type is an array, the index start with `1`, as in AutoHotkey. However, unlike that, `"1"`, `0x1`, etc. are not available, only pure numbers are supported.
<table>
<tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
</tr>
<tr>
    <td><code>{hitCount}</code></td>
    <td>number</td>
    <td>
        Hit count of [[Breakpoint]]. If the [[pause reason|Call-stack#pause-reason]]</a> is not <code>BREAKPOINT</code> or <code>HIDDEN BREAKPOINT</code>, the value will be <code>-1</code>.<br />
        Removing a breakpoint will also discard the count.
    </td>
</tr>
<tr>
    <td>
        <code>{elapsedTime_ns}</code><br />
        <code>{elapsedTime_ms}</code><br />
        <code>{elapsedTime_s}</code>
    </td>
    <td>number</td>
    <td>
        <strong>Note that this is not accurate by specification, Especially noticeable if you are using [[Advanced breakpoint|Breakpoint#advanced-breakpoint]]. Also note that if you pause, the value will be <code>-1</code>, as the exact execute time cannot be calculated.</strong><br /><br />
        Time taken to execute. Each suffix indicates the unit of measurement: <code>ns</code>(nanosecond), <code>ms</code>(millisecond), <code>s</code>(second).
    </td>
</tr>
<tr>
    <td><code>{now}</code></td>
    <td>string</td>
    <td>
        Current time. Same as <code>{A_Year}-{A_Mon}-{A_MDay} {A_Hour}:{A_Min}:{A_Sec}.{A_MSec}</cdoe>
    </td>
</tr>
<tr>
    <td>
        <code>{variableCategories}</code>
    </td>
    <td>array</td>
    <td>
        By default, it can output <code>Local</code> and <code>Global</code> variables. The output depends on how the [[variableCategories|Launch-Mode]] attribute is specified.<br /><br />
        If you use <code>{variableCategories[1]}</code>, you can output only specific categories. In this case, <code>Local</code> will be output. However, it is not possible to specify variable as in <code>{variableCategories[1].localVar}</code>.
    </td>
</tr>
<tr>
    <td>
        <code>{callstack}</code>
    </td>
    <td>array</td>
    <td>An array of objects with the following attributes.<br /></td>
</tr>
<tr>
    <td><code>{callstack[INDEX].name}</code></td>
    <td>string</td>
    <td>
        It is similar to <code>A_ThisFunc</code> in that it represents the function name, and is slightly superior to the <a href="https://www.autohotkey.com/docs/Scripts.htm#auto">Auto Exec section</a></code> because it does not return an empty string.<br />
        Note that, the formatting is a little different, as in <code>funcName()</code>.
    </td>
</tr>
<tr>
    <td><code>{callstack[INDEX].path}</code></td>
    <td>string</td>
    <td>Full path of the file.</td>
</tr>
<tr>
    <td><code>{callstack[INDEX].line}</code></td>
    <td>number</td>
    <td>Line of the file.</td>
</tr>
<tr>
    <td>
        <code>{callStackNames}</code>
    </td>
    <td>array</td>
    <td>
        Array of <code>callstack[INDEX].name</code>.<br />
        In other words, <code>{callstackNames[1]}</code> is the same as <code>{callstack[1].name}</code>.
    </td>
</tr>
<tr>
    <td><code>{thisCallstack}</code></td>
    <td>array</td>
    <td>Same as <code>{callstackNames[1]}</code>.</td>
</tr>
</table>