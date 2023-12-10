**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Launch-Mode) / ja

Launchモードは指定したスクリプトをデバッグする基本のモードです。

# 基本属性
<table>
<tr>
    <th>属性名</th>
    <th>型名</th>
    <th>説明</th>
</tr>
<tr>
    <td><code>name</code></td>
    <td><i>string</i></td>
    <td>
        UI上などで表示される構成の名前。どのような構成なのかが一目でわかるように名前を付けることをおすすめします。<br />
    </td>
</tr>
<tr>
    <td><code>type</code></td>
    <td><i>string</i></td>
    <td>
        値は<code>"autohotkey"</code>で固定です。<br />
        <br />
        <strong><i>ヒント:</strong> この属性は使用するデバッガアダプタのIDを指定します。そして<code>autohotkey</code>はこの拡張機能で提供されるデバッガアダプタのIDです。そのため、この属性の値は常に固定です。
    </td>
</tr>
<tr>
    <td><code>request</code></td>
    <td><i>string</i></td>
    <td>
        このモードを利用する場合、値は<code>"launch"</code>で固定です。<br />
        <br />
        <strong><i>ヒント:</strong> この値はLaunchモードでデバッグを開始することを表します。</i>
    </td>
</tr>
<tr>
    <td><code>runtime</code></td>
    <td><i>string</i></td>
    <td>
        AutoHotkeyランタイムのパス(拡張子は省略可能)を指定します。後述するように省略した場合は適切なランタイムが設定されるため、理由がない限り省略することをおすすめします。<br />
        <br />
        ■ Windowsで有効なファイル名(拡張子なし)を指定した場合<br />
        環境変数に登録されているディレクトリから値と同名(大文字小文字は区別しない)のexeファイルを検索し、見つかった場合はそのパスを設定します。見つからない場合は相対パスとして扱われます。詳しくは次の項目を見てください。<br />
        <br />
        <strong><i>ヒント:</strong> 環境変数にパスを登録しても目的のexeファイルを見つけられない場合は、環境変数の変更が反映されていない可能性があります。この問題はVSCodeの再起動やキャッシュの削除でも解決できない場合があります。その場合はPCを再起動することをおすすめします。</i><br />
        <br />
        ■ 相対パスを指定した場合<br />
        デフォルトのAutoHotkeyインストールディレクトリ(<code>C:/Program Files/AutoHotkey/</code>)からの相対パスとみなされます。<br />
        <br />
        ■ 省略した場合<br />
        次の手順で適切なランタイムを自動設定します。
        <ol>
            <li><code>runtime_v1</code>および<code>runtime_v2</code>属性が指定されている場合はその値を設定する</li>
            <li><code>program</code>属性で指定したスクリプトと同じディレクトリに同名のexeファイルが存在する場合はその実行ファイルをランタイムとして設定する</li>
            <li><a href="https://www.autohotkey.com/docs/v2/Program.htm#launcher">AutoHotkey Launcher</a>がデフォルトのAutoHotkeyインストールディレクトリに存在した場合はその機能を利用して適切なAutoHotkeyランタイムを設定します。これにより同じ拡張子を使っていても各バージョンのランタイムを自動で切り替えることができます</li>
            <li>言語IDごとに割り当てられたデフォルト値を設定します
            <ul>
                <li><code>ahk</code> - <code>"./AutoHotkey.exe"</code></li>
                <li><code>ahk2</code> - <code>"./v2/AutoHotkey.exe"</code></li>
            </ul>
            </li>
        </ol>
    </td>
</tr>
<tr>
    <td><code>runtime_v1</code><br /><code>runtime_v2</code></td>
    <td><i>string</i></td>
    <td>
        <blockquote><i><strong>注意:</strong> <code>runtime</code>属性が設定されている場合はそちらが優先されます。</i></blockquote><br />
        <code>runtime</code>属性と同じ意味を持ちますが、拡張子に割り当てられた言語IDごとにランタイムを設定するために使用します。<code>runtime_v1</code>は拡張子に割り当てられた言語IDが<code>ahk</code>の場合に使用されます。<code>runtime_v2</code>は言語IDが<code>ahk2</code>または<code>ah2</code>の場合に使用されます。<br />
        <br />
        <strong><i>ヒント:</strong> 言語IDはAutoHotkeyをサポートする別の拡張機能で定義されています。一般的にv1は<code>ahk</code>、v2では<code>ahk2</code>や<code>ah2</code>と定義される場合が多いようです。定義されている言語IDはVSCode上の各拡張機能のページにある<code>機能のコントリビューション</code>タブの<code>言語</code>セクションで確認できます。</i>
    </td>
