**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Attach-Mode) / ja

Attachモードはすでに実行されているAutoHotkeyスクリプトをデバッグするためのモードです。


以下の属性は[Launchモード](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Launch-Mode.ja)と共通です。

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

また、以下の属性はサポートされていません。
* `runtimeArgs`
* `runtimeArgs_v1`
* `runtimeArgs_v2`
* `cwd`
* `args`
* `env`
* `useUIAVersion`

# 基本属性
<table>
<tr>
    <th>属性名</th>
    <th>型名</th>
    <th>説明</th>
</tr>
<tr>
    <td><code>request</code></td>
    <td><i>string</i></td>
    <td>
        このモードを利用する場合、値は<code>"attach"</code>で固定です。<br />
        <br />
        <strong><i>ヒント:</strong> この値はAttachモードでデバッグを開始することを表します。</i>
    </td>
</tr>
<tr>
    <td><code>runtime</code></td>
    <td><i>string</i></td>
    <td>
      AutoHotkeyランタイムの絶対パス。Launchモードとは違って<code>program</code>属性に対してではなく、アタッチ処理を実行する内部スクリプトの起動に使われます。
    </td>
</tr>
<tr>
    <td><code>program</code></td>
    <td><i>string</i></td>
    <td>
      アタッチ対象となるファイルの絶対パス。省略した場合はすでに実行中のスクリプトのリストから選択することでアタッチを開始できます。
    </td>
</tr>
<tr>
    <td><code>stopOnEntry</code></td>
    <td><i>string</i></td>
    <td>
        <code>true</code>を指定した場合、アタッチ後すぐにスクリプトを一時停止します。<br />
        <br />
        <strong>既定値: <code>false</code></strong>
    </td>
</tr>
</table>