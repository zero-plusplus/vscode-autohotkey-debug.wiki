**This mode has the same [[limitations|About-Uia-Version]] as when using `useUIAVersion` of `launch` mode. Also, it cannot be attached to the UIA version of AutoHotkey.**

The following settings are exactly the same as in [[Launch mode]].
* `hostname`
* `port`
* `maxChildren`
* `openFileOnExit`
* `useIntelliSenseInDebugging`
* `usePerfTips`
* `useDebugDirective`
* `useAutoJumpToError`
* `useOutputDebug`
* `useAnnounce`
* `useLoadedScripts`
* `skipFiles`
* `skipFunctions`
* `extends`
* `variableCategories`

The following are not supported in `attach` mode.
* `runtimeArgs`
* `runtimeArgs_v1`
* `runtimeArgs_v2`
* `cwd`
* `args`
* `env`
* `useUIAVersion`

The following are settings for `attach` mode only. Some of them have the same name as [[launch mode]], but the meaning may be slightly different.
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