</tr>
<tr>
    <td><code>runtimeArgs</code></td>
    <td><i>array&lt;string&gt;</i></td>
    <td>
        <blockquote><i><strong>注意:</strong> 目的がない限りこの値を設定する必要はありません。不正な値が指定された場合はデバッグを正しく開始できない可能性があります。</i></blockquote><br />
        AutoHotkeyランタイムの起動引数を設定します。各引数については公式サイト(<a href="https://www.autohotkey.com/docs/v1/Scripts.htm#cmd">v1</a> / <a href="https://www.autohotkey.com/docs/v2/Scripts.htm#cmd">v2</a>)を参考にしてください。(公式/英語)を見てください。
    </td>
</tr>
<tr>
    <td><code>runtimeArgs_v1</code><br /><code>runtimeArgs_v2</code></td>
    <td><i>array&lt;string&gt;</i></td>
    <td>
        <blockquote><i><strong>注意:</strong> <code>runtimeArgs</code>属性が設定されている場合はそちらが優先されます。</i></blockquote><br />
        <code>runtimeArgs</code>属性と同じ意味を持ちますが、<code>runtime</code>属性で指定されたAutoHotkeyランタイムのバージョンがv1の場合は<code>runtimeArgs_v1</code>を、v2の場合は<code>runtimeArgs_v2</code>の値が使用されます。
    </td>
</tr>
<tr>
    <td><code>cwd</code></td>
    <td><i>string</i></td>
    <td>
        <blockquote><i><strong>注意:</strong> この値はAutoHotkeyスクリプトに影響を与えるものであり、<code>program</code>属性などには影響を与えません。</i></blockquote>
        <br />
        現在の作業ディレクトリを表す絶対パス。<br />
        <br />
        <strong><i>ヒント:</strong> <code>cwd</code>とは<code>Current Working Directory</code>の頭文字をとったもので相対パスを絶対パスに変換するために使用されるディレクトリを指します。</i>
    </td>
</tr>
<tr>
    <td rowspan="2"><code>port</code></td>
    <td><i>number</i></td>
    <td>
        <blockquote><i><strong>注意:</strong> 問題が発生しない限りこの値を設定する必要はありません。</i></blockquote>
        <br />
        デバッガーに割り当てるポート。<br />
        指定したポートが他のツールにより使用されている場合、未使用であることが確認された別のポートを使ってデバッグを開始するかどうかを確認するダイアログが表示されます。このダイアログを表示したくない場合は未使用のポートを設定する必要があります。<br />
        <br />
        <strong><i>ヒント:</strong> VSCodeを複数起動してデバッグする場合はそれぞれに異なるポートを設定する必要があります。その場合、次で説明される文字列を指定することでデバッグ構成を変更せずにポートを自動で切り替えることができます。</i><br />
        <br />
        <strong>既定値: <code>9002</code></strong>
    </td>
</tr>
<tr>
    <td><i>string</i></td>
    <td>
        <code>"9002-9010"</code>のように<code>"start-end"</code>の形式で値を指定することで複数のポートに使用許可を与えることができます。この例では<code>9002</code>から<code>9010</code>までのポートに使用許可が与えられるため、最大8つのデバッグを同時に開始することができます。
    </td>
</tr>
<tr>
    <td><code>program</code></td>
    <td><i>string</i></td>
    <td>
        デバッグ対象となるファイルの絶対パス。省略時は現在開いているファイルが指定されます。<br />
        <br />
        <strong>既定値: <code>"${file}"</code><strong>
    </td>
