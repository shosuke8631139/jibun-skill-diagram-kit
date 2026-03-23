---
name: diagram-haru
description: ハル向けパーソナル図解。AI・ツール・仕組みを「全体像→やさしい言葉→自分のビジネスでの使い方」まで落とすHTMLを生成する。ハルちゃん・さくら・みらいちゃんの会話形式。「パーソナル図解」「ハル図解」「Haru図解」「自分用図解」「zukai Haru」と依頼された際に使用する。
---

# Diagram Haru（パーソナル図解）

**読者**: 主に自分（Haru）。AIや新しいツールをビジネスに活かしたいが、概念が広がると整理が追いつかないことがある。

**ゴール**: 図解を見たあと **30秒で「仕組み・従来との違い・自分のビジネスでの使い方」** を口頭で説明でき、**すぐ行動（コード・導入・活用）** に移れる状態になること。

**キャラクター画像**: リポジトリ直下の **`zukaisukiru-kasa2/image_0.png`**（感情）と **`image_1.png`**（シチュエーション）。2048×2048、**4列×3行**スプライト。詳細・クラス名は [references/sprite-sheets.md](references/sprite-sheets.md)。

---

## 依存（参照ファイル）

| 内容 | パス |
|------|------|
| キャラの役割・セリフ・表情 | [references/character-usage.md](references/character-usage.md) |
| HTMLの骨格・配色・Lucide | [references/html-structure.md](references/html-structure.md) |
| 用語のやさしい言い換え例 | [references/term-dictionary.md](references/term-dictionary.md) |
| ページ構成の模範 | [references/exemplar.md](references/exemplar.md) |
| スプライト画像の切り出し | [references/sprite-sheets.md](references/sprite-sheets.md) |

---

## コンテキスト（ヒアリング反映）

- **自分の仕事の例**: レンタルスペース運営、物販（店舗せどり）、YouTube、AI活用・バイブコーディング。集客・運営・分析・仕組み化を日々実践。
- **つまずき例**: エージェント機能や最新AIツールの情報がバラバラで、「何ができるか／従来との違い／自分のビジネスでの使い方」がつながらない。
- **表現ルール**: 専門用語はそのまま使わずやさしい言葉に変換。最初に全体像。直感的な構造。最後は必ず **自分のビジネスへの落とし込み**。

---

## ワークフロー

### Phase 0: リサーチ（サブエージェント）

**exploreサブエージェント**で対象トピックを調査する。

```
Task({
  subagent_type: "explore",
  description: "図解トピックの調査",
  prompt: `
    以下について徹底調査してください：
    【対象】{URL または トピック名}

    調査項目：
    1. 何のための仕組みか（Why）
    2. 主要な概念・用語の一覧
    3. 「従来のやり方／従来のAI」との違いが言えるポイント
    4. 小規模ビジネス・個人運営での使い道の例（3つ以上）
    5. 公式ドキュメントや一次情報のURL

    結果は箇条書きで返してください。
  `
})
```

### Phase 1: ソース読み込み

1. URLなら `WebFetch`、ローカルならファイルを読む。
2. Phase 0 の結果と照合し、抜けを埋める。

### Phase 2: 用語翻訳表を作成

技術用語を洗い出し、**やさしい言葉**に変換する（[references/term-dictionary.md](references/term-dictionary.md) を活用）。

### Phase 3: たとえ話を3つ以上

身近な例・仕事の例・視覚的にイメージしやすい例を混ぜる。

### Phase 4: 情報の絞り込み

- **「まず押さえる3つ」**（または3つの柱）を決める。
- 全体の中での位置づけを明示する。

### Phase 5: キャラ対話を設計

| キャラ | 役割 |
|--------|------|
| **ハルちゃん** | 実践・行動。試す・業務に落とす・次の一歩。 |
| **さくら**（猫） | 初心者・疑問。「それって何？」「従来と違うの？」。 |
| **みらいちゃん**（AIロボ） | 論理・構造の説明。整理・定義・比較の言語化。 |

感情・リアクションを入れ、**導入・中盤・まとめ** に会話を配置する。詳細は [references/character-usage.md](references/character-usage.md)。

### Phase 5.5: スプライトの確認

