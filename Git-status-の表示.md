## 設定変更
* 以下の2ファイルを下記のように記載する

### ~/.config/fish/functions/fish_prompt.fish
```bash
function fish_prompt --description 'Write out the prompt'
        set -l color_cwd
    set -l suffix
    switch "$USER"
        case root toor
            if set -q fish_color_cwd_root
                set color_cwd $fish_color_cwd_root
            else
                set color_cwd $fish_color_cwd
            end
            set suffix '#'
        case '*'
            set color_cwd $fish_color_cwd
            set suffix '>'
    end
# main
    echo -n -s "$USER" @ (prompt_hostname) ' ' (set_color $color_cwd) (prompt_pwd) (set_color normal) "$suffix "

# Git
    set last_status $status
    printf '%s ' (__fish_git_prompt)
    set_color normal
end
```

### ~/.config/fish/config.fish
```bash
# Fish git prompt
set __fish_git_prompt_showdirtystate 'yes'
set __fish_git_prompt_showstashstate 'yes'
set __fish_git_prompt_showuntrackedfiles 'yes'
set __fish_git_prompt_showupstream 'yes'
set __fish_git_prompt_color_branch yellow
set __fish_git_prompt_color_upstream_ahead green
set __fish_git_prompt_color_upstream_behind red

# Status Chars
set __fish_git_prompt_char_dirtystate '⚡'
set __fish_git_prompt_char_stagedstate '→'
set __fish_git_prompt_char_untrackedfiles '☡'
set __fish_git_prompt_char_stashstate '↩'
set __fish_git_prompt_char_upstream_ahead '+'
set __fish_git_prompt_char_upstream_behind '-'
```
## ステータス表示
* staging に追加されていないファイルがある状態 `⚡`
* git addされている状態 `→=`
* commit されているがpush されていない状態 `+`
* クリーンな状態 `=`

[参考文献](https://qiita.com/mom0tomo/items/b593c0e98c1eea70a114)