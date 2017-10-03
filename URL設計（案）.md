【参考】 [Macchinetta Server Framework (1.x) Development Guideline](https://macchinetta.github.io/server-guideline/current/ja/ImplementationAtEachLayer/ApplicationLayer.html#url)

|項番|処理名|URL|リクエスト名|HTTPメソッド|HTTPパラメータ|ハンドラメソッド|画面ID/契機ボタン|
|----|----|----|----|----|----|----|----|
|1|記事取得|/article/list|一覧表示|GET|-|list|B101|
|2|記事投稿|/article/create|フォーム表示|-|form|createForm|C101|
|3|||確認表示|POST|confirm|createConfirm|C102|
|4|||フォーム再表示|POST|redo|createRedo|C101|
|5|||新規作成|POST|-|create|投稿ボタン|
|6|記事参照|/ariticle/{id}|詳細表示|GET|-|read|B102|
|7|記事更新|/article/{id}/create|フォーム表示|-|form|updateForm|D101|
|8|||確認表示|POST|confirm|updateConfirm|D102|
|9|||フォーム再表示|POST|redo|updateRedo|D101|
|10|||新規作成|POST|-|create|修正ボタン|
|11|記事削除|/article/{id}/delete|確認表示|POST|confirm|deleteConfirm|E101|
|12|||削除|POST|-|delete|削除ボタン|
|13|ログイン|/login|フォーム表示|-|form|loginForm|A101|
|14|||ログイン|POST|-|login|ログインボタン|




