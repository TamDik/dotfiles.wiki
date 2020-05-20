* [Alias](#alias)
    * [Normal Alias](#normal-alias)
    * [Abbrev Alias](#abbrev-alias)
    * [Extension](#extension)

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
