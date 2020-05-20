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
* [VIM](https://github.com/TamDik/dotfiles/wiki/vim)

## TMUX