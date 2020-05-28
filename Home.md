## Install
```sh
git clone https://github.com/TamDik/dotfiles.git
cd dotfiles

# $DOTFILES を変更したい場合
# export DOTFILES=~/path/to/dotfiles

./setup.sh
```
`$DOTFILES` で指定されたパスにディレクトリが作成され、そこにキャッシュやヒストリのファイルなどが保存される。
`$DOTFILES` とリモーロリポジトリが一致している場合の動作は保証できない。
`$DOTFILES` のデフォルト値は `~/dotfiles` だが、変更したい場合には、`./setup.sh` を実行する前に `export` する。
(`zshenv` などに手動で追記しなくても、`./setup` が自動的に書き換えてくれる。)

## Requirements
* zsh
    * `chsh -s $(which zsh)`
* neovim
    * [github](https://github.com/neovim/neovim) or [releases page](https://github.com/neovim/neovim/releases/)
* 表示を適切にするためのフォント
    * [nerd-fonts](https://github.com/ryanoasis/nerd-fonts/blob/master/readme.md#font-installation)

## wiki
* [zsh](https://github.com/TamDik/dotfiles/wiki/zsh)
* [vim](https://github.com/TamDik/dotfiles/wiki/vim)
* [tmux](https://github.com/TamDik/dotfiles/wiki/tmux)
