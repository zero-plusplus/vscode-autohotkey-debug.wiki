# インストール方法

## 1. VSCodeのインストール
既にインストールしている場合はこの手順をスキップできます。

[VSCodeの公式サイト(en)](https://code.visualstudio.com/)からインストーラをダウンロードし、インストールしてください。`1.49.0`以上のバージョンである必要がありますが、基本的に最新のバージョンをインストールすることをおすすめします。

## 2. AutoHotkeyのインストール
既にインストールしている場合はこの手順をスキップできます。ただし、インストーラを使用していない場合は別途設定が必要になる場合があります。

[公式サイト(en)](https://www.autohotkey.com/)からインストーラをダウンロードし、インストールしてください。

> **注意: AutoHotkeyはその性質上セキュリティソフトに誤検知されることがあります。その場合インストールするかどうかは自身で判断してください。1つ前のバージョンであればユーザによる誤検知の情報により警告フラグが解除されていることもあるかもしれません。**

## 3. AutoHotkey言語をサポートする拡張機能のインストール

**この拡張機能は単体では機能しません。** 他の拡張機能が必要です。既にインストールしている場合はこの手順をスキップできます。

具体的には以下の言語IDをサポートする拡張機能をインストールする必要があります。ただし、AutoHotkey言語をサポートしているならば、ほぼ必ずこれらの言語IDをサポートしているため、あまり意識する必要はありません。[言語ID(en)](https://code.visualstudio.com/docs/languages/identifiers)と拡張子は異なるということだけ覚えておきましょう。

  * ahk
  * ahk2
  * ah2

## 4. vscode-autohotkey-debugをインストールする

以下のいずれかの方法でインストールできます。基本的にVSCode上で完結する1.または2.の方法をおすすめします。

1. VSCode上のアクティビティバーにある拡張機能ビュー(`Ctrl + Shift + X`)を開き、`@id:zero-plusplus.vscode-autohotkey-debug`と入力し出てきた拡張機能をインストール
2. コマンドパレット(`Ctrl + P`)を開き、テキストボックスに`ext install zero-plusplus.vscode-autohotkey-debug`を入力する
3. [マーケットプレイス(en)](https://marketplace.visualstudio.com/items?itemName=zero-plusplus.vscode-autohotkey-debug)からインストール。またはvsixをダウンロードしてインストール

ㅤ
---
---
ㅤ

[前 (ホーム)](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Home.ja)

[次 (使い方)](https://github.com/zero-plusplus/vscode-autohotkey-debug/wiki/Usage.ja)
