# ClaudeCode-Prompt

Claude Codeの挙動を制御するプロンプト集

## 構成

```
CLAUDE.md          # グローバル設定（Core Philosophy, Architecture, Skill Map等）
settings.json      # プラグイン・自動更新設定
rules/             # モジュラールール（コーディング規約, Git, セキュリティ等）
skills/            # スキル定義（CA, TDD, デバッグ, Minecraft modding等）
```

## Rules

| ファイル | 内容 |
|----------|------|
| agents.md | エージェント統合・並列/逐次実行ルール |
| coding-style.md | 不変性、ファイル構成、エラーハンドリング |
| git-workflow.md | コミットメッセージ形式、PRフロー |
| hooks.md | PreToolUse/PostToolUse/Stopフック |
| patterns.md | API応答形式、リポジトリパターン |
| performance.md | モデル選択、コンテキスト管理 |
| security.md | セキュリティチェックリスト |
| testing.md | TDD、カバレッジ要件 |

## Skills

build-resolver, clean-architecture, code-review-excellence, discord-bot, dual-agent-debug, dual-agent-review, find-skills, frontend-design, neoforge-modding, paper-plugin-dev, pdf, project-initializer, refined-design, remotion-best-practices, security-review, skill-creator, systematic-debugging, tdd-guide, vercel-react-best-practices, web-design-guidelines, web-page-inspector
