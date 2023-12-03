**言語**: [en](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Launch-Mode) / ja

指定したスクリプトをデバッグする基本のモードです。

# Basic configuration
<table>
<tr>
    <th>属性名</th>
    <th>型名</th>
    <th>説明</th>
</tr>
<tr>
    <td>name</td>
    <td>string</td>
    <td>
        UI上などで表示される構成の名前。どのような構成なのかが一目でわかるように名前を付けることをおすすめします。<br />
    </td>
</tr>
<tr>
    <td>type</td>
    <td>string</td>
    <td>
        値は<code>"autohotkey"</code>で固定です。<br />
        <br />
        <i>ヒント: この属性は使用するデバッガアダプタのIDを指定します。そして<code>autohotkey</code>はこの拡張機能で提供されるデバッガアダプタのIDです。そのため、この属性の値は常に固定です。
    </td>
</tr>
<tr>
    <td>request</td>
    <td>string</td>
    <td>
        このモードを利用する場合、値は<code>"launch"</code>で固定です。<br />
        <br />
        <i>ヒント: この値はLaunchモードでデバッグを開始することを表します。</i>
    </td>
</tr>
<tr>
    <td>runtime</td>
    <td>string</td>
    <td>
        AutoHotkeyランタイムのパス(拡張子は省略可能)を指定します。後述するように省略した場合は適切なランタイムが設定されるため、理由がない限り省略することをおすすめします。<br />
        <br />
        ■ Windowsで有効なファイル名(拡張子なし)を指定した場合<br />
        環境変数に登録されているディレクトリから値と同名(大文字小文字は区別しない)のexeファイルを検索し、見つかった場合はそのパスを設定します。<br />
        <br />
        見つからない場合は相対パスとして扱われます。詳しくは次の項目を見てください。この処理は以前のバージョンの<code>runtime</code>属性と互換性を保つための一時的な処理であり非推奨です。将来的にこの処理は削除される可能性があります。<br />
        <br />
        <i>ヒント: 環境変数にパスを登録しても目的のexeファイルを見つけられない場合は、環境変数の変更が反映されていない可能性があります。筆者の場合、VSCodeの再起動やキャッシュの削除を試してみましたが解決できず、最終的にPCを再起動することで反映されました。</i><br />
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
</table>