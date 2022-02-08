This is a simple mode to debug the specified script.

# Basic configuration
<table>
<tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
</tr>
<tr>
    <td>name</td>
    <td>string</td>
    <td>
        The name of the settings. I recommend giving it a unique and easily understood name.<br />
    </td>
</tr>
<tr>
    <td>type</td>
    <td>string</td>
    <td>Specify <code>"autohotkey"</code>. This is like the ID of the debug adapter to run. So its value is fixed.</td>
</tr>
<tr>
    <td>request</td>
    <td>string</td>
    <td>Specify <code>"launch"</code>.</td>
</tr>
<tr>
    <td>runtime</td>
    <td>string</td>
    <td>
        The path to AutoHotkey.exe. If you specify a relative path, the current directory is <code>C:/Program Files/AutoHotkey</code>. Also extension(i.e. <code>.exe</code>) is optional.<br />
        e.g. <code>"v2/AutoHotkey.exe"</code>, <code>"${workspaceFolder}/AutoHotkey"</code>
    </td>
</tr>
<tr>
    <td>runtime_v1<br />runtime_v2</td>
    <td>string</td>
    <td>
        Same as <code>runtime</code>, but useful if you want to specify different settings for different extensions. <code>runtime_v1</code> corresponds to <code>.ahk</code> and <code>runtime_v2</code> corresponds to <code>.ahk2</code> or <code>.ah2</code>. If the <code>runtime</code> is set, it takes precedence.<br />
        <strong>default: <code>"AutoHotkey.exe"</code>, <code>"v2/AutoHotkey.exe"</code></strong>
    </td>
</tr>
<tr>
    <td>runtimeArgs</td>
    <td>arary</td>
    <td>
        <strong>Most people don't need to change this setting. If you set it wrong, debugging may fail.</strong><br /><br />
        Arguments to pass to AutoHotkey.exe. You can see a description of the argument <a href="https://www.autohotkey.com/docs/Scripts.htm#cmd">here</a>, described as a Switch. However <code>"/debug"</code> will be ignored.<br />
        <strong>default: <code>[ "/ErrorStdOut" ]</code></strong>. If possible <strong><code>[ "/ErrorStdOut=UTF-8"]</code></strong>.
    </td>
</tr>
<tr>
    <td>runtimeArgs_v1<br />runtimeArgs_v2</td>
    <td>array</td>
    <td>
        Same as <code>runtimeArgs</code>, but useful if you want to specify different settings for different extensions. <code>runtimeArgs_v1</code> corresponds to <code>.ahk</code> and <code>runtimeArgs_v2</code> corresponds to <code>.ahk2</code> or <code>.ah2</code>.
    </td>
</tr>
<tr>
    <td>cwd</td>
    <td>string</td>
    <td>
        The absolute path of the current working directory. If not specified, the <code>program</code> directory will be set.
    </td>
</tr>
<tr>
    <td>port</td>
    <td>number</td>
    <td>
        A port to be assigned to the debugger. Basically, you don't need to change it, but if you want to debug more than one at the same time, you need to set different ports for each.<br />
        <strong>default: <code>9002</code></strong>
    </td>
</tr>
<tr>
    <td></td>
    <td>string</td>
    <td>
        If a port is already in use, a confirmation message will appear asking if you want to use a different port. If this message is annoying, you can give the debug adapter permission to use the port using the <code>"start-end"</code> format.
<br />
        e.g. <code>"9002-9010"</code>
    </td>
</tr>
<tr>
    <td>program</td>
    <td>string</td>
    <td>
        The absolute path to the script you want to debug.<br />
        <strong>default: <code>"${file}"</code><strong>
    </td>
</tr>
<tr>
    <td>args</td>
    <td>array</td>
    <td>Arguments to be passed to <code>program</code></td>
</tr>
<tr>
    <td>env</td>
    <td>object</td>
    <td>
        Environment variable to be set during debugging. if set to <code>null</code>, it will be treated as an empty string.
    </td>
