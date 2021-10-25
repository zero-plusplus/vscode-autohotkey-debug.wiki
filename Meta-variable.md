The debugger adapter may have more useful information than the AutoHotkey debugger.
The way to access that information is through meta variable.

Meta variable can be used in any features where variables are available. Specifically, it can be used for the following features.
* [[Watch expression]]
* [[Log point]]
* [[PerfTips]]
* [[Debug directive]]
    * [[Breakpoint directive]]
    * [[Output directive]]

Meta variable is enclosed in curly brackets to distinguish them from regular variable.
<table>
<tr>
    <th>Name</th>
    <th>Description</th>
</tr>
<tr>
    <td><code>{hitCount}</code></td>
    <td>
        Hit count of [[Breakpoint]]. If the [[stop reason|Call-stack#pause-reason]]</a> is not <code>BREAKPOINT</code> or <code>HIDDEN BREAKPOINT</code>, the value will be <code>-1</code>.<br />
        Removing a breakpoint will also discard the count.
    </td>
</tr>
<tr>
    <td>
        <code>{elapsedTime_ns}</code><br />
        <code>{elapsedTime_ms}</code><br />
        <code>{elapsedTime_s}</code>
    </td>
    <td>
        <strong>Note that this is not accurate by specification, Especially noticeable if you are using [[Advanced breakpoint|Breakpoint#advanced-breakpoint]]. Also note that if you pause, the value will be <code>-1</code>, as the exact execute time cannot be calculated.</strong><br /><br />
        Time taken to execute. Each suffix indicates the unit of measurement: <code>ns</code>(nanosecond), <code>ms</code>(millisecond), <code>s</code>(second).
    </td>
</tr>
<tr>
    <td><code>{now}</code></td>
    <td>
        Current time. Same as <code>{A_Year}-{A_Mon}-{A_MDay} {A_Hour}:{A_Min}:{A_Sec}.{A_MSec}</cdoe>
    </td>
</tr>
<tr>
    <td><code>{callStackName}</code></td>
    <td>
         It is similar to <code>A_ThisFunc</code> in that it represents the name of the current function, and is slightly superior to the <a href="https://www.autohotkey.com/docs/Scripts.htm#auto">Auto Exec section</code> because it does not return an empty string.
    </td>
</tr>
<tr>
    <td><code>{variableCategories}</code></td>
    <td>
        By default, it can output <code>Local</code> and <code>Global</code> variables. If you use <code>{variableCategories[1]}</code>, you can output only specific categories. In this case, <code>Local</code> will be output.
    </td>
</tr>
</table>