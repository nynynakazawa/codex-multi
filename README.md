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

ダウンロードから PATH 設定、認証までこの 1 コマンドで完了します。認証画面では、今使っているのとは別のアカウントでサインインしてください。ログインは既定で長持ちする設定になります（[認証](#認証)）。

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

## 認証

ログインが切れにくいように、既定で次のように設定します。

- **認証をファイルに保存する。** 各アカウントの `config.toml` に `cli_auth_credentials_store = "file"` を入れ、認証を `~/.codex-homes/<名前>/auth.json`（権限 600）に置きます。Keychain を使わないので、SSH や launchd、cron からでも読めます。Codex は使うたびにトークンを自動で更新し、その結果もこのファイルに書き戻します。
- **SSH 先ではワンタイムコードで認証する。** ブラウザを開けない環境（SSH 接続中や、画面の無い Linux）では、自動で `codex login --device-auth` を使います。事前に ChatGPT の設定（セキュリティ）でデバイスコードでのログインを有効にしてください。

ChatGPT のサインイン（Plus / Pro）には、期限を決めて発行する長期トークンがありません。Codex が使うたびに更新するので、定期的に使っていればログインは続きます。

ChatGPT Business / Enterprise では、ワークスペース管理者が発行する Codex のアクセストークンを使えます。期限は発行時に決めた期間で、その間は更新なしで動きます。`--access-token` を付けると、貼り付けたトークン（または標準入力）で認証します。

```bash
codex-multi add codexb --access-token
printenv CODEX_ACCESS_TOKEN | codex-multi login codexb --access-token
```

## コマンド

### 管理コマンド

| コマンド | 説明 |
|---|---|
| `codex-multi all` | 登録済みコマンドとログイン状態の一覧 |
| `codex-multi add <名前>` | コマンドを作成し、認証を実行（SSH 先ではワンタイムコード） |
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
| `--device` | ブラウザを開かずワンタイムコードで認証（SSH 先では自動で有効） |
| `--access-token` | Codex のアクセストークン（Business / Enterprise）で認証 |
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
