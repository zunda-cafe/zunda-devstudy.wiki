# こんなときどうする?? を逆引き形式で紹介します

### `feature`ブランチで開発中だが `develop`の方が先にするんでしまった!
### `develop`ブランチに他の`feature`からのPRが取り込まれたので追従したい!

```console
# git co develop
# git pull origin develop
# git co feature-xxx
# git rebase develop
```

### `.gitignore`に追加したが、そのファイルが既にpushされてしまっている!

```console
# git rm --cache 
# git add .
# git commt -m 'delete unmanaged file.'
```