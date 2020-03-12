# git・GitHub の使い方

- git を使った事がない方向けに，git クライアントとして[GitHub Desktop](https://desktop.github.com)を使ったgitの最小限の使い方を解説します．
    - GitHub Desktop は低機能で初心者が触るのに向いている＆環境構築がログインだけで済むので詳しくない方にオススメです．
- git の使い方が分かる方はご自由なクライアント・CLI をお使いください．
    - (ちなみにNSTomoSはForkを使っています．)

## 初回のみ必要な操作

1. GitHubのアカウントを作成．
    - 公開しても大丈夫な名前・メールアドレスでアカウントを作成．
1. Collaborators 権限を持っていない場合はこのリポジトリをFork．
1. GitHub Desktop をインストール．
    - https://desktop.github.com からダウンロードしてインストール．
1. GitHub Desktop を起動し，GitHub のアカウントでログイン．
1. DCS_Wiki を cloneする．(clone: ローカルにデータをダウンロードする事)
    - Your repositories に DCS_Wiki が存在する場合は "Clone UserName/DCS_wiki" ボタンから clone するディレクトリを選択してClone
    - ない場合は"Clone a repository from the internet" から URL と clone するディレクトリを選択して Clone

## 編集毎の操作

1. リポジトリのフォルダを開いて，お好みのテキストエディタで編集する(&イメージを追加する等)
1. 編集に最小限のまとまりが出来たら，GitHub Desktop に戻り，commit する．(commit: 編集の最小単位．commitの列がbranch)
    - Changes に先程の編集がリストアップされ，チェックボックスにチェックが入っている事を確認する．
    - 左下の"Summary (required)"のテキストボックス に編集の内容を記入し，"Commit to hogehoge" を押す．
        - 編集内容は日本語でOKです．
1. 2.3. を繰り返して編集する
1. 一つないし複数のcommitが溜まり，公開したくなったら，push する．(push: GitHub上にbranchをupすること)
    - 全ての編集がcommitされていると，"No local changes"が表示されているはずなので，その下の "Publish Branch" を押す．(push)
