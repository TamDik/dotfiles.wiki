# dotfiles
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

## wiki
* [ZSH](https://github.com/TamDik/dotfiles/wiki/zsh)
* [VIM](https://github.com/TamDik/dotfiles/wiki/vim)
* [TMUX](https://github.com/TamDik/dotfiles/wiki/tmux)