</tr>
<tr>
    <td><code>args</code></td>
    <td><i>array&lt;string&gt;</i></td>
    <td><code>prgram</code>属性で指定されたスクリプトファイルに渡される引数。この値はA_Args(<a href="https://www.autohotkey.com/docs/v1/Variables.htm#Args">v1</a> / <a href="https://www.autohotkey.com/docs/v2/Variables.htm#Args">v2</a>)を使ってアクセスできます。</td>
</tr>
<tr>
    <td><code>env</code></td>
    <td><i>object</i></td>
    <td>
        スクリプト実行時にのみ適用される環境変数。この値はEnvGet(<a href="https://www.autohotkey.com/docs/v1/lib/EnvGet.htm">v1</a> / <a href="https://www.autohotkey.com/docs/v2/lib/EnvGet.htm">v2</a>)を使ってアクセスできます。
    </td>
</tr>
<tr>
    <td><code>stopOnEntry</code></td>
    <td><i>boolean</i></td>
    <td>
        <code>true</code>を指定した場合、スクリプトを実行する前にデバッグを一時停止します。<br />
        <br />
        <strong>既定値: <code>false</code><strong>
    </td>
</tr>
<tr>
    <td><code>skipFiles</code></td>
    <td><i>array</i></td>
    <td>
        <blockquote><i><strong>注意:</strong> スキップ処理は内部的にステップイン実行を繰り返します。そのため、手動でステップ実行するよりも多くの時間を必要とする場合があります。<i></blockquote>
        <br />
        スキップ対象の絶対パスおよびワイルドカードを含むパス（大文字小文字は区別しない）からなる配列を指定します。<br />
        <br />
        以下のワイルドカードが利用できます。セパレータは<code>/</code>または<code>\</code>を表します。
        <ul>
            <li><code>?</code> : セパレータを除く任意の1文字とマッチします</li>
            <li><code>*</code> : セパレータを除く0文字以上の任意の文字列とマッチします</li>
            <li><code>**</code> : 1つ以上の任意のディレクトリ階層を表します</li>
        </ul>
    </td>
</tr>
<tr>
    <td><code>skipFunctions</code></td>
    <td><i>array</i></td>
    <td>
        <blockquote><i><strong>注意:</strong> スキップ処理は内部的にステップイン実行を繰り返します。そのため、手動でステップ実行するよりも多くの時間を必要とする場合があります。<i></blockquote>
        <br />
        スキップ対象の関数・メソッド名（大文字小文字は区別しない）からなる配列を指定します。<br />
        <br />
        以下のワイルドカードが利用できます。セパレータは<code>.</code>を表します。
        <ul>
            <li><code>?</code> : セパレータを除く任意の1文字とマッチします</li>
            <li><code>*</code> : セパレータを除く0文字以上の任意の文字列とマッチします</li>
            <li><code>**</code> : 1つ以上の任意のオブジェクト階層を表します</li>
        </ul>
    </td>
</tr>
<tr>
    <td><code>maxChildren</code></td>
    <td><i>number</i></td>
    <td>
        <blockquote><i><strong>注意:</strong> 通常この値を変更する必要はありません。</i></blockquote>
        <br />
        デバッガが一度に扱える最大の要素数。これは変数やオブジェクトの要素を含めた合計数を指します。<br />
        <br />
        この値以上の要素数が存在する場合は無視されてしまうため、データベースなど大規模なデータを扱う時はこの値を変更する必要があります。ただし、扱う要素数の増加に伴いパフォーマンスが低下する可能性があることを覚えておいてください。<br />
        <br />
        <strong>既定値: <code>10000</code><strong>
    </td>
</tr>
<tr>
    <td><code>openFileOnExit</code></td>
    <td><i>string</i></td>
    <td>
        <blockquote><i><strong>注意:</strong> <code>useAutoJumpToError</code>属性が機能した場合はそちらが優先されます</i></blockquote>
        <br />
        デバッグ終了時に開くファイルの絶対パス。
    </td>
</tr>
<tr>
    <td><code>extends</code></td>
    <td><i>string</i></td>
    <td>
        <blockquote><i><strong>注意: </strong> この属性は<a href="https://code.visualstudio.com/docs/getstarted/settings#_settingsjson">settings.json</a>に記述されているデバッグ構成には対応していません。</i></blockquote>
        <br />
        指定した値が他のデバッグ構成の<code>name</code>属性と一致した場合（大文字小文字は区別しない）、その構成の各属性をデフォルト値として使用します。
    </td>
