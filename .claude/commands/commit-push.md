---
description: 変更内容を分析してコミットメッセージを作成し、commit して push する
allowed-tools: Bash(git add:*), Bash(git status), Bash(git diff:*), Bash(git log:*), Bash(git commit:*), Bash(git push), Bash(git push:*), Bash(git rev-parse:*), Bash(git branch:*)
---

現在のワーキングツリーの変更を確認し、適切なコミットメッセージで commit して push してください。

手順:

1. 並列で次を実行して状況を把握する:
   - `git status`
   - `git diff`（unstaged）
   - `git diff --staged`（staged）
   - `git log -10 --oneline`（このリポジトリのコミットスタイルを確認）
2. 変更内容の "なぜ" を要約したコミットメッセージを下書きする。
   - 1行目は Conventional Commits（`feat:` / `fix:` / `refactor:` / `docs:` / `chore:` 等）。
   - 必要なら本文を 1〜3 行で続ける。
   - リポジトリ既存のスタイル（言語・口調）に合わせる。
3. 関連ファイルを `git add` する（`-A` や `.` ではなくファイル指定を優先）。`.env` 等の秘密情報を含むファイルがある場合はユーザーに確認する。
4. HEREDOC で commit メッセージを渡してコミット。Co-Authored-By 行を末尾に付ける。
5. リモート追跡が無い場合は `-u origin <branch>`、ある場合は単に `git push`。
6. 最後に `git status` で結果を確認し、ユーザーへ「コミットメッセージ」「push 先」「PR 作成リンク（あれば）」を簡潔に報告する。

注意:
- 変更が無い場合は空コミットを作らず、その旨を伝えて終了。
- pre-commit フックが落ちたら、原因を直して **新しいコミット** を作る（`--amend` しない）。
- main / master への直 push は、ユーザーに確認してから実行する。
