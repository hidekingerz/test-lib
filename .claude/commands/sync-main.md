---
description: デフォルトブランチを最新化し、現ブランチへ取り込む
allowed-tools: Bash(git status), Bash(git fetch:*), Bash(git rev-parse:*), Bash(git branch:*), Bash(git checkout:*), Bash(git pull:*), Bash(git merge:*), Bash(git rebase:*), Bash(gh repo view:*)
---

リモートのデフォルトブランチ（多くの場合 `main`）を最新化し、現ブランチへ取り込んでください。

手順:

1. 状況を把握:
   - `git status` — 作業ツリーがクリーンか
   - `git rev-parse --abbrev-ref HEAD` — 現ブランチ
   - `gh repo view --json defaultBranchRef -q .defaultBranchRef.name` — デフォルトブランチ名
2. 作業ツリーに未コミット変更がある場合は **進めず**、ユーザーに commit / stash の判断を仰ぐ。
3. `git fetch origin --prune` でリモートを更新。
4. 取り込み戦略をユーザーに確認（既定は **rebase**）:
   - `rebase` — 履歴が直線的になる。push 済みブランチは force-with-lease push が必要
   - `merge` — マージコミットが残る。共有ブランチで安全
5. 現ブランチがデフォルトブランチ自身なら、単に `git pull --ff-only` で済ませる。
6. それ以外は選んだ戦略で取り込み:
   - rebase: `git rebase origin/<default>` → コンフリクトがあれば停止して報告
   - merge:  `git merge --no-edit origin/<default>` → 同上
7. 完了後 `git status` と最新コミットを表示して報告。

注意:
- main / master を直接弄らない（pull --ff-only 以外しない）。
- rebase 後に `git push --force-with-lease` が必要な場合は、ユーザーに確認してから実行。
