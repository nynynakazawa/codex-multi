# codex-multi

**Codex CLI を、デスクトップアプリとは別のアカウントで使う。**

Codex は CLI・デスクトップアプリ・IDE 拡張がすべて同じ `~/.codex/auth.json` を共有しているため、どこか 1 箇所でログインし直すと全部つられて切り替わります。`codex-multi` は CLI 側だけを専用の `CODEX_HOME` に逃がし、**デスクトップアプリのアカウントを保ったまま**、別アカウント用のコマンド（`codexb`、`codexc` …）を好きなだけ作ります。

シェルスクリプト 1 ファイル。依存なし。macOS / Linux、zsh / bash 対応。

---

## インストール

コマンド 1 つで、ダウンロードから PATH 設定・ブラウザ認証まで完了します。

```bash
curl -fsSL https://raw.githubusercontent.com/nynynakazawa/codex-multi/main/codex-multi -o /tmp/codex-multi && bash /tmp/codex-multi add codexb
```

これで `codexb` というコマンドが増えます。ブラウザが開くので、**デスクトップアプリとは別のアカウント**でサインインしてください。

```bash
codexb                      # 別アカウントで Codex を起動
codex                       # 素の codex はデスクトップと同じアカウントのまま
codex-multi all             # 今どれが誰か
```

アカウントを増やしたいときは。

```bash
codex-multi add codexc
```

やめたいときは。PATH の追記まで含めて元に戻ります。

```bash
codex-multi delete codexb
```

---

## 何を解決するのか

Codex には入口が 3 つあります。

- **CLI**（ターミナルの `codex`）
- **デスクトップアプリ**（macOS では `/Applications/ChatGPT.app`、bundle id は `com.openai.codex`）
- **IDE 拡張**（VS Code の ChatGPT/Codex 拡張）

見た目は別々のアプリですが、**認証情報の置き場所は 1 つしかありません**。全部が `~/.codex/auth.json` を読んでいます。

実測で確認できる事実:

- デスクトップアプリは起動すると内部で `/Applications/ChatGPT.app/Contents/Resources/codex … app-server` という子プロセスを立ち上げ、そのプロセスが `~/.codex/sqlite/*.db` を開いている
- VS Code 拡張も同様に自前の `codex app-server` を起動し、同じ `~/.codex` を見ている

つまり **どこか 1 つでログインし直すと、3 つ全部が一緒に切り替わります**。

Claude はここが違い、Claude Code(CLI) と Claude Desktop で認証ストアが最初から別物なので、意識しなくても別アカウントで併存できます。Codex はそうなっていません。

### 実務で何が痛いか

会社アカウントと個人アカウント（あるいは検証用アカウント）を両方持っていると、こうなります。

- CLI で会社アカウントに入り直す → デスクトップアプリも会社アカウントになる。個人で開いていた会話履歴に戻れない
- 戻すためにまたログインし直す → CLI が個人に戻る。**永久にどちらか片方しか使えない**
- レート制限・使用量・課金がどちらのアカウントに乗ったのか分からなくなる
- セッション履歴（`~/.codex/sessions/`）が 2 つのアカウント分ごちゃ混ぜで溜まる

「ログインし直す」は 30 秒の作業に見えて、**一日に何度も発生すると作業の流れを壊すタイプのコスト**になります。しかもその都度どちらのアカウントで動いているか確認しないと、会社のコードを個人アカウントの枠で処理する、といった事故が起きます。

---

## 仕組み

Codex は認証情報の場所を **`CODEX_HOME` という環境変数** で決めています。既定値が `~/.codex`。

これを別のディレクトリに向ければ `auth.json` も別物になります。実測:

```
$ CODEX_HOME=/tmp/空のディレクトリ codex login status
Not logged in          # ← 本来は "Logged in using ChatGPT"
```

そして重要なのが **GUI アプリはシェルの環境変数を継承しない** という性質です。Dock やランチャーから起動したアプリは launchd 経由で立ち上がるので、`~/.zshrc` に書いた `export` は届きません。

この 2 つを組み合わせるとこうなります。

| 入口 | CODEX_HOME | アカウント |
|---|---|---|
| デスクトップアプリ / IDE 拡張 / 素の `codex` | `~/.codex`（既定のまま） | A |
| `codexb` | `~/.codex-homes/codexb` | B |
| `codexc` | `~/.codex-homes/codexc` | C |

**片方だけを動かせば、もう片方は放っておいても無傷で残ります。**

---

## コマンドリファレンス

### 管理コマンド（`codex-multi`）

追加・削除・一覧といった管理操作はすべてこちらに集約されています。

