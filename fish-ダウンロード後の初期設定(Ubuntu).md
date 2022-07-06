### 設定
1. 導入されているコマンドに対するオプション補完情報を更新
```sh
fish_update_completions
```
2. デフォルトシェルを`fish`に変更
```
sudo vi /etc/shells   #  末尾に`/usr/bin/fish`を追加されているかを確認、されていなければ追加
chsh -s /usr/bin/fish  # `/etc/sehlls`で追加されていたpath に変更
```

### 参考
* https://dev.classmethod.jp/articles/fish-shell-life/#toc-6