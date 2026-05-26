---
description: 現ブランチから GitHub Pull Request を作成する
allowed-tools: Bash(git status), Bash(git diff:*), Bash(git log:*), Bash(git rev-parse:*), Bash(git branch:*), Bash(git push:*), Bash(gh pr create:*), Bash(gh pr view:*), Bash(gh repo view:*)
---

現在のブランチから GitHub Pull Request を作成してください。

手順:

1. 並列で次を実行して状況を把握する:
   - `git status`
   - `git rev-parse --abbrev-ref HEAD`（現ブランチ）
   - `gh repo view --json defaultBranchRef -q .defaultBranchRef.name`（ベースブランチ）
   - `git log <base>..HEAD --oneline`（このブランチで積まれたコミット）
   - `git diff <base>...HEAD`（差分の中身）
2. main / master 等のデフォルトブランチに居る場合は **PR を作らず**、ブランチを切るよう促して終了。
3. リモート追跡が無い、または未 push の差分がある場合は `git push -u origin <branch>` してから進める。
4. **すべての** コミットの差分を踏まえて PR タイトル（70 文字以内、Conventional Commits 推奨）と本文を下書き:
   - `## Summary` — 1〜3 行の箇条書きで「何を」「なぜ」
   - `## Test plan` — チェックリスト形式の動作確認項目
5. `gh pr create --title ... --body ...` を HEREDOC 経由で実行。本文末尾に
   `🤖 Generated with [Claude Code](https://claude.com/claude-code)` を付ける。
6. 作成された PR の URL をユーザーに返す。

注意:
- 既に同じブランチの PR が開いている場合は、新規作成せず既存 PR の URL を返す（`gh pr view --json url -q .url`）。
- `--no-verify` 等のフック迂回フラグは使わない。
