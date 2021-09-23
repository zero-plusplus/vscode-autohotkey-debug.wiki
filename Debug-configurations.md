There are two modes of debugging: [launch](#launch-mode) mode, which is the basic mode, and [attach](#attach-mode) mode, which is unnecessary for most people.

These settings can be changed in [launch.json](https://code.visualstudio.com/docs/editor/debugging#_launch-configurations).

# Launch mode
## Basic settings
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
        <strong>default: <code>"AutoHotkey Debug"</code></strong>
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
        <strong>default:<code>[ "/ErrorStdOut" ]</code></strong>. If possible <strong><code>[ "/ErrorStdOut=UTF-8"]</code></strong>.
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
</table>

## Advanced settings (launch mode)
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
        Enable / disable <a href="#intellisense-in-debugging">IntelliSense in Debugging</a>. If you have installed another extension that supports IntelliSense, it is recommended to disable this feature.<br />
    <strong>default: <code>true</code></strong>
    </td>
</tr>
<tr>
    <td rowspan="3">usePerfTips</td>
    <td>boolean</td>
    <td>
        Enable / disable <a href="#perftips-optional">PerfTips</a>.<br />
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
        Advanced settings. See the following properties for details.
    </td>
</tr>
<tr>
    <td><code>usePerfTips.format</code></td>
    <td>string</td>
    <td>
        Content to be displayed. See the Log point's <a href="#embedding-value">Embedding value</a> for instructions on how to embed the variables.<br />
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
        Enable / disable <a href="#debug-directive-optional">Debug directive</a>.<br />
        <strong>default: <code>false</code></strong>
    </td>
</tr>
<tr>
    <td>object</td>
    <td>Advanced settings. See the following properties for details.</td>
</tr>
<tr>
    <td><code>useDebugDirective.useBreakpointDirective</code></td>
    <td>boolean</td>
    <td>Enable / disable <a href="#breakpoint-directive">Breakpoint directive</a>.</td>
</tr>
<tr>
    <td><code>useDebugDirective.useOutputDirective</code></td>
    <td>boolean</td>
    <td>Enable / disable <a href="#output-directive">Output directive</a>.</td>
</tr>
<tr>
    <td><code>useUIAVersion</code></td>
    <td>boolean</td>
    <td>If set to <code>true</code>, debugging of the <a href="https://www.autohotkey.com/docs/Program.htm#Installer_uiAccess">UIA version of AutoHotkey</a> will be possible. Unlike normal debugging, there are some limitations. Please check them <a href=#about-uia-version-of-autohotkey>here</a>.<br />
    If you don't know about UIA, you don't need to worry about this setting.<br />
    <strong>default: <code>false</code><strong>
    </td>
</tr>
</table>

# Attach mode
**This mode has the same [limitations](#about-uia-version-of-autohotkey) as when using `useUIAVersion` of `launch` mode. Also, it cannot be attached to the UIA version of AutoHotkey.**

The following settings are exactly the same as in launch mode.
* `hostname`
* `port`
* `maxChildren`
* `openFileOnExit`
* `useIntelliSenseInDebugging`
* `usePerfTips`
* `useDebugDirective`
* `useAutoJumpToError`

The following are not supported in `attach` mode.
* `runtimeArgs`
* `runtimeArgs_v1`
* `runtimeArgs_v2`
* `args`
* `env`
* `useUIAVersion`

The following are settings for `attach` mode only. Some of them have the same name as `launch` mode, but the meaning may be slightly different.
<table>
<tr>
    <th>Name</th>
    <th>Type</th>
    <th>Description</th>
</tr>
<tr>
    <td>request</td>
    <td>string</td>
    <td>Specify <code>"attach"</code>.</td>
</tr>
<tr>
    <td>runtime</td>
    <td>string</td>
    <td>
        The path to AutoHotkey.exe to run the script to attach to the <code>program</code>.
    </td>
</tr>
<tr>
    <td>program</td>
    <td>string</td>
    <td>
        The path of the script file you want to attach.<br />
        If omitted, you can select a script to attach from the list of AutoHotkey scripts that are already running.
    </td>
</tr>
<tr>
    <td>stopOnEntry</td>
    <td>string</td>
    <td>
        If <code>true</code>, it will break immediately after attach.<br />
        <strong>default: <code>false</code></strong>
    </td>
</tr>
</table>