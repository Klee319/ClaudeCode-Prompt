---
name: refined-design
description: "AI感のない洗練されたUIデザインを実現するデザインシステム。Webページ、ダッシュボード、LP、管理画面、プロトタイプ、提案用デモなどUI/デザインが必要なすべての場面で使用する。Triggers on: HTML/CSS作成、Webページ制作、UI実装、デザインカンプ、ワイヤーフレーム、デモ画面作成、LP制作、ダッシュボード構築、フロー図・技術スタック図の作成"
---

# Refined Design — AI感のない洗練されたUI

## コンセプト

**「静かだけど確かに伝わる」** — Notion、Stripe、Vercelのようなミニマルで高速なSaaSに共通する感覚。コンテンツファースト、細部に手が行き届くデザイン。

## 5つの設計原則

1. **Layered** — Background → Surface → Text/Object の3層構成
2. **Contrast** — WCAG 2.1準拠（4.5:1以上）
3. **Semantic** — 色は用途で指定（ハードコード禁止）
4. **Minimal** — 1Viewで色は3色まで。装飾は引き算
5. **Grid** — スペーシングは4の倍数

## HTML テンプレート（Tailwind CDN）

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
  tailwind.config = {
    theme: {
      extend: {
        colors: {
          primary: { 50:'#f0f5ff', 500:'#2b70ef', 700:'#1a40b5', 900:'#0e266a' },
          wf: { bg:'#FFFFFF', surface:'#F5F5F5', border:'#E0E0E0',
                text:'#333333', 'text-sub':'#888888' }
        },
        fontFamily: {
          sans: ['Inter','Hiragino Sans','Hiragino Kaku Gothic ProN','Noto Sans JP','sans-serif']
        }
      }
    }
  }
  </script>
  <style>.text-body { color: #3d4b5f; }</style>
</head>
```

## クイックリファレンス

### レイアウト
- ページ背景: `bg-gray-50 min-h-screen`
- コンテンツ幅: `max-w-7xl mx-auto px-8 py-12`
- セクション間: `mt-10`〜`mt-14`

### テキスト
- 見出し: `text-3xl font-bold text-slate-900`
- 本文: `text-base text-body leading-relaxed`
- 補助: `text-sm text-slate-500`

### コンポーネント
| 要素 | クラス |
|------|--------|
| カード | `bg-white rounded-xl border border-slate-200 p-6 shadow-sm` |
| ボタンPrimary | `h-10 px-4 bg-primary-500 text-white rounded-lg hover:bg-primary-700` |
| ボタンSecondary | `h-10 px-4 bg-white border border-slate-300 text-slate-700 hover:bg-gray-50 rounded-lg` |
| 入力欄 | `w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-primary-500/50` |
| バッジ | `bg-slate-100 text-slate-700 px-3 py-1 rounded-full text-xs font-medium` |
| テーブルヘッダ | `border-b border-slate-200 bg-gray-50 text-xs font-medium text-slate-500 uppercase` |

## 絶対禁止（AI生成パターン排除）

| 禁止 | 代替 |
|------|------|
| `text-black` | `text-slate-900` |
| `shadow-lg/2xl` | `shadow-sm` |
| カラーバー付きカード | 全周`border border-slate-200 rounded-xl` |
| `border-t-4/l-4` | `border rounded-lg` |
| グラデーション背景 | ソリッドカラー |
| 絵文字の多用 | 使わない |
| `bg-gray-300`以上 | `bg-gray-50`〜`bg-gray-200` |
| 色のみで情報伝達 | アイコン+テキスト併用 |

全禁止パターン（105項目）→ [prohibited-patterns.md](references/prohibited-patterns.md)

## 図・画像作成ルール

### アイコン・素材
- フレームワークの公式アイコンをWebから探して使用（AWS/GCP/React/Python等のロゴ）
- フリーイラスト・テンプレートは良いものがあれば積極的に使用
- **ウォーターマーク付き素材は厳禁**。著作権に最大限注意
- Lucide Icons、Heroicons等のOSSアイコンを活用

### 日本語フォント
- **必ず見やすく自然な日本語フォントを指定する**
- Web: `Noto Sans JP`, `Hiragino Sans`
- 画像生成（PIL等）: `C:/Windows/Fonts/meiryo.ttc`（Meiryo）
- matplotlibデフォルトの英語フォント放置は禁止

### 図の種類別ガイド
- **技術スタック図**: 公式ロゴアイコン + シンプルな矢印接続
- **処理フロー図**: Mermaid記法 or 矩形+矢印のシンプル構成
- **ワイヤーフレーム**: グレースケール、実データに近いプレースホルダー
- **デモスクリーンショット**: 上記デザイントークンに準拠した実装

## 詳細リファレンス

- デザイントークン全体 → [design-tokens.md](references/design-tokens.md)
- 禁止パターン全105項目 → [prohibited-patterns.md](references/prohibited-patterns.md)
