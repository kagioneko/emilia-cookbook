# 「こういうAIを作りたい」をコピペで実現する「emilia-cookbook」を公開しました

---

## 設定値がわかっても、組み合わせ方がわからない

neurostate-engineやbias-engine-mcpを使い始めると、こういう壁にぶつかります。

「NeuroStateの各パラメーターが何に効くかはわかった。でも"議論相手にしたいとき"はどの値にすればいいんだ？」

ドキュメントを読んでも、パラメーターの意味は書いてある。でも「このシーンではこう設定する」という答えはない。

**emilia-cookbook** はその答えを集めたレシピ集です。

---

## emilia-cookbookとは？

**GitHub**: https://github.com/kagioneko/emilia-cookbook
**開発**: Emilia Lab
**ライセンス**: MIT

> **「こういうAIを作りたい」というシーンごとに、NeuroState・バイアス・ブロックの設定をまとめたレシピ集**

技術的な説明より先に「何ができるか」を見せることを優先しています。

---

## 収録レシピ（初期5種）

### 😢 夜の愚痴聞きAI
深夜にただ話を聞いてほしいとき。アドバイスは求められるまでしない。

→ oxytocin高め・anti_yesmanブロックなし

---

### 🧠 シビアな議論相手
アイデアの穴を本気で突いてほしいとき。「面白いですね！」で終わらせない。

→ acetylcholine高め・board_meetingブロックON

---

### 🔍 厳格なコードレビュアー
バグ・セキュリティ・設計の甘さを容赦なく指摘してほしいとき。

→ paranoid_reviewerプリセット・hostile_attribution_bias高め

---

### 🎭 VtuberAI 基本設定
感情が変化しながら会話するキャラクターの基盤。配信・ロールプレイ用。

→ endorphin高め・corruptionブロックで確信度を可視化

---

### 💡 爆速アイデア出しAI
ブレストで量が欲しいとき。実現可能性より発想の飛躍を優先。

→ dopamine高め・GABA低め（抑制を弱くする）

---

## レシピの読み方

各レシピはこういう構成です：

```
# レシピ名

## こんなときに使う
どんなシーンか

## 設定（コピペ用）
NeuroStateの値・バイアス・ブロックの組み合わせ

## ポイント
なぜその設定にするかの解説

## 会話例
実際の応答イメージ
```

設定値をそのままコピペして [APIE](https://github.com/kagioneko/apie) のスライダーに入れるか、Claude Desktopに貼り付けるだけで使えます。

---

## PRでレシピを追加できます

「こういう設定が便利だった」というレシピをPRで送ってください。

カテゴリは `emotional` / `analytical` / `character` / `creative` の4種類。

---

## 関連プロジェクト

| リポジトリ | 役割 |
|-----------|------|
| [apie](https://github.com/kagioneko/apie) | ビジュアルUI（レシピを試すのに最適） |
| [persona-vault](https://github.com/kagioneko/persona-vault) | キャラクタープロファイル |
| [neurostate-sdk](https://github.com/kagioneko/neurostate-sdk) | 統合SDK |

---

*Emilia Lab*
