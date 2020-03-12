# 編集環境構築Tips

環境構築方法諸々メモ

## ビルド方法

windows 上の Linux 仮想環境である WSL を利用したビルド方法

### WSL のセットアップ
- PowerShell を管理者権限で起動し以下のコマンドを実行して Windows を再起動
    ```
    Enable-WindowsOptionalFeature -Online -FeatureName Microsoft-Windows-Subsystem-Linux
    ```
- Microsoft Store から Ubuntu 18.04 LTS をインストール
- Ubuntu 18.04 LTS を立ち上げてWSL の username と password を設定
- アプリケーションをアップデート
    ```
    sudo apt update
    sudo apt upgrade -y
    ```
- python3 のインストール
    ```
    sudo apt install python3 -y
    ```

### 作業ディレクトリでビルド(毎回)

```bash
./auto_build.sh
```

## VSCode

VSCode を使用した編集環境の作り方をメモっておきます．

最近流行の(？)エディタです．
[DLリンク](https://code.visualstudio.com/download)からDLインストール出来ます．

### オススメプラグイン

左下の歯車マークから"Extensions"または"拡張機能"からプラグインを入れる事が出来ます．
Markdown 編集でのオススメのプラグインは以下(URLからinstallをクリックしてプラグインの導入が出来ます．)

- [Japanese Language Pack for Visual Studio Code](https://marketplace.visualstudio.com/items?itemName=MS-CEINTL.vscode-language-pack-ja)
    - 日本語化パッケージ
- [Markdown All in One](https://marketplace.visualstudio.com/items?itemName=yzhang.markdown-all-in-one)
    - Markdown を書きやすくしてくれるツール
- [Vscode Google Translate](https://marketplace.visualstudio.com/items?itemName=funkyremi.vscode-google-translate)
    - VSCode から Google 翻訳を叩ける
