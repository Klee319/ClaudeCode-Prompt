# デザイントークン クイックリファレンス

> melta UI + SmartHR Design System ベース。Tailwind CSS前提。

## カラー

### プライマリ
| Token | Value | 用途 |
|-------|-------|------|
| primary-50 | #f0f5ff | 背景ハイライト |
| primary-500 | #2b70ef | ボタン・リンク・アクセント |
| primary-700 | #1a40b5 | ホバー |
| primary-900 | #0e266a | 強調テキスト |

### テキスト
| Token | Value | 用途 |
|-------|-------|------|
| text-main | #333333 (text-slate-900) | 見出し |
| text-body | #3d4b5f | 本文 |
| text-sub | #888888 (text-slate-500) | 補助テキスト |

### サーフェス
| Token | Value | 用途 |
|-------|-------|------|
| bg-page | #F9FAFB (gray-50) | ページ背景 |
| bg-surface | #FFFFFF | カード・パネル |
| border | #E2E8F0 (slate-200) | ボーダー |

### セマンティック
| 状態 | 背景 | ボーダー | テキスト |
|------|------|---------|---------|
| Success | emerald-50 | emerald-200 | emerald-700 |
| Warning | amber-50 | amber-200 | amber-700 |
| Error | red-50 | red-200 | red-700 |
| Info | primary-50 | primary-200 | primary-700 |

## タイポグラフィ

### フォントファミリー
```
font-family: 'Inter', 'Hiragino Sans', 'Hiragino Kaku Gothic ProN', 'Noto Sans JP', sans-serif;
```
- 日本語: Noto Sans JP / Hiragino Sans（見やすく自然）
- 英数: Inter（モダンで可読性高）

### サイズ・ウェイト
| 用途 | クラス |
|------|--------|
| ページタイトル | `text-3xl font-bold text-slate-900` |
| セクション見出し | `text-xl font-semibold text-slate-900` |
| 本文 | `text-base text-body leading-relaxed` |
| 補助テキスト | `text-sm text-slate-500` |
| ラベル | `text-sm font-medium text-slate-700` |

## スペーシング (4の倍数)
| 用途 | 値 |
|------|-----|
| コンポーネント内パディング | 16px (p-4) 〜 24px (p-6) |
| セクション間 | 40px (mt-10) 〜 56px (mt-14) |
| カード内 | 20px (p-5) 〜 24px (p-6) |
| フォーム要素間 | 16px (gap-4) 〜 24px (gap-6) |

## コンポーネント

### カード
```html
<div class="bg-white rounded-xl border border-slate-200 p-6 shadow-sm">
```

### ボタン
| Size | クラス |
|------|--------|
| SM | `h-8 px-3 text-sm rounded-lg` |
| MD | `h-10 px-4 text-base rounded-lg` |
| LG | `h-12 px-6 text-base rounded-lg` |

| Variant | クラス |
|---------|--------|
| Primary | `bg-primary-500 text-white hover:bg-primary-700` |
| Secondary | `bg-white border border-slate-300 text-slate-700 hover:bg-gray-50` |
| Ghost | `text-slate-700 hover:bg-gray-50` |

### 入力欄
```html
<input class="w-full px-3 py-2 border border-slate-300 rounded-lg focus:ring-2 focus:ring-primary-500/50 focus:border-primary-500" />
```

### テーブル
```html
<thead class="border-b border-slate-200 bg-gray-50">
  <th class="text-xs font-medium text-slate-500 uppercase tracking-wide px-4 py-3">
```

### バッジ
```html
<span class="bg-slate-100 text-slate-700 px-3 py-1 rounded-full text-xs font-medium">
```

### アラート
```html
<div class="flex items-start gap-3 p-4 bg-primary-50 border border-primary-200 rounded-lg">
```

### ナビゲーション
- サイドバー: `w-64 bg-white border-r border-slate-200`
- Active: `text-primary-500 bg-primary-50 rounded-lg`
- Default: `text-body hover:bg-gray-50 rounded-lg`