</tr>
<tr>
    <td><codE>useAutoJumpToError</code></td>
    <td><i>boolean</i></td>
    <td>
        <blockquote><i><strong>注意:</strong> <a href="https://www.autohotkey.com/docs/v1/AHKL_ChangeLog.htm#v1.1.36.00">1.1.36.00</a>より前のランタイムを使用している場合、実行中のエラーに対して機能しないことに注意してください。</i></blockquote>
        <br />
        <code>true</code>を指定した場合、デバッグ終了時にエラー発生元へカーソルをジャンプさせます。エラーが発生しなかった場合は何もしません。
</tr>
<tr>
    <td rowspan="2"><code>useAnnounce</code></td>
    <td><i>boolean</i></td>
    <td>
        <code>false</code>を指定した場合はデバッグアダプタからの通知をすべて無効にします（非推奨）。<br />
        <code>true</code>を指定した場合は下記で説明される<code>"detail"</code>と同じ意味になります。<br />
        <br />
        既定値: <code>true</code>
    </td>
</tr>
<tr>
    <td><i>string</i></td>
    <td>
        エラーレベルを表す以下の値を指定します。<br />
        <ul>
            <li><code>"error"</code> : エラー情報のみを通知します</li>
            <li><code>"detail"</code> : 使用しているランタイムのバージョンや使用しているデバッグ構成など、より多くの情報を表示します（推奨）</li>
        </ul>
</tr>
<tr>
    <td rowspan="2"><code>useLoadedScripts</code></td>
    <td><i>boolean</i></td>
    <td>
        <blockquote><i><strong>注意:</strong> <code>false</code>を指定して無効化した場合、<a href="https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Debug-directive.ja">デバッグディレクティブ</a>などの読み込んだスクリプト情報を必要とする機能も無効化されます。</i></blockquote>
        <br />
        <code>false</code>を指定した場合、<a href="https://code.visualstudio.com/docs/nodejs/nodejs-debugging#_access-loaded-scripts">Loaded Scripts</a>を無効化します（非推奨）。<br />
        <br />
        <strong>既定値: <code>true</code></strong>
    </td>
</tr>
<tr>
    <td><i>object</i></td>
    <td>
        以下の子属性を指定できます。<br />
        <br />
        <table>
        <tr>
            <th>子属性名</th>
            <th>型名</th>
            <th>説明</th>
        </tr>
        <tr>
            <td><code>scanImplicitLibrary</code></td>
            <td><i>boolean</i></td>
            <td>
                <blockquote><i><strong>注意: </strong>この子属性はv1のランタイムを使用しているときに有効です。</i></blockquote>
                <br />
                <code>false</code>を指定した場合、<a href="https://www.autohotkey.com/docs/v1/lib/_Include.htm">#Include文</a>を使用せずに利用できるライブラリを解析しなくなります。<br />
                <br />
                <strong>既定値: <code>true</code></strong>
            </td>
        </tr>
        </table>
    </td>
</tr>
</table>

# 上級者向け属性
<table>
<tr>
    <th>属性名</th>
    <th>型名</th>
    <th>説明</th>
</tr>
<tr>
    <td><code>useIntelliSenseInDebugging</code></td>
    <td><i>boolean</i></td>
    <td>
        <code>false</code>を指定した場合、<a href="https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/IntelliSense-in-debugging.ja">デバッガによるインテリセンス</a>を無効化します。<br />
        <br />
        <i><strong>ヒント:</strong> <a href="https://code.visualstudio.com/docs/editor/intellisense">インテリセンス</a>をサポートする別の拡張機能を利用している場合は無効化することをおすすめします。<i><br />
        <br />
        <strong>既定値: <code>true</code></strong>
    </td>
</tr>
<tr>
    <td rowspan="3"><code>usePerfTips</code></td>
    <td><i>boolean</i></td>
    <td>
        <code>true</code>を指定した場合、<a href="https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/PerfTips.ja">PerfTips</a>を有効化します。<br />
        <br />
        <strong>既定値: <code>false</code></strong>
    </td>
