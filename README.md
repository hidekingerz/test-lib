# use-claude-repository-template

Claude Code を利用するリポジトリ用のテンプレートです。GitHub の `Use this template` から新規リポジトリを作成し、必要に応じて中身を書き換えて使ってください。

## 含まれるもの

- `.devcontainer/` — Node 24 ベースの devcontainer 定義。Claude Code CLI（`@anthropic-ai/claude-code`）と VS Code 拡張をプリインストール。
- `.claude/`
  - `settings.json` — 言語（日本語）、よく使う plugin、`statusLine`、`Stop` フック、安全側の `permissions.allow` / `deny`。
  - `statusline.sh` — モデル / コンテキスト / バーン率 / 日次・週次・月次トークン量を表示するステータスライン。
  - `commands/` — `/commit-push`, `/pr-create`, `/sync-main`, `/review-self`, `/new-branch`。
- `CLAUDE.md` — プロジェクト規約・コマンド・構成を Claude へ伝えるための雛形。
- `.github/workflows/ci.yml` — Node 24 セットアップ済みの CI 雛形（lint/typecheck/test はコメントアウト状態）。

## 使い方

1. このテンプレートから新規リポジトリを作成。
2. VS Code で開き、`Reopen in Container` を実行。
3. 下記「テンプレ利用後の初期セットアップ」を一通り対応。

## テンプレ利用後の初期セットアップ

派生リポジトリで最初にやること:

- [ ] `README.md` をプロジェクト用に書き換え
- [ ] `LICENSE` を派生プロジェクトの方針に合わせて差し替え（テンプレ既定は MIT）
- [ ] `CLAUDE.md` のプレースホルダ（プロジェクト概要・ディレクトリ構成・開発コマンド）を埋める
- [ ] 言語が Node 以外なら `.devcontainer/Dockerfile` の `FROM` と `devcontainer.json` の `remoteUser` / `containerUser` を切り替え（後述）
- [ ] `.gitignore` を言語・ツールに合わせて整理（既定は Node 想定）
- [ ] `.github/workflows/ci.yml` の `lint` / `typecheck` / `test` ステップを必要に応じて有効化
- [ ] `.claude/settings.json` の `permissions` と `enabledPlugins` をプロジェクト都合で調整
- [ ] 不要な `.claude/commands/*.md` があれば削除

## 他言語に切り替える

既定では Node 24 ベース。別言語のプロジェクトとして使う場合は `.devcontainer/Dockerfile` の `FROM` を差し替え、Claude Code CLI（Node 製）を別途インストールします。

### 例: Go

```dockerfile
FROM mcr.microsoft.com/devcontainers/go:1

# Claude Code CLI は Node 製なので Node を併設
RUN apt-get update \
 && apt-get install -y --no-install-recommends nodejs npm \
 && rm -rf /var/lib/apt/lists/* \
 && npm install -g @anthropic-ai/claude-code
```

このとき `.devcontainer/devcontainer.json` の `remoteUser` / `containerUser` をイメージのデフォルトユーザーに合わせて変更してください（Go 公式イメージは `vscode`）。

### 例: Python

```dockerfile
FROM mcr.microsoft.com/devcontainers/python:3.12

RUN apt-get update \
 && apt-get install -y --no-install-recommends nodejs npm \
 && rm -rf /var/lib/apt/lists/* \
 && npm install -g @anthropic-ai/claude-code
```

### 利用可能なベースイメージ

[devcontainers/images](https://github.com/devcontainers/images) を参照。

## スラッシュコマンド

| コマンド         | 用途                                                             |
| ---------------- | ---------------------------------------------------------------- |
| `/commit-push`   | 変更を分析しコミットメッセージを作成して commit & push           |
| `/pr-create`     | 現ブランチから GitHub PR を作成                                  |
| `/sync-main`     | デフォルトブランチを最新化して現ブランチへ取り込み               |
| `/review-self`   | 現ブランチの差分をセルフレビュー（重要度付きで指摘）             |
| `/new-branch`    | 命名規約（`feat/` `fix/` 等）に沿ったブランチを作成              |