| コマンド | 説明 |
|---|---|
| `codex-multi all` | 登録済みコマンドとログイン状態の一覧。`list` / `ls` も同じ |
| `codex-multi add <名前>` | アカウント用コマンドを作成し、ブラウザ認証まで実行する |
| `codex-multi delete <名前>` | コマンド・専用ホーム・PATH 追記を撤去。`remove` / `rm` も同じ |
| `codex-multi login <名前>` | そのアカウントでログインし直す |
| `codex-multi logout <名前>` | そのアカウントだけログアウト（デスクトップは無傷） |
| `codex-multi which <名前>` | そのアカウントの `CODEX_HOME` のパスを表示 |
| `codex-multi help` | ヘルプ。引数なし・`-h`・`--help` も同じ |

### オプション

管理コマンドに付けられます。**位置は任意**（`add codexb --yes` でも `add --yes codexb` でも動きます）。

| オプション | 説明 |
|---|---|
| `--yes` / `-y` | `delete` の確認プロンプトを省略する。スクリプトから叩くとき用 |
| `--no-login` | `add` でブラウザ認証を行わない。あとで `codex-multi login <名前>` する |
| `--device` | ブラウザを開かず、ワンタイムコード方式で認証する。SSH 先など画面がない環境用 |
| `--no-exec` | `add` の最後にシェルを起動し直さない。PATH 反映は自分でやる |

### 作成されたコマンド（例: `codexb`）

**管理オプションを一切持たない、純粋な透過ラッパーです。** 引数は丸ごと `codex` に渡ります。

| コマンド | 説明 |
|---|---|
| `codexb` | そのアカウントで Codex の TUI を起動 |
| `codexb exec "…"` | `codex exec` と同じ。引数はそのまま渡る |
| `codexb resume --last` | `codex` のサブコマンド・オプションはすべて使える |
| `codexb --help` | `codex --help` が出る（ラッパーは横取りしない） |

> なぜ管理オプションを持たせないのか: `codexb --delete` のような独自フラグを足すと、`codex` 本体がいつか同名のオプションを追加したときに衝突します。**ラッパーは元のインターフェースを変えない**のが原則なので、管理は `codex-multi` 側に寄せてあります。

### 環境変数

| 変数 | 既定値 | 説明 |
|---|---|---|
| `CODEX_MULTI_BIN` | `~/bin` | コマンドの設置先 |
| `CODEX_MULTI_ROOT` | `~/.codex-homes` | 各アカウントの `CODEX_HOME` の置き場所 |

### ファイル配置

```
~/bin/codex-multi              本体（実ファイル）
~/bin/codexb                   → ~/bin/codex-multi への symlink
~/bin/codexc                   → 同上
~/.codex-homes/codexb/         codexb 専用の CODEX_HOME
    auth.json                    このアカウントの認証情報
    config.toml                  初回にコピー。以後は独立して育つ
    AGENTS.md    -> ~/.codex/AGENTS.md    （共有）
    skills       -> ~/.codex/skills       （共有）
    rules        -> ~/.codex/rules        （共有）
~/.zshrc                       PATH 追記（マーカーで囲まれたブロック）
```

`codexb` も `codexc` も実体は同じ `codex-multi` ファイルで、**起動時の `$0` を見て自分がどのアカウントかを判断します**（busybox と同じ方式）。だからアカウントを何個増やしてもファイルは 1 つのままです。

---

## `add` が実際にやること

```bash
codex-multi add codexb
```

1. 現状の一覧を表示（今どのアカウントがどこに入っているかを先に見せる）
2. 名前の衝突チェック（既存コマンド・予約語・登録済みの名前はエラーで停止）
3. 本体を `~/bin/codex-multi` にコピー
4. `~/bin/codexb` を symlink として作成
5. `~/.codex-homes/codexb/` を作り、`AGENTS.md` / `skills` / `rules` を symlink、`config.toml` をコピー
6. `~/bin` が PATH になければシェル設定にマーカー付きで追記
7. ブラウザを開いて認証
8. デスクトップ側の `auth.json` が変化していないことを実測で確認
9. PATH を反映するため新しいログインシェルを起動

---

## 設計メモ

### 事前チェックを先に全部やる

- `CODEX_MULTI_ROOT` が `~/.codex` と重ならないようにする
  → 重なると**デスクトップの認証を上書きしてしまう**。一番やってはいけない事故なので最初に止める
- `OPENAI_API_KEY` / `CODEX_API_KEY` / `CODEX_ACCESS_TOKEN` が環境にないか確認する
  → codex はこれらがあると `auth.json` より**環境変数の認証を優先する**。専用ホームでログインしても無視されるので、先に警告する

認証まわりの不具合は「なぜか別アカウントで動いている」という気づきにくい形で出ます。動かない条件を先に潰すほうが、書く手間は増えても総コストは下がります。