</tr>
<tr>
    <td><i>string</i></td>
    <td>
        以下で説明される<code>format</code>子属性を指定する場合と同じ意味を持ちます。
    </td>
</tr>
<tr>
    <td><i>object</i></td>
    <td>
        以下の子属性を指定できます。<br />
        <br />
        <table>
        <tr>
            <th>子属性名</th>
            <th>型名</th>
            <th>説明</th>
        </tr>
        <tr>
            <td><code>format</code></td>
            <td><i>string</i></td>
            <td>
                出力するメッセージ形式。<br />
                <a href="https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Log-point.ja">ログポイント</a>同様に変数を埋め込むことができます。詳しくは<a href="https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Log-point.ja#embedding-value">こちら</a>を見てください。<br />
                <br />
                <strong>既定値: <code>"{GetMetaVar("elapsedTime_s")}s elapsed"</code>
            </td>
        </tr>
        <tr>
            <td><code>fontColor</code></td>
            <td><i>string</i></td>
            <td>
                PerfTipsに適用する<a href="https://developer.mozilla.org/ja/docs/Web/CSS/color">CSSカラー</a>。<br />
                <br />
                <strong>既定値: <code>"gray"</code>
            </td>
        <tr>
        <tr>
            <td><code>fontStyle</code></td>
            <td><i>string</i></td>
            <td>
                PerfTipsに適用する<a href="https://developer.mozilla.org/ja/docs/Web/CSS/font-style">フォントスタイル</a>。<br />
                <br />
                <strong>既定値: <code>"italic"</code>
            </td>
        <tr>
        </table>
    </td>
</tr>
<tr>
    <td rowspan="2"><code>useDebugDirective</code></td>
    <td>boolean</td>
    <td>
        <blockquote><i><strong>注意:</strong> <code>useLoadedScripts</code>属性に<code>false</code>を指定している場合、設定に関わらずこの機能が無効化されます。また、デバッグ開始前に特定のコメントを検索する関係上、デバッグの開始が若干遅くなる可能性があることに注意してください。</i></blockquote>
        <br />
        <code>true</code>を指定した場合、<a href="https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Debug-directive">デバッグディレクティブ</a>を有効化します。<br />
        <br />
        <strong>既定値: <code>false</code></strong>
    </td>
</tr>
<tr>
    <td>object</td>
    <td>
        以下の子属性を指定できます。<br />デバッグディレクティブの各機能を個別に無効化したい場合に指定します。
        <br />
        <table>
        <tr>
            <th>子属性名</th>
            <th>型名</th>
            <th>説明</th>
        </tr>
        <tr>
            <td><code>useBreakpointDirective</code></td>
            <td><i>boolean</i></td>
            <td>
                <code>false</code>を指定した場合、<a href="https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Breakpoint-directive.ja">ブレークポイントディレクティブ</a>を無効化します。<br />
                <br />
                <strong>既定値: <code>true</code></strong>
            </td>
        </tr>
        <tr>
            <td><code>useOutputDirective</code></td>
            <td><i>boolean</i></td>
            <td>
                <code>false</code>を指定した場合、<a href="https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Output-directive.ja">アウトプットディレクティブ</a>を無効化します。<br />
                <br />
                <strong>既定値: <code>true</code></strong>
            </td>
        </tr>
        <tr>
            <td><code>useClearConsoleDirective</code></td>
            <td><i>boolean</i></td>
            <td>
                <code>false</code>を指定した場合、<a href="https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/ClearConsole-directive.ja">クリアコンソールディレクティブ</a>を無効化します。<br />
                <br />
                <strong>既定値: <code>true</code></strong>
            </td>
        </tr>
        </table>
    </td>
