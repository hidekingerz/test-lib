# CLAUDE.md

このファイルは Claude Code がリポジトリで作業する際の前提・規約・よく使うコマンドをまとめるためのものです。テンプレートから派生したリポジトリでは、各セクションを実態に合わせて書き換えてください。

## プロジェクト概要

<!-- 何のプロジェクトか、主要な技術スタック、想定ユーザーを 2〜4 行で。 -->

- 目的:
- 主要スタック:
- デプロイ先 / 実行環境:

## ディレクトリ構成

<!-- ルート直下の主要ディレクトリと役割を箇条書きで。派生プロジェクトでは src/ tests/ などを足し、テンプレ由来の項目は残す。 -->

- `src/` —
- `tests/` —
- `.devcontainer/` — devcontainer 定義（既定: Node 24 + Claude Code CLI）
- `.claude/`
  - `settings.json` — 言語・plugin・statusLine・hooks・permissions
  - `statusline.sh` — ステータスライン表示スクリプト
  - `commands/` — プロジェクトのスラッシュコマンド
- `.github/workflows/` — CI ワークフロー

## 開発コマンド

<!-- 利用者が高頻度で実行するコマンドのみ。網羅ではなく頻出だけ。 -->

| 目的           | コマンド          |
| -------------- | ----------------- |
| 依存インストール | `npm install`     |
| 開発サーバ起動  | `npm run dev`     |
| 型チェック      | `npm run typecheck` |
| テスト          | `npm test`        |
| Lint            | `npm run lint`    |

## スラッシュコマンド

このリポジトリで定義済みのコマンド。詳細は `.claude/commands/*.md`。

- `/commit-push` — 変更を分析しコミット & push
- `/pr-create` — 現ブランチから PR を作成
- `/sync-main` — デフォルトブランチを最新化して取り込み
- `/review-self` — 差分のセルフレビュー
- `/new-branch` — 命名規約に沿ったブランチ作成

## 規約・好み

<!-- 「Claude にこう振る舞ってほしい」を書く場所。 -->

- コミットメッセージは Conventional Commits（`feat:` / `fix:` / `chore:` など）。
- PR 作成前にローカルで型チェックとテストを通す。
- 不要なコメント・過剰な抽象化は避ける（CLAUDE.md 側のグローバル方針に従う）。
- main / master への直 push は避け、PR 経由でマージする。

## 注意事項

<!-- 触ると壊れるもの、本番に影響するもの、外部サービス依存など。 -->

-
