**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Meta-variable) / ja

デバッガアダプタはAutoHotkeyよりも有用な情報を持つ場合があります。メタ変数はその情報へアクセスするための変数のことを指します。

以下の機能で利用できます。

* [ウォッチ式](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Watch-expression.ja)
* [ログポイント](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Log-point.ja)
* [PerfTips](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/PerfTips.ja)
* [デバッグディレクティブ](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Debug-directive.ja)
    * [ブレークポイントディレクティブ](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Breakpoint-directive.ja)
    * [アウトプットディレクティブ](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Output-directive.ja)
    * [クリアコンソールディレクティブ](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/ClearConsole-directive.ja)

<br />
<table>
<tr>
    <th>メタ変数名</th>
    <th>型名</th>
    <th>説明</th>
</tr>
<tr>
    <td><code>hitCount</code></td>
    <td><i>number</i></td>
    <td>
        現在のブレークポイントがヒットした回数。<br />
        <br />
        <i><strong>ヒント:</strong> ヒットとはブレークポイントに到達することを指します。ヒットした場合、ブレークポイントの種類や条件へのマッチの結果に関わらず無条件にカウントされます。また、紐づけられたブレークポイントが削除されるとカウントはリセットされます。</i><br />
    </td>
</tr>
<tr>
    <td>
        <code>elapsedTime_ns</code><br />
        <code>elapsedTime_ms</code><br />
        <code>elapsedTime_s</code>
    </td>
    <td><i>number</i></td>
    <td>
        <blockquote><i><strong>注意:</strong> デバッグアダプタの処理を含めた経過時間であるため、この値はあまり正確ではありません。処理時間の傾向を確認する程度の使い方を想定しています。</a>
<i></blockquote>
        <br />
        デバッグの開始または再開から現在までの経過時間。<br />
        <br />
        <i><strong>ヒント:</strong> 変数名の末尾は単位を表し、<code>ns</code>はナノ秒、<code>ms</code>はミリ秒、<code>s</code>は秒を表します。</i>
    </td>
</tr>
<tr>
    <td><code>now</code></td>
    <td><i>string</i></td>
    <td>
        現在の時間を表す<code>YYYY-MM-DD HH:mm:ss.msec</code>形式の文字列。
    </td>
</tr>
<tr>
    <td>
        <code>variableCategories</code>
    </td>
    <td>object</td>
    <td>
        <a href="https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Data-inspection.ja">データインスペクション</a>のツリーデータを表すオブジェクト。<br />
        <br />
        <i><strong>ヒント:</strong> この値はデバッグ構成の<code>variableCategories</code>属性によって変わります。</i>
    </td>
</tr>
<tr>
    <td><code>callstack</code></td>
    <td><i>array</i></td>
    <td>
        以下のフィールドを持つオブジェクトからなる配列です。このオブジェクトはコールスタック内の各サブルーチンの情報を持ちます。<br />
        <br />
        <table>
        <tr>
            <th>フィールド名</th>
            <th>型名</th>
            <th>説明</th>
        </tr>
        <tr>
            <td><code>name</code></td>
            <td><i>string</i></td>
            <td>
                サブルーチンの名前を表す文字列。
            </td>
        </tr>
        <tr>
            <td><code>path</code></td>
            <td><i>string</i></td>
            <td>サブルーチンが定義されているファイルの絶対パス。</td>
        </tr>
        <tr>
            <td><code>line</code></td>
            <td><i>number</i></td>
            <td>現在の実行位置を表す行番号（1ベース）。</td>
        </tr>
        </table>
    </td>
</tr>
<tr>
    <td><code>subroutineNames</code></td>
    <td><i>array</i></td>
    <td>
        コールスタックに含まれているサブルーチンの名前からなる配列。
    </td>
</tr>
<tr>
    <td><code>thisSubroutine</code></td>
    <td><i>array</i></td>
    <td>
        現在のサブルーチンの名前を表す文字列。<br />
        <br />
        <i><strong>ヒント:</strong> <code>subroutineNames[1]</code>と同じ意味を持ちます。</i>
    </td>
</tr>
</table>