</tr>
<tr>
    <td><code>useUIAVersion</code></td>
    <td><i>boolean</i></td>
    <td>
        <blockquote><i><strong>注意:</strong> UIAバージョンのランタイムを使ったデバッグはいくつかの<a href="https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/About-UIA-version.ja">制限</a>が発生します。</i></blockquote>
        <br />
        ランタイムがUIAバージョン(<a href="https://www.autohotkey.com/docs/v1/Program.htm#Installer_uiAccess">v1</a> / <a href="https://www.autohotkey.com/docs/v2/Program.htm#Installer_uiAccess">v2</a>)であることをデバッガアダプタに通知します。これによりUIAバージョンのランタイムでもデバッグが可能になります。<br />
        <br />
        <strong>既定値: <code>false</code><strong>
    </td>
</tr>
<tr>
    <td rowspan=2><code>useOutputDebug</code></td>
    <td><i>boolean</i></td>
    <td>
        <code>false</code>を指定した場合、OutputDebug(<a href="https://www.autohotkey.com/docs/commands/OutputDebug.htm">v1</a> / <a href="https://www.autohotkey.com/docs/v2/lib/OutputDebug.htm">v2</a>)で出力されたメッセージをコンソールに表示しなくなります（非推奨）。<br />
        <br />
        <strong>既定値: <code>true</code>
    </td>
</tr>
<tr>
    <td><i>object</i></td>
    <td>
        以下の子属性を指定できます。<br />
        <br />
        <table>
        <tr>
            <th>子属性名</th>
            <th>型名</th>
            <th>説明</th>
        </tr>
        <tr>
            <td><code>category</code></td>
            <td><i>string</i></td>
            <td>
                メッセージの出力先を変更します。以下の値を指定します。<br />
                <ul>
                    <li><code>"stdout"</code>
                    <li><code>"stderr"</code>
                    <li><code>"console"</code>
                </ul>
                <br />
                <strong>既定値: <code>"stderr"</code></strong>
            </td>
        </tr>
        <tr>
            <td><code>useTrailingLinebreak</code></td>
            <td><i>boolean</i></td>
            <td>
                <code>true</code>を指定した場合、メッセージの末尾に改行文字を追記します。すでに改行文字が存在する場合は何もしません。<br />
                <br />
                <strong>既定値: <code>false</code></strong>
            </td>
        </tr>
        </table>
    </td>
</tr>
<tr>
    <td rowspan="2"><code>variableCategories</code></td>
    <td><i>string</i></td>
    <td>
        <code>"recommand"</code>を指定した場合、<a href="https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Data-inspection.ja">データインスペクション</a>の折り畳み可能なグループ（ここではカテゴリと呼ぶ）を<code>Local</code>、<code>Global</code>に加えて<code>Built-in Global</code>を追加した3つのカテゴリに分割します。<br />
        <br />
        <i><strong>ヒント:</strong> 自分で定義した変数と組み込み変数を別のカテゴリに分けることができるため、目的の変数を見つけやすくなります。<i>
    </td>
