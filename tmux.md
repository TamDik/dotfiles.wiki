* `set -g prefix C-s`

## Note
初回ではtpmのインストールが行われていないので，`PREFIX-I`(大文字の`I`)でインストールする必要がある．

## Mapping
| bind          | effect               | general          |
| ------------- | -------------------- | ---------------- |
| `<prefix>C-l` | send-keys 'C-l'      | `C-l`            |
| `M-d`         | デタッチ             | `<prefix>d`      |
| `M-c`         | ウィンドウ作成       | `<prefix>c`      |
| `M-j`         | 前のウィンドウに移動 | `<prefix>p`      |
| `M-k`         | 次のウィンドウに移動 | `<prefix>n`      |
| `M-C`         | セッション作成       | `tmux`           |
| `M-l`         | 次のセッションに移動 | switch-client -n |
| `M-h`         | 前のセッションに移動 | switch-client -p |
| `M-v`         | ウィンドウ水平分割   | `<prefix>%`      |
| `M-s`         | ウィンドウ垂直分割   | `<prefix>"`      |
| `M-x`         | ペイン終了           | `<prefix>x`      |
| `M-Up`        | リサイズ上           | resize-pane -U 1 |
| `M-Down`      | リサイズ下           | resize-pane -D 1 |
| `M-Left`      | リサイズ左           | resize-pane -L 1 |
| `M-Right`     | リサイズ右           | resize-pane -R 1 |
| `M-4`         | セッション名変更     | `<prefix>$`      |
| `M-,`         | ウィンドウ名変更     | `<prefix>,`      |

## Plugin
### [tmux-plugins/tpm](https://github.com/tmux-plugins/tpm)
プラグインマネージャー

### [tpm/tpm]('~/repos/github.com/tmux-plugins/tpm/tpm')
tmux と vim の画面移動を同一キーで行うことを可能にする。
* `<ctrl-h>` => 左に移動
* `<ctrl-j>` => 下に移動
* `<ctrl-k>` => 上に移動
* `<ctrl-l>` => 右に移動
* `<ctrl-\>` => 前の分割に移動
