* [Alias](#alias)
    * [Normal Alias](#normal-alias)
    * [Abbrev Alias](#abbrev-alias)
    * [Extension](#extension)
* [fzf](#fzf)

## Alias
### Normal Alias
| alias     | effect                                     |
| --------- | ------------------------------------------ |
| `vim`     | `nvim`                                     |
| `ctags`   | ``brew` --prefix`/bin/ctags``              |
| `tmux`    | `tmux -f ${DOTFILES}/tmux/tmux.conf`       |
| `ipython` | `ipython --pylab`                          |
| `python`  | `~/opt/anaconda3/bin/python3`              |
| `ls`      | `ls -GF`                                   |
| `la`      | `ls -aGF`                                  |
| `ll`      | `ls -lhGF`                                 |
| `lla`     | `ls -alhGF`                                |
| `tree`    | `tree -NC -l`                              |
| `gst`     | `git status`                               |
| `gdf`     | `git diff`                                 |
| `gaa`     | `git add .`                                |
| `gcm`     | `git commit --allow-empty-message -m "$1"` |

### Abbrev Alias
* スペースキーで展開される
* 展開しない場合は `<Ctrl+x><Space>`

| abbrev alias | effect   |
| ------------ | -------- |
| `G`          | `\| grep` |
| `L`          | `\| less` |
| `M`          | `\| more` |
| `H`          | `\| head` |
| `T`          | `\| tail` |
| `A`          | `\| awk`  |
| `and`        | `\|`      |

### Extension
| extension                  | execute                       |
| -------------------------- | ----------------------------- |
| `py`                       | `~/opt/anaconda3/bin/python3` |
| `tex`, `md`                | `vim`                         |
| `png`, `jpg`, `bmp`, `pdf` | `open -a Preview`             |


## fzf
| key    | effect                                                         |
| ------ | -------------------------------------------------------------- |
| CTRL-T | Paste the selected files and directories onto the command-line |
| CTRL-R | Paste the selected command from history onto the command-line  |
| ALT-C  | cd into the selected directory                                 |

| command | effect                                                                            |
| ------- | --------------------------------------------------------------------------------- |
| frc     | `rcdir` で設定されているディレクトリ(dotfiles)内のファイルを選択し`$EDITOR`で開く |
| fts     | tmux のセッションを選択する                                                       |
| fta     | tmux のセッションを選択し、アタッチする                                           |
| fbr     | 選択したブランチにチェックアウトする                                              |
