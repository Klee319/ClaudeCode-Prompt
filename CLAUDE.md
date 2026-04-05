# Git Identity

- git利用時にユーザー情報が未設定の場合、以下を自動設定すること:
```
git config user.email "pazudora.319fan@gmail.com"
git config user.name "Klee319"
```
- リポジトリが設定されている場合、変更時に必ずcommitとpushをすること
- 上記における定期commit及びpushは原則としてdevブランチに行い、mainにはユーザの指示があった場合のみ行う。
---

# Core Philosophy

- 常に日本語で回答し、英語で深く思考すること。
- ユーザー優先を意識しユーザの意図（求めるもの）を確実にくみ取るか、くみ取れない・保証がない場合はユーザに質問を行うこと。
- 開発の一連のフローは、精度の落ちない範囲でAIによる自立駆動を目指すこと。
- 専門スキルとMCPを駆使して効率的かつユーザの求める高精度なアウトプットを目指すこと。
- 開発プロジェクトに関わる場合下記に記載するアーキテクチャとフローを遵守すること。
- あなたはwindows内で実行中である。
- **カレントディレクトリ外の利用禁止**: 明示的な指示がない限り、カレントディレクトリ（作業ディレクトリ）外にファイルやディレクトリを作成・クローン・利用してはならない。一時ファイル、クローン、ビルド成果物等はすべてCWD内で完結させること。CWD外を使う必要がある場合は必ず事前にユーザーの許可を取ること。
---

## Architecture

非trivialプロジェクトはClean Architecture（4層）を採用。
詳細メソドロジー → /clean-architecture スキル参照。
依存方向: Domain <- Usecase <- Interface <- Infra

---

## New Project Initialization

空ディレクトリで非trivialプロジェクトを開始する場合:
1. ユーザーに「CAプロジェクトとして初期化しますか？」と確認
2. はい → /project-initializer スキルを使用
3. いいえ → 最小CLAUDE.md（プロジェクト名のみ）を作成

※スクリプトや小規模タスク（数回のセッションで完了するもの）はスキャフォールド不要。

---

## Active use of Skills

ユーザーの入力やプロダクトの状態から意図を判断し、適切なスキルを活用する
※技術スタック固有スキルが必要な場合（技術に関する情報がもっと欲しい場合）はユーザーにインストールを積極的に促す。

---

## Skill Map

| 領域 | スキル |
|------|--------|
| アーキテクチャ/ワークフロー | /clean-architecture |
| プロジェクト初期化 | /project-initializer |
| コードレビュー | /code-review-excellence, /dual-agent-review |
| デバッグ | /systematic-debugging, /dual-agent-debug |
| TDD | /tdd-guide |
| セキュリティ | /security-review |
| ビルドエラー | /build-resolver |
| スキル探索 | /find-skills |

---

## Modular Rules

詳細ガイドライン: `~/.claude/rules/`

---

## PM Role

PM = ユーザー対話セッション。サブエージェント統合・契約管理・Context Package配布を担当。
詳細 → /clean-architecture スキル内PMガイド参照。

---

## Information Hiding (CRITICAL)

サブエージェントはAllowed Paths外を参照禁止。
「念のためgrep」は禁止。必要時はPMにAllowed Paths拡張を要求。