</tr>
<tr>
    <td>stopOnEntry</td>
    <td>boolean</td>
    <td>
        If <code>false</code>, it runs until it break at a breakpoint. Set it to <code>true</code> if you want it to stop at the first line, as in SciTE4AutoHotkey.<br />
        <strong>default: <code>false</code><strong>
    </td>
</tr>
<tr>
    <td>maxChildren</td>
    <td>number</td>
    <td>
        The maximum number of child elements of the object to be retrieved. Basically, there is no need to change it.<br />
        <strong>default: <code>10000</code><strong>
    </td>
</tr>
<tr>
    <td>openFileOnExit</td>
    <td>string</td>
    <td>
        The absolute path of the script you want to open when the debugging is finished. This is useful if you want to quickly edit a specific script.<br />
        e.g. <code>"${file}"</code>
    </td>
</tr>
<tr>
    <td>useAutoJumpToError</td>
    <td>boolean</td>
    <td>
        Open the error source when debugging is terminated due to an <b>load-time error</b>. If you want it to work even with run-time errors, you need to use <a href="https://gist.github.com/zero-plusplus/107d88903f8cb869d3a1600db51b7b0a">this library</a>.<br />
        This takes precedence over <code>openFileOnExit</code>.<br />
        <strong>default: <code>false</code><strong>
    </td>
</tr>
<tr>
    <td rowspan="2">useAnnounce</td>
    <td>boolean</td>
    <td>
        Enable / disable announcements from the debug adapter.<br />
        <strong>default: <code>true</code></strong>
    </td>
</tr>
<tr>
    <td>string</td>
    <td>If <code>"error"</code> is specified, only errors will be displayed. If <code>"detail"</code> is specified, more detailed announcements will be displayed.</td>
</tr>
<tr>
    <td>skipFiles</td>
    <td>array</td>
    <td>
      <b>Note that the skipping process is technically slow, so if large loops are involved, there will be more than a few seconds of waiting time.</b><br /><br />
      Array of absolute file or glob pattern paths to skip when executing steps.
      For detailed instructions, see [[here|skipFiles]].
    </td>
</tr>
<tr>
    <td rowspan="2">useLoadedScripts</td>
    <td>boolean</td>
    <td>
        Enable / disable Loaded Scripts. If disabled, the debug startup time will be faster.<br />
        <strong>default: <code>true</code></strong>
    </td>
</tr>
<tr>
    <td>object</td>
    <td>
        Advanced settings. See the following attributes for details.<br />
        <strong>default: <code>true</code></strong>
    </td>
</tr>
<tr>
    <td><code>useLoadedScripts.scanImplicitLibrary</code></td>
    <td>boolean</td>
    <td>
        It scans for implicitly used libraries and displays them in Loaded Scripts. However, it will slow down the start of debugging. This attribute also affects the [[debug directive]].<br />
        <strong>default: <code>true</code></strong>
    </td>
<tr>
    <td>skipFunctions</td>
    <td>array</td>
    <td>
      <b>Note that the skipping process is technically slow, so if large loops are involved, there will be more than a few seconds of waiting time.</b><br /><br />
      Array of functions names to skip when executing steps.
      For detailed instructions, see [[here|skipFunctions]].
    </td>
</tr>
<tr>
    <td>extends</td>
    <td>string</td>
    <td>Specifies the `name` attribute of another configuration. Inherits all attributes of the matched configuration.</td>
</tr>
</table>

# Advanced configuration
<table>
<tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
</tr>
<tr>
    <td>useIntelliSenseInDebugging</td>
    <td>boolean</td>
    <td>
        Enable / disable [[IntelliSense in Debugging]]. If you have installed another extension that supports IntelliSense, it is recommended to disable this feature.<br />
    <strong>default: <code>true</code></strong>
    </td>
</tr>
<tr>
    <td rowspan="3">usePerfTips</td>
    <td>boolean</td>
    <td>
        Enable / disable [[PerfTips]].<br />
        <strong>default: <code>false</code></strong>
    </td>
</tr>
<tr>
    <td>string</td>
    <td>
        Short hand for setting only <code>.format</code>.<br />
        e.g. <code>"{{elapsedTime_s}}s elapsed."</code>
    </td>