</tr>
<tr>
    <td>array</td>
    <td>
        <blockquote><i><strong>注意:</strong> この属性の指定方法は将来的に仕様が変更される可能性があります。</i></blockquote>
        <br />
        以下の子属性を持つオブジェクトからなる配列を指定します。このオブジェクトは<strong><code>カテゴリオブジェクト</code></strong>と呼び、データインスペクションに表示するカテゴリを表します。<br />
        <br />
        <table>
        <tr>
            <th>子属性名</td>
            <th>型名</td>
            <th>説明</td>
        </tr>
        <tr>
            <td><code>label</code></td>
            <td><i>string</i></td>
            <td>
                データインスペクションに表示されるカテゴリの名前。
            </td>
        </tr>
        <tr>
            <td rowspan="2"><code>source</code></td>
            <td>string</td>
            <td>
                カテゴリに表示するデータのソース元を表す以下の文字列を指定します。
                <ul>
                    <li><code>"Local"</code> : ローカル変数</li>
                    <li><code>"Global"</code> : グローバル変数</li>
                    <li><code>"Static"</code> : スタティック変数。AutoHotkey_Hを利用している場合にのみ指定できます。</li>
                </ul>
            </td>
        </tr>
        <tr>
            <td><i>array</i></td>
            <td>上記文字列からなる配列。複数のソース元を指定したい場合に使います。</td>
        </tr>
        <tr>
            <td rowspan="2"><code>hidden</code></td>
            <td>boolean</td>
            <td>
                <code>true</code>を指定した場合、このカテゴリを非表示にします。<br />
                <br />
                <strong>既定値: <code>false</code></strong>
            </td>
        </tr>
        <tr>
            <td>string</td>
            <td>
                <code>"auto"</code>を指定した場合、表示する変数がない時にカテゴリを非表示にします。
            </td>
        </tr>
        <tr>
            <td><code>noduplicate</code></td>
            <td>boolean</td>
            <td>
                <blockquote><i><strong>注意: </strong> この子属性はカテゴリオブジェクトのいずれか1つだけに定義できます。また、<code>source</code>子属性に配列が指定されている場合は機能しません。</i></blockquote>
                <br />
                <code>true</code>を指定した場合、このカテゴリ内の変数は他のカテゴリと重複しなくなります。
            </td>
        </tr>
        <tr>
            <td><code>matchers</code></td>
            <td><i>array</i></td>
            <td>
                以下の子属性を持つオブジェクトからなる配列を指定します。このオブジェクトは<strong><code>マッチャーオブジェクト</code></strong>と呼び、カテゴリ内に表示する変数のマッチング条件を表します。複数のマッチング条件が指定された場合はすべての条件を満たした場合にのみマッチしたと扱われます。<br />
                <br />
                <table>
                    <tr>
                        <th>子属性名</td>
                        <th>型名</td>
                        <th>説明</td>
                    </tr>
                    <tr>
                        <td><code>method</code></td>
                        <td><i>string</i></td>
                        <td>
                            以下の文字列を指定します。
                            <ul>
                                <li><code>"include"</code> : マッチング条件にマッチした場合、変数をカテゴリに含める</li>
                                <li><code>"exclude"</code> : マッチング条件にマッチした場合、変数をカテゴリから除外する</li>
                            </ul>
                            <br />
                            <strong>既定値: <code>"include"</code></strong>
                        </td>
                    </tr>
                    <tr>
                        <td><code>pattern</code></td>
                        <td><i>string</i></td>
                        <td>
                            マッチング条件。指定した値は<a href="https://developer.mozilla.org/ja/docs/Web/JavaScript/Guide/Regular_Expressions">JavaScriptの正規表現</a>として扱われ、変数名とマッチするかどうか判定します。
                        </td>
                    </tr>
                    <tr>
                        <td><code>ignorecase</code></td>
                        <td><i>string</i></td>
                        <td>
                            <code>true</code>を指定した場合、<code>pattern</code>子属性のマッチング時に大文字小文字を区別しなくなります。<br />
                            <br />
                            <strong>既定値: <code>false</code></strong>
                        </td>
                    </tr>
                    <tr>
                        <td><code>type</code></td>
                        <td><i>string</i></td>
                        <td>
                            <blockquote><i><strong>注意:</strong> ここでの型名とはデバッグアダプタが認識する型名を指します。この型名はデータインスペクションから確認できます。</i></blockquote>
                            <br />
                            マッチング条件。指定した値は型名として扱われ、変数の型名とマッチするかどうかを判定します。
                        </td>
                    </tr>
                    <tr>
                        <td><code>className</code></td>
                        <td><i>string</i></td>
                        <td>
                            <blockquote><i><strong>注意:</strong> ここでのクラス名とはデバッグアダプタが認識するクラス名を指します。このクラス名はデータインスペクションから確認できます。</i></blockquote>
                            <br />
                            マッチング条件。指定した値はクラス名として扱われ、変数のクラス名にマッチするかどうかを判定します。
                        </td>
                    </tr>
                    <tr>
                        <td><code>builtin</code></td>
                        <td><i>boolean</i></td>
                        <td>
                            マッチング条件。<code>true</code>を指定した場合は組み込み変数かどうかを判定します。
                        </td>
                    </tr>
                    <tr>
                        <td><code>static</code></td>
                        <td><i>boolean</i></td>
                        <td>
                            マッチング条件。<code>true</code>を指定した場合はスタティック変数かどうかを判定します。
                        </td>
                    </tr>
                </table>
            </td>
        </tr>
        </table>
    </td>
</tr>
</table>