`zukaisukiru-kasa2/` に `image_0.png` と `image_1.png` があることを確認する。HTML では [references/sprite-sheets.md](references/sprite-sheets.md) に従い、**行＝キャラ**（`.mirai-pos` / `.haru-pos` / `.sakura-pos`）、**列＝感情またはシチュ**を指定する。

- **`image_0.png`（`.img0`）** … **`.emo-happy` / `.emo-angry` / `.emo-sad` / `.emo-surprise`**（喜怒哀楽・驚き。列の意味は3キャラ共通）
- **`image_1.png`（`.img1`）** … **`.ctx1`〜`.ctx4`**（説明・作業・ひらめきなど。列ごとのニュアンスはキャラで違うので表を参照）

本文の説明・整理は **`img1` を優先**、感情の山場は **`img0`**。`img0` と `img1` は同時に付けない。

### Phase 6: HTML生成

1. Tailwind CSS CDN、Lucide（絵文字禁止）。
2. `<head>` に [references/html-structure.md](references/html-structure.md) の **`.haru-avatar`〜`.ctx4` の CSS** を含める（`output/` からの相対で `../zukaisukiru-kasa2/`）。
3. **先頭セクションに「全体像」**（1枚の図 or 3行以内の要約 + 図）。
4. 用語解説ボックス、会話、フロー図、**「自分のビジネスではこう使う」** セクションを含める。会話ブロックでは **セリフの内容に合わせて表情クラスを変える**（[references/character-usage.md](references/character-usage.md)）。

詳細は [references/html-structure.md](references/html-structure.md)。

### Phase 7: 批判的レビュー（サブエージェント）

**「新しい概念が出ると全体像がつかみにくい自分」** の視点でレビューする。

```
Task({
  subagent_type: "generalPurpose",
  description: "パーソナル図解のレビュー",
  readonly: true,
  prompt: `
    あなたは、ビジネスは回しているが新しいAIツールの説明は断片的になりがちな読者です。

    以下のHTML図解を読み、忖度なくレビューしてください：
    【HTMLファイルパス】{path}

    観点：
    1. 全体像が最初に掴めるか（30秒で説明できるか）
    2. 専門用語がやさしい言葉に落ちているか、抜けはないか
    3. 「従来との違い」が明確か
    4. 自分のビジネスでの使い方まで行動イメージがつくか
    5. 3人の会話が役割分担として自然か

    出力：
    - 致命的な問題
    - 改善すべき点
    - 良かった点
    - 総評（5段階 + 一言）
  `
})
```

### Phase 8: ブラッシュアップ

Phase 7 を反映。優先順位: 全体像 → 用語 → ビジネス落とし込み → 会話の自然さ。

### Phase 9: デプロイ（任意）

surge.sh 等で公開する場合:

1. 出力用ディレクトリに `index.html` を置く。
2. デプロイ用に `zukaisukiru-kasa2/image_0.png` と `image_1.png` を `images/` にコピーし、CSS の `url()` を `./images/...` に合わせる（または `../zukaisukiru-kasa2/` のまま階層を維持）。
3. `surge . {サブドメイン}.surge.sh`（環境に合わせて実行）。

---

## 品質チェックリスト

### 必須

- [ ] **冒頭に全体像**（一目で構造や流れが分かる）
- [ ] 専門用語は **やさしい言葉** に変換し、初出に用語解説ボックス
- [ ] **「従来／以前のやり方」との違い** が一文以上で分かる
- [ ] **「自分のビジネスでは」** セクションがあり、具体例またはチェックリストがある
- [ ] たとえ話が **3つ以上**
- [ ] ハルちゃん・さくら・みらいちゃんの **会話が導入・中盤・まとめ** にある
- [ ] **「まず押さえる3つ」**（または同等の絞り込み）がある
- [ ] コードを出す場合は、その前に **日本語で「何をするか」** を書く

### デザイン

- [ ] Lucide のみ（絵文字禁止）
- [ ] キャラは **`.haru-avatar` + `img0` または `img1` + 行 + 列** で表示し、セリフと表情が対応している
- [ ] スマホでも読めるレスポンシブ

---

## 模範構成

[references/exemplar.md](references/exemplar.md) を参照。
