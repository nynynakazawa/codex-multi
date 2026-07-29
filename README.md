# codex-multi

Codex CLI を複数アカウントで使い分けるためのラッパー生成ツール。

`codexb`、`codexc` のようなコマンドを追加すると、それぞれが別アカウントの Codex として動きます。既存の `~/.codex` の認証には触らないので、デスクトップアプリと IDE 拡張は今まで通りのアカウントのままです。

シェルスクリプト 1 ファイル。依存なし。macOS / Linux、zsh / bash 対応。

## なぜ必要か

Codex は CLI・デスクトップアプリ・IDE 拡張がすべて `~/.codex/auth.json` を共有しています。どこか 1 箇所でログインし直すと全部つられて切り替わるため、複数アカウントを持っていても実質どれか 1 つしか使えません。

`codex-multi` は `CODEX_HOME` を差し替えたコマンドを作ることで、この制約を回避します。

## インストール

```bash
curl -fsSL https://raw.githubusercontent.com/nynynakazawa/codex-multi/main/codex-multi -o /tmp/codex-multi && bash /tmp/codex-multi add codexb
```

ダウンロードから PATH 設定、ブラウザ認証までこの 1 コマンドで完了します。認証画面では、今使っているのとは別のアカウントでサインインしてください。

## 使い方

```bash
codexb                      # 追加したアカウントで Codex を起動
codex                       # 素の codex は元のアカウントのまま
codex-multi all             # どのコマンドがどのアカウントか一覧
codex-multi add codexc      # アカウントを増やす
codex-multi delete codexb   # 撤去（PATH の追記も元に戻る）
```

`codexb` は透過ラッパーなので、`codex` のサブコマンドとオプションはすべてそのまま使えます。

```bash
codexb exec "テストを直して"
codexb resume --last
```

## 複数アカウントの同時実行

アカウントごとにコマンドが分かれているため、**同時に走らせられます**。レート制限は各アカウントに別々に乗ります。

```bash
codexb exec "APIのテストを直して" &
codexc exec "READMEを更新して" &
wait
```

`AGENTS.md` に書いておくと、Codex 自身がサブエージェントを起動するときにアカウントを振り分けられます。

```markdown
## 並列実行

独立したタスクを同時に走らせるときは、アカウントごとに別コマンドを使う。

- `codexb exec "<タスク>"`
- `codexc exec "<タスク>"`

同じファイルや同じ作業ツリーを触るタスクは直列にする。
```

## コマンド

### 管理コマンド

| コマンド | 説明 |
|---|---|
| `codex-multi all` | 登録済みコマンドとログイン状態の一覧 |
| `codex-multi add <名前>` | コマンドを作成し、ブラウザ認証を実行 |
| `codex-multi delete <名前>` | コマンド・専用ホーム・PATH 追記を撤去 |
| `codex-multi login <名前>` | ログインし直す |
| `codex-multi logout <名前>` | そのアカウントだけログアウト |
| `codex-multi which <名前>` | そのアカウントの `CODEX_HOME` を表示 |
| `codex-multi help` | ヘルプ |

`all` は `list` / `ls`、`delete` は `remove` / `rm` でも同じです。

### オプション

管理コマンドに付けられます。位置は任意です。

| オプション | 説明 |
|---|---|
| `--yes` / `-y` | `delete` の確認プロンプトを省略 |
| `--no-login` | `add` で認証をスキップ（あとで `login` する） |
| `--device` | ブラウザを開かずワンタイムコードで認証（SSH 先など） |
| `--no-exec` | `add` の最後にシェルを起動し直さない |

### 環境変数

| 変数 | 既定値 | 説明 |
|---|---|---|
| `CODEX_MULTI_BIN` | `~/bin` | コマンドの設置先 |
| `CODEX_MULTI_ROOT` | `~/.codex-homes` | 各アカウントの `CODEX_HOME` の置き場所 |

## 仕組み

Codex は認証情報の場所を `CODEX_HOME`（既定 `~/.codex`）で決めています。これを別ディレクトリに向けると `auth.json` も別になります。

```
$ CODEX_HOME=/tmp/empty codex login status
Not logged in
```

GUI アプリはシェルの環境変数を継承しないため、CLI 側だけを専用コマンドに逃がせばデスクトップアプリは影響を受けません。

| 入口 | CODEX_HOME |
|---|---|
| デスクトップアプリ / IDE 拡張 / 素の `codex` | `~/.codex` |
| `codexb` | `~/.codex-homes/codexb` |
| `codexc` | `~/.codex-homes/codexc` |

`codexb` も `codexc` も実体は同じ `codex-multi` ファイルへの symlink で、`$0` を見てどのアカウントかを判断します。

### 共有される設定

`AGENTS.md`、`skills/`、`rules/`、`prompts/` は `~/.codex` から symlink されるので、どのアカウントでも同じものが使えます。

`config.toml` は初回にコピーされ、以後は独立します。プロジェクトの承認履歴がアカウント間で漏れないようにするためです。

会話履歴（`sessions/`）、`plugins/`、キャッシュ類は共有されません。

## 注意点

- `OPENAI_API_KEY` / `CODEX_API_KEY` / `CODEX_ACCESS_TOKEN` が設定されていると `auth.json` より優先されるため、追加アカウントのログインが無視されます。起動時に警告が出ます
- 同じアカウントで大量に並列実行するとレート制限に当たります。並列度はアカウント数までを目安に
- 対応シェルは zsh / bash です。それ以外は PATH の追記を手動で行うよう案内が出ます

## 関連

Claude Code 向けの同じ仕組み: [claude-multi](https://github.com/nynynakazawa/claude-multi)

## ライセンス

MIT
