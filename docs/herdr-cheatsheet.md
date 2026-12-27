# herdr / tmux チートシート

## 前提

- WezTerm: タブ1 = tmux、タブ2 = herdr
- prefix は tmux・herdr ともに `Ctrl+B`（別タブで使うので衝突しない）

## WezTerm

| 操作 | キー |
|---|---|
| タブ1（tmux）に切り替え | `Alt+1` |
| タブ2（herdr）に切り替え | `Alt+2` |
| 前後のタブを切り替え | `Ctrl+Tab` / `Ctrl+Shift+Tab` |
| herdr 用の新規タブを開く | `Alt+q` → `h` |
| ワークスペース選択 | `Alt+q` → `w` |
| タブ名の変更 | `Alt+q` → `,` |

leader は `Alt+q`（2 秒以内に次のキーを押す）。

## herdr（タブ2）

### 基本操作（`Ctrl+B` の後にキーを押す）

| 操作 | キー | tmux での対応 |
|---|---|---|
| 新規タブ | `c` または `Ctrl+C` | `c` / `^c` |
| 次のタブ | `n` または `Ctrl+N` | `n` / `^n` |
| 前のタブ | `p` または `Ctrl+P` | `p` / `^p` |
| タブ 1〜9 に移動 | `1`〜`9` | `1`〜`9` |
| ペインを左右に分割（並べる） | `v` | `\|` |
| ペインを上下に分割（重ねる） | `minus`（`-`） | `-` |
| ペインの移動 | `h` `j` `k` `l` または `Ctrl+J` `Ctrl+K` `Ctrl+L` | `h` `j` `k` `l` |
| ペインを閉じる | `x` | `x` |
| ズーム切り替え | `z` | `z` |
| コピーモード | `[` | `[` |
| ワークスペース選択 | `w` | - |
| サイドバーの表示切り替え | `b` | - |
| 設定画面 | `s` | - |
| ヘルプ（キー一覧） | `?` | `?` |
| デタッチ（herdr は動いたまま） | `q` または `d` | `d` |
| 名前変更（タブ） | `Shift+T` | `,` |

### 注意点

- herdr の既定の設定リロードは `Shift+R`（`r` は resize モード）。
- `Ctrl+B` の後の `Ctrl+...` は、`Ctrl` を押したままで動きます。tmux の `C-b C-n` と同じ感覚で使えます。
- `herdr` を起動するには、タブ2で `herdr` と入力するか、WezTerm の `Alt+q` → `h` を使います。
- デタッチした後に `herdr` を実行すると、元の画面に戻ります。

## herdr のエージェント操作（CLI）

| 操作 | コマンド |
|---|---|
| エージェント一覧 | `herdr agent list` |
| ワークスペース作成 | `herdr workspace create --cwd <path> --label <name> --focus` |
| エージェントを起動 | `herdr agent start <name> --kind opencode --pane <pane_id>` |
| エージェントに指示を送る | `herdr agent prompt <target> "<text>" --wait` |
| 出力を読む | `herdr agent read <target>` |
| 状態を確認 | `herdr agent get <target>` |
| サーバーを停止 | `herdr server stop` |
| 設定の検証 | `herdr config check` |
| 設定の反映 | `herdr server reload-config` |

- `--kind` には `opencode`、`claude`、`codex` などを指定します。
- 起動したペインがシェルのプロンプトにある必要があります。

## 設定ファイル

| ファイル | 役割 |
|---|---|
| `herdr/config.toml` | herdr の設定（`~/.config/herdr/config.toml` へシンボリックリンク） |
| `wezterm/keybinds.lua` | WezTerm のキーバインド |
| `tmux/tmux.conf` | tmux の設定 |
