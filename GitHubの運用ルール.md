## Issuesの書き方
* 作業を始める前にissueを作成する
* 作業内容に応じたlabelを貼る
* 担当者が決まっているものはその人をassignする
* どのmilestoneに向けての作業なのかを設定する
* ~~対応するPull requestがある場合は本文にリンクを付ける~~←Pull Request側でisuueへのリンクを書いていればissueにも反映されるようなので不要かも

## Pull requestsの書き方
* issuesのリンクを付ける
* Work In Progressパターンを用いる([キンクラのissue](https://github.com/KingdomCraft-1/KingdomCraft/issues/2)を参照)

## コミットコメントのルール
* issueとの紐づけのために、対応するissueのlabel名と番号をコメントの頭に付ける
* コミットコメントは下記形式で  

  ```
[enh #2]コミットの全体的説明  
<空白行>
- 変更内容の詳細1
- 変更内容の詳細2
- 変更内容の詳細3
  ```

  [参照]https://www.atlassian.com/ja/git/tutorial/git-basics#!commit の一番下