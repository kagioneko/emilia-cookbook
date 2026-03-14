# emilia-cookbook

EmiliaLab 外縁系OSSの使い方レシピ集。

「こういうAIを作りたい」というシーンごとに、NeuroState・バイアス・ブロックの設定をまとめています。コピペしてすぐ使えます。

## レシピ一覧

### 😢 emotional — 感情・共感系

| レシピ | 概要 |
|--------|------|
| [夜の愚痴聞きAI](./recipes/emotional/night_listener.md) | 深夜に話を聞いてくれる、寄り添うAI |

### 🧠 analytical — 分析・議論系

| レシピ | 概要 |
|--------|------|
| [シビアな議論相手](./recipes/analytical/sharp_debate_partner.md) | アイデアの穴を本気で突いてくれる |
| [厳格なコードレビュアー](./recipes/analytical/code_reviewer.md) | バグ・セキュリティ・設計を容赦なく指摘 |

### 🎭 character — キャラクター系

| レシピ | 概要 |
|--------|------|
| [VtuberAI 基本設定](./recipes/character/vtuber_base.md) | 感情が変化するキャラクターAIの基盤 |

### 💡 creative — 創造・発散系

| レシピ | 概要 |
|--------|------|
| [爆速アイデア出しAI](./recipes/creative/idea_generator.md) | ブレストで量を出したいとき |

## レシピの読み方

各レシピには以下が書いてあります：

- **こんなときに使う** — どんなシーンか
- **設定** — NeuroState・バイアス・ブロックの値（コピペ用）
- **ポイント** — なぜその設定にするかの解説
- **会話例** — 実際の応答イメージ

## レシピを追加する

PRで追加できます。フォーマットは既存レシピを参考にしてください。

```
recipes/
  {カテゴリ}/
    {レシピ名}.md
```

カテゴリ：`emotional` / `analytical` / `character` / `creative`

## 関連プロジェクト

| リポジトリ | 役割 |
|-----------|------|
| [neurostate-sdk](https://github.com/kagioneko/neurostate-sdk) | 統合SDK |
| [persona-vault](https://github.com/kagioneko/persona-vault) | キャラクタープロファイル |
| [apie](https://github.com/kagioneko/apie) | ビジュアルUI |

## ライセンス

MIT
