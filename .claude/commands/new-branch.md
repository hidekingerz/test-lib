---
description: 作業内容に合った命名で新規ブランチを切る
argument-hint: "[作業内容の簡単な説明]"
allowed-tools: Bash(git status), Bash(git rev-parse:*), Bash(git branch:*), Bash(git checkout:*), Bash(git fetch:*), Bash(git pull:*), Bash(gh repo view:*)
---

引数 `$ARGUMENTS` の作業内容に合わせて、命名規約に沿った新規ブランチを切ってください。

手順:

1. `git status` で作業ツリーがクリーンか確認。dirty なら commit / stash を促す。
2. デフォルトブランチを特定（`gh repo view --json defaultBranchRef -q .defaultBranchRef.name`）。
3. 必要なら `git fetch origin` の後、デフォルトブランチへ移動して `git pull --ff-only`。
4. 引数から **prefix と短い slug** を組み立て、ブランチ名を提案:
   - prefix: `feat/` / `fix/` / `chore/` / `docs/` / `refactor/` / `test/` / `perf/`（内容から推測）
   - slug: 英小文字・ハイフン区切り・~50 文字以内、日本語は要約して英訳
   - 例: `feat/add-login-rate-limit`、`fix/null-deref-in-parser`
5. ユーザーに最終確認してから `git checkout -b <branch-name>`。
6. 作成後のブランチ名と「次にやること」を 1 行で報告。

注意:
- 既存ブランチと同名にならないよう、必要なら末尾に番号を付ける。
- 引数が空の場合は、何の作業をするか聞き返す。