### 共有するかどうかは「誰の持ち物か」で決める

- **symlink するもの**: `AGENTS.md` / `skills/` / `rules/` / `prompts/`
  → 「自分の作業スタイル」であってアカウントの持ち物ではない。片方で編集したら全部に効いてほしい
- **コピーするもの**: `config.toml`
  → `[projects."/path/to/repo"]` という**承認履歴**が入っている。symlink にすると「会社アカウントで承認したディレクトリが個人アカウントでも承認済みになる」ので、初回だけコピーして以後は独立させる
- **触らないもの**: `plugins/` `sqlite/` `sessions/`
  → 実行時の状態やキャッシュ。2 つのアカウントから同時に書くと壊れうる

共有の可否を「便利かどうか」で決めるとセキュリティ境界を壊します。ユーザーの持ち物（書き方の好み、スキル）は共有してよく、アカウントの持ち物（承認、履歴、課金）は分けなければなりません。

### 壊していないことを主張ではなく実測で示す

ログインの前後で `~/.codex/auth.json` の更新時刻を比較しています。変化していなければ `OK デスクトップ側の認証は変更されていません` と表示します。「たぶん大丈夫」と言うのはタダですが、`stat` を 2 回叩くのもほぼタダで、こちらは証拠が残ります。

### PATH の反映は「新しいシェルに置き換える」

子プロセスから親シェルの PATH は変えられません。これは Unix の原則で回避方法がなく、`rehash` も PATH 自体が変わっていなければ無意味です。

そこで `add` の最後に `exec "$SHELL" -l` して、**スクリプト自身のプロセスを新しいログインシェルに置き換えます**。ユーザーから見ると「コマンドを叩き終わったら `codexb` が使えるシェルにいる」状態になります。`exit` で元のシェルに戻れます。

### 取り消せる形で設定を書く

シェル設定への追記はマーカーで囲みます。

```
# >>> codex-multi PATH >>>
export PATH="$HOME/bin:$PATH"  # codex-multi が追記（delete で除去）
# <<< codex-multi PATH <<<
```

`delete` は awk でこのブロックだけを落とします。自分が書いたものを自分で正確に消せる形にしておくのは、他人のシェル設定を触るツールの最低限の礼儀です。

### ラッパーは `"$@"` で丸ごと渡す

実行の最後はこれだけです。

```bash
exec env CODEX_HOME="$HOME_DIR" codex ${1+"$@"}
```

サブコマンドを自前で列挙して分岐すると、`codex` 本体が更新されるたびにメンテが発生します。丸ごと渡す設計にしておくと、書いた後に腐りません。`exec` にしているのはプロセスを差し替えて余計な階層を残さないためです（Ctrl-C やシグナルが素直に届く）。

---

## 応用が効く、より一般的な話

この「状態の置き場所を環境変数で切り替える」パターンは Codex 固有のものではありません。

| ツール | 切り替え手段 |
|---|---|
| git | `GIT_CONFIG_GLOBAL` |
| AWS CLI | `AWS_PROFILE` |
| kubectl | `KUBECONFIG` |
| gcloud | `CLOUDSDK_CONFIG` |
| npm | `NPM_CONFIG_USERCONFIG` |
| Codex | `CODEX_HOME` |

**「このツールの状態はどこに置かれていて、その場所は変えられるか」** を最初に調べる癖をつけると、複数アカウント・複数環境の問題はだいたいこの形で解けます。

調べ方も定型化できます。今回やったのはこれだけです。

1. `lsof -p <pid>` で、動いているアプリがどのファイルを開いているか見る
2. `strings <binary>` で、バイナリが参照している環境変数名を探す
3. 空ディレクトリを指定して実行し、状態が本当に切り替わるか実測する

ドキュメントに書いていなくても、動いているプロセスに聞けば分かります。

---

## 注意点

- `OPENAI_API_KEY` などの環境変数があると `auth.json` より優先され、専用ホームのログインが無視されます。`codex-multi` は起動時に警告を出します
- `CODEX_HOME` は認証だけでなくその配下**すべて**を切り替えます。共有したいものが増えたら本体の `SHARED_LINKS` に足してください
- デスクトップ側を別アカウントにする方向（`launchctl setenv CODEX_HOME …`）は勧めません。全 GUI アプリに影響するうえ、再起動で消えて挙動が不安定になります。**動かすのは常に CLI 側です**
- 対応シェルは zsh / bash です。それ以外は PATH の追記を手動で行うよう案内が出ます
- このツールは認証情報を読み書きしません。`codex login` を `CODEX_HOME` を差し替えて呼ぶだけで、トークンの中身には一切触れません

---

## ライセンス

MIT
