## 設定変更
* 以下の2ファイルを下記のコードブロックと同様にする

### ~/.config/fish/functions/fish_prompt.fish
```bash
function fish_prompt
    test $SSH_TTY
    and printf (set_color red)$USER(set_color brwhite)'@'(set_color yellow)(prompt_hostname)' '
    test $USER = 'root'
    and echo (set_color red)"#"

    # Main
    echo -n (set_color cyan)(prompt_pwd) (set_color red)'❯'(set_color yellow)'❯'(set_color green)'❯ '
end
```

### ~/.config/fish/config.fish
```bash
function fish_prompt
    test $SSH_TTY
    and printf (set_color red)$USER(set_color brwhite)'@'(set_color yellow)(prompt_hostname)' '
    test $USER = 'root'
    and echo (set_color red)"#"

    # Main
    echo -n -s "$USER" @ (prompt_hostname) ' ' (set_color $color_cwd) (prompt_pwd) (set_color normal) "$suffix "

    # Git
    set last_status $status
    printf '%s ' (__fish_git_prompt)
    set_color normal
end
```


[参考文献](https://qiita.com/mom0tomo/items/b593c0e98c1eea70a114)