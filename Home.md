# dotfiles

* [Install](#install)
* [Requirements](#requirements)
* [ZSH](#zsh)
* [VIM](#vim)
    * [Normal mode](#normal-mode)
    * [Insert mode](#insert-mode)
    * [Command-line mode](#command-line-mode)
* [TMUX](#tmux)


## Install
```sh
git clone https://github.com/TamDik/dotfiles.git
cd dotfiles
./setup.sh
```
dotfiles （リモートリポジトリとは別物）が作成される場所を指定するには、`./setup.sh` を実行する前に以下をコマンドライン上で実行する。
```sh
export DOTFILES=~/path/to/dotfiles
```

## Requirements
* シェルがzshでなければ `chsh -s $(which zsh)` で変更
* 表示を適切にするために [nerd-fonts](https://github.com/ryanoasis/nerd-fonts/blob/master/readme.md#font-installation) などのフォントが必要

## ZSH
* abbrev-alias で展開しない場合は `<Ctrl+x><Space>`

## VIM
* [Plugins](https://github.com/TamDik/dotfiles/wiki/vim_plugins)

`let mapleader = "\<Space>"` 
### Normal mode
| map               | effect                      |
| ----------------- | --------------------------- |
| `<leader>ff`      | `:Files<CR>`                |
| `<leader>fb`      | `:Buffers<CR>`              |
| `<leader>fl`      | `:Lines<CR>`                |
| `<leader>ft`      | `:Tags<CR>`                 |
| `<leader>fh`      | `:History<CR>`              |
| `<leader>g`       | `:Goyo<CR>`                 |
| `<leader><Space>` | `:nohl<CR>`                 |
| `<leader>s`       | `:sp<CR>`                   |
| `<leader>v`       | `:vs<CR>`                   |
| `<leader>q`       | `:q<CR>`                    |
| `<leader>j`       | `:bprevious<CR>`            |
| `<leader>k`       | `:bnext<CR>`                |
| `<leader>a`       | `:ALEToggle<CR>`            |
| `<leader>[`       | `<Plug>(ale_previous_wrap)` |
| `<leader>]`       | `<Plug>(ale_next_wrap)`     |
| `<F5>`            | `:w<CR>:!compiler %<CR>`    |
| `nnoremap`        | `Y y$`                      |

### Insert mode
| map          | effect                                             |
| ------------ | -------------------------------------------------- |
| `jj`         | `<ESC>`                                            |
| `<F5>`       | `<ESC>:w<CR>:!compiler %<CR>`                      |
| `<tab>`      | スニペットの展開 or 次のプレースホルダーにジャンプ |
| `<C-z>`      | 前のプレースホルダーにジャンプ                     |
| `<c-x><c-k>` | `<plug>(fzf-complete-word)`                        |
| `<c-x><c-f>` | `<plug>(fzf-complete-path)`                        |
| `<c-x><c-l>` | `<plug>(fzf-complete-line)`                        |

### Command-line mode
| map    | effect                                           |
| ------ | ------------------------------------------------ |
| `%%`   | `getcmdtype() == ':' ? expand('%:h').'/' : '%%'` |

## TMUX