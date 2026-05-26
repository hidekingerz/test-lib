---
description: 現ブランチの差分を自分でレビューし、気になる点を指摘する
allowed-tools: Bash(git status), Bash(git diff:*), Bash(git log:*), Bash(git rev-parse:*), Bash(gh repo view:*), Read, Grep, Glob
---

現ブランチの差分（デフォルトブランチからの変更）を自分でレビューし、PR を出す前に気付きたいことを洗い出してください。

手順:

1. ベースブランチを特定（`gh repo view --json defaultBranchRef -q .defaultBranchRef.name`）。
2. `git diff <base>...HEAD` と `git log <base>..HEAD --oneline` で全体像を掴む。
3. 変更ファイルごとに以下を点検:
   - **ロジック**: 想定外のエッジケース、null/undefined、境界値、型の取り違え
   - **セキュリティ**: 入力検証、SQL/コマンドインジェクション、秘密情報の混入、XSS
   - **エラーハンドリング**: 握りつぶし、雑な fallback、未捕捉の例外
   - **整合性**: 他の呼び出し側との API/型の一致、設定や環境変数の更新漏れ
   - **テスト**: 新規ロジックに対応するテストの有無、モックの妥当性
   - **ドキュメント**: README / CLAUDE.md / コメントの更新漏れ
   - **不要物**: デバッグ用ログ、TODO、コメントアウトされたコード、未使用 import
4. 指摘は **重要度（High / Medium / Low）** を付け、ファイル:行で参照を示す。
5. 軽微な修正は提案しつつ、**勝手に書き換えない**（レビューに徹する）。

最後に「PR を出して問題ないか」の総合判断（OK / 要修正 / 要議論）を 1 行で添えてください。