</tr>
<tr>
    <td>object</td>
    <td>
        Advanced settings. See the following attributes for details.
    </td>
</tr>
<tr>
    <td><code>usePerfTips.format</code></td>
    <td>string</td>
    <td>
        Content to be displayed. See the Log point's [[Embedding value|Log-point#Embedding value]]</a> for instructions on how to embed the variables.<br />
        e.g. <code>"{{elapsedTime_s}}s elapsed."</code>
    </td>
</tr>
<tr>
    <td><code>usePerfTips.fontColor</code></td>
    <td>string</td>
    <td>
        Set the <a href="https://developer.mozilla.org/en-US/docs/Web/CSS/color">color</a> of CSS.<br />
        e.g. <code>"gray"</code>
    </td>
</tr>
<tr>
    <td><code>usePerfTips.fontStyle</code></td>
    <td>string</td>
    <td>
        Set the <a href="https://developer.mozilla.org/en-US/docs/Web/CSS/font-style">font-style</a> of CSS.<br />
        e.g. <code>"italic"</code>
    </td>
</tr>
<tr>
    <td rowspan="2">useDebugDirective</td>
    <td>boolean</td>
    <td>
        <strong>Note that if you enable, debug startup is slow.</strong><br /><br />
        Enable / disable [[Debug directive]].<br />
        <strong>default: <code>false</code></strong>
    </td>
</tr>
<tr>
    <td>object</td>
    <td>Advanced settings. See the following attributes for details.</td>
</tr>
<tr>
    <td><code>useDebugDirective.useBreakpointDirective</code></td>
    <td>boolean</td>
    <td>Enable / disable [[Breakpoint directive]].</td>
</tr>
<tr>
    <td><code>useDebugDirective.useOutputDirective</code></td>
    <td>boolean</td>
    <td>Enable / disable [[Output directive]].</td>
</tr>
<tr>
    <td><code>useDebugDirective.useClearConsoleDirective</code></td>
    <td>boolean</td>
    <td>Enable / disable [[ClearConsole directive]].</td>
</tr>
<tr>
    <td><code>useUIAVersion</code></td>
    <td>boolean</td>
    <td>If set to <code>true</code>, debugging of the <a href="https://www.autohotkey.com/docs/Program.htm#Installer_uiAccess">UIA version of AutoHotkey</a> will be possible. Unlike normal debugging, there are some limitations. Please check them [[here|About-UIA-version]].<br />
    If you don't know about UIA, you don't need to worry about this setting.<br />
    <strong>default: <code>false</code><strong>
    </td>
</tr>
<tr>
    <td rowspan=2>useOutputDebug</td>
    <td>boolean</td>
    <td>Whether to display <a href="https://www.autohotkey.com/docs/commands/OutputDebug.htm">OutputDebug</a> messages in the debug console.</td>
</tr>
<tr>
    <td>object</td>
    <td>
        <strong>
            The attribute described below is a experimental version and its use may change in the future.
        </strong><br /><br />
        More detailed settings. See the following attributes for details.
    </td>
</tr>
<tr>
    <td><code>useOutputDebug.category</code></td>
    <td>string</td>
    <td>
        Output message destination. Specifies <code>"stdout"</code>, <code>"stderr"</code> or <code>"console"</code><br />
        <strong>default: <code>"stdout"</code></strong>
    </td>
</tr>
<tr>
    <td><code>useOutputDebug.useTrailingLinebreak</code></td>
    <td>boolean</td>
    <td>
        Add a trailing linebreak. If the trailing line is a linebreak, do nothing.<br />
        <strong>default: <code>false</code></strong>
    </td>
</tr>
<tr>
    <td rowspan="2">variableCategories</td>
    <td>string</td>
    <td>
        Specifies <code>"recommend"</code>.
        It divides [[data inspection]] groups into three categories: <code>Local</code>, <code>Global</code>, and <code>Built-in Global</code>.<br />
        Note that, the <a href="https://www.autohotkey.com/docs/Variables.htm#CommandLine">0, 1, 2... variables</a> that indicate <a href="https://www.autohotkey.com/docs/Scripts.htm#cmd_args">script parametes</a> will not be displayed. Please use <a href="https://www.autohotkey.com/docs/Variables.htm#Args">A_Args</a> instead.
    </td>
