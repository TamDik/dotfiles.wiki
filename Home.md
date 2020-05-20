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
* zsh
    * `chsh -s $(which zsh)`
* 表示を適切にするためのフォント
    * [nerd-fonts](https://github.com/ryanoasis/nerd-fonts/blob/master/readme.md#font-installation)

## wiki
* [zsh](https://github.com/TamDik/dotfiles/wiki/zsh)
* [vim](https://github.com/TamDik/dotfiles/wiki/vim)
* [tmux](https://github.com/TamDik/dotfiles/wiki/tmux)
