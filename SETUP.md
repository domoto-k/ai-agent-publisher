# Grok Bot 初期設定手順

## 1. Grok Botを作成
1. Grokアプリまたは対応インターフェースで新しいBotを作成
2. 名前を「AI Agent Publisher」にする（変更可）
3. 説明に「AIエージェント領域の自己改善型X発信Bot」と入れる

## 2. 作業環境の準備
Botのコンピュータ上に以下のフォルダ構成を作る：

```
ai-agent-publisher/
├── BOT_ROLE.md
├── strategy.md
├── prompts/
│   ├── research.md
│   ├── write_post.md
│   ├── analyze_reactions.md
│   └── update_strategy.md
├── experiments/
├── logs/
└── memory/
```

このリポジトリのファイルをそのまま配置してください。

## 3. 基本の動かし方（1サイクル）

### Step 1: リサーチ
「prompts/research.md の指示に従って、今日のAIエージェント領域の空気を調べて」

### Step 2: 投稿作成
「strategy.md とリサーチ結果を踏まえて、prompts/write_post.md に従って投稿案を作って」

### Step 3: 投稿（人間が最終確認推奨）
投稿案を確認し、必要なら修正して投稿する。

### Step 4: 反応分析（数時間〜1日後）
「この投稿の反応を prompts/analyze_reactions.md に従って分析して」

### Step 5: 戦略更新
「分析結果を踏まえて prompts/update_strategy.md に従って strategy.md を更新して」

## 4. 運用のコツ
- 最初は「下書き確認あり」で回す
- 反応分析は投稿から6〜24時間後が目安
- strategy.md は頻繁に更新し、勝ちパターンを蓄積する
- ネガティブ反応が出たらすぐに原因を記録する

## 5. 拡張の方向性
- 定期実行（Routines）でリサーチを自動化
- 実験ログを experiments/ に体系的に残す
- 長期的な勝ちパターンを memory/ にまとめる