</tr>
<tr>
    <td>array</td>
    <td>
        <strong>The <code>[Category]</code> and <code>[Matcher]</code> described below is a experimental version and its use may change in the future.</strong><br /><br />
        Specify an array of <code>[Category]</code> objects with the following attributes.<br /><br />
    This is a very complex attribute, so practical examples are provided [[here|variableCategories-examples]].
    </td>
</tr>
<tr>
    <td><code>[Category]</code></td>
    <td>string</td>
    <td>An object that represents a group of variables. It has the following attributes.</td>
</tr>
<tr>
    <td><code>[Category].label</code></td>
    <td>string</td>
    <td>The label displayed in the group.</td>
</tr>
<tr>
    <td rowspan="2"><code>[Category].source</code></td>
    <td>string</td>
    <td>
        Specifies <code>"Local"</code>, <code>"Global"</code>.<br /><br />
    If you are using <a href="https://hotkeyit.github.io/v2/">AutoHotkey_H</a>, additionally you can specify <code>"Static"</code>.<br />
    </td>
</tr>
<tr>
    <td>array</td>
    <td>Array of strings that can be specified above.</td>
</tr>
<tr>
    <td rowspan="2"><code>[Category].hidden</code></td>
    <td>boolean</td>
    <td>Show / hide category.</td>
</tr>
<tr>
    <td>string</td>
    <td>Specifies <code>"auto"</code>. In this case, the category will be hidden if the variable to be displayed in category is 0.</td>
</tr>
<tr>
    <td><code>[Category].noduplicate</code></td>
    <td>string</td>
    <td>
        Disallow / allow duplication with variables of different categories that have the same <code>source</code>.
        <br /><br />
        <strong>
            This attribute can only be set for one of the categories that have the same <code>source</code>.
            Also, this attribute does not work if an array is specified in the <code>source</code> attribute.
        </strong>
    </td>
</tr>
<tr>
    <td><code>[Category].matchers</code></td>
    <td>array</td>
    <td>An array of <code>[Matcher]</code> objects with the following attributes.</td>
</tr>
<tr>
    <td><code>[Matcher]</code></td>
    <td>object</td>
    <td>An object representing a match condition. If multiple conditions are specified, all of them will be matched or not. It has the following attributes.</td>
</tr>
<tr>
    <td><code>[Matcher].method</code></td>
    <td>string</td>
    <td>
        If the variable matching the condition is to be excluded, specify <code>"exclude"</code>. On the other hand, if you want to include them, specify <code>"include"</code> or omit this attribute.
    </td>
</tr>
<tr>
    <td><code>[Matcher].pattern</code></td>
    <td>string</td>
    <td><a href="https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Regular_Expressions">JavaScript RegExp patterns</a> for variable name.</td>
</tr>
<tr>
    <td><code>[Matcher].ignorecase</code></td>
    <td>boolean</td>
    <td>If <code>true</code>, <code>[Matcher].pattern</code> will ignore case.</td>
</tr>
<tr>
    <td><code>[Matcher].type</code></td>
    <td>string</td>
    <td>The type name recognized by the debugger. See [[here|Conditional-breakpoint#Basic-type-check]] for details.</td>
</tr>
<tr>
    <td><code>[Matcher].className</code></td>
    <td>string</td>
    <td>The class name recognized by the debugger. For more information, see CLASSNAME [[here|Conditional-breakpoint#Additional-type-check]].</td>
</tr>
<tr>
    <td><code>[Matcher].builtin</code></td>
    <td>boolean</td>
    <td>Whether it is a built-in variable or not.</td>
</tr>
<tr>
    <td><code>[Matcher].static</code></td>
    <td>boolean</td>
    <td>Whether it is a static variable or not.</td>
</tr>
</table>
