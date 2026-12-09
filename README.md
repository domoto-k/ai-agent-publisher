# AI Agent Publisher（Grok Bot設計）

AIエージェントジャンルで、Xアルゴリズムを意識した自己改善型の発信を行うGrok Botの設計一式です。

## 目的

- リアルタイムでXの空気を読む
- 会話（リプライ・引用）を生む投稿を作る
- 反応の「質」を分析する
- 戦略を継続的に更新する
- ネガティブ反応を最小化しながら成長する

## フォルダ構成

```
ai-agent-publisher/
├── README.md                 # このファイル
├── BOT_ROLE.md               # Botの役割定義
├── strategy.md               # 現在の戦略（最重要）
├── prompts/                  # 各種プロンプト
│   ├── research.md
│   ├── write_post.md
│   ├── analyze_reactions.md
│   └── update_strategy.md
├── experiments/              # 仮説と結果の記録
├── logs/                     # 投稿ログ
└── memory/                   # 長期的な学び・勝ちパターン
```

## 使い方の概要

1. Grok Botを新規作成
2. このフォルダ構成をBotの作業環境に反映
3. `strategy.md` を読み込ませてから各サイクルを回す
4. 投稿 → 反応分析 → 戦略更新 を繰り返す

詳細は `BOT_ROLE.md` と各プロンプトを参照してください。
