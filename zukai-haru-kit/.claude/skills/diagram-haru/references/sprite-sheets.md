# スプライトシート仕様（実画像準拠）

アセットはリポジトリ直下の **`zukaisukiru-kasa2/image_0.png`** と **`zukaisukiru-kasa2/image_1.png`**（同一構成が `.claude/zukaisukiru-kasa2/` にもある場合はどちらか一方に統一してよい）。

**画像サイズ**: 各 `2048×2048` px。**レイアウト**: **横4列 × 縦3行**（列は等分、行は上から **みらいちゃん → ハルちゃん → さくら**）。

---

## 2枚の役割の違い（使い分けの軸）

| ファイル | 役割 | いつ使うか |
|----------|------|------------|
| **`image_0.png`**（`.img0`） | **感情セット** | 喜怒哀楽・驚きなど、**強い感情**を出したいとき（オチ、ツッコミ、ドンデン返し）。列の意味は **3キャラ共通**。 |
| **`image_1.png`**（`.img1`） | **シチュエーションセット** | 説明・作業・ひらめきなど、**日常の会話や図解本編**。列ごとの絵柄は **キャラごとに意味が違う**（下表参照）。 |

図解では **本文の説明・整理が中心のときは `img1` を優先**し、**感情のピークや対比**では `img0` を使うとバランスがよい。

---

## 行（キャラクター）と `background-position-y`

| 行 | キャラ | クラス | `background-position-y` |
|----|--------|--------|-------------------------|
| 上 | みらいちゃん | `.mirai-pos` | `6%`（※） |
| 中央 | ハルちゃん | `.haru-pos` | `calc(47% - 14px)`（※・円内でやや上） |
| 下 | さくら | `.sakura-pos` | `calc(94% - 24px)`（※・猫の位置の微調整） |

※ **理論値**は `0% / 50% / 100%`。**円形クリップ**ではマスの境界線が縁に乗りやすいので、`output/claude-agent.html` 同様に **キャラごとに数％** セル中央寄りへずらす。顔が切れる場合は 1〜2% ずつ `0/50/100` 側へ戻す。

**ズレの原因（旧値 `12%` / `88%` と `600%×450%`）**: 等分グリッドでは `background-size: 400% 300%` とし、行の基準は **`0% / 50% / 100%`** が数学的に一致する。`600%×450%` は別用途のズーム用で、このアセットと組み合わせると顔が行から外れる。

---

## `image_0.png`（`.img0`）— 感情列（全キャラで列の意味が同じ）

列は左から **喜び → 怒り → 悲しみ → 驚き**。

| 列 | CSS（感情） | 使いどころの例 |
|----|-------------|----------------|
| 1 | `.emo-happy` | 納得、喜び、共感、明るいオチ |
| 2 | `.emo-angry` | イライラ、強い反論、ツッコミ強め |
| 3 | `.emo-sad` | 落ち込み、同情、不安を代弁 |
| 4 | `.emo-surprise` | 驚き、「えっ」「マジで」 |

**HTML 例**: ハルちゃんが驚き → `class="haru-avatar img0 emo-surprise haru-pos"`

---

## `image_1.png`（`.img1`）— シチュエーション列（列は共通だが絵の意味はキャラ別）

`background-position-x` は `img0` と同じ **0% / 33.333% / 66.666% / 100%**。クラスは **`.ctx1` … `.ctx4`**（列1〜4）。

### 列ごとの意味（実スプライトに基づく）

| 列 | クラス | みらいちゃん | ハルちゃん | さくら |
|----|--------|--------------|------------|--------|
| 1 | `.ctx1` | 明るい・通常の説明顔 | 作業中・タブレットで実践 | 寝ている・余裕なしオフ |
| 2 | `.ctx2` | 分析・観察（オブジェクトを見る） | トロフィー・達成・自信 | 喜び・甘える |
| 3 | `.ctx3` | 真剣・考え込み・腕組み思考 | 照れ・焦り・慌て | 困惑・パニック・不安 |
| 4 | `.ctx4` | 疲労・ため息 | 期待・目を輝かせる前向き | ひらめき・電球（なるほど） |

**HTML 例**: みらいちゃんが仕組みを淡々説明 → `class="haru-avatar img1 ctx1 mirai-pos"`  
**HTML 例**: さくらが初心者の不安を出す → `class="haru-avatar img1 ctx3 sakura-pos"`  
**HTML 例**: ハルちゃんが次の一歩にワクワク → `class="haru-avatar img1 ctx4 haru-pos"`

---

## CSS（コピー用・パスは `output/*.html` からの相対）

`output/` にHTMLを置く場合、`zukaisukiru-kasa2` は **1つ上の階層** なので次のように書く。

```css
.haru-avatar {
  width: 150px;
  height: 150px;
  border-radius: 50%;
  overflow: hidden;
  flex-shrink: 0;
  background-repeat: no-repeat;
  background-size: 400% 300%;
  background-color: #ffffff;
  box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
}
.img0 {
  background-image: url('../zukaisukiru-kasa2/image_0.png');
}
.img1 {
  background-image: url('../zukaisukiru-kasa2/image_1.png');
}

.mirai-pos { background-position-y: 6%; }
.haru-pos { background-position-y: calc(47% - 14px); }
.sakura-pos { background-position-y: calc(94% - 24px); }

/* image_0：感情（列の意味は全キャラ共通） */
.emo-happy { background-position-x: 0%; }
.emo-angry { background-position-x: 33.333%; }
.emo-sad { background-position-x: 66.666%; }
.emo-surprise { background-position-x: 100%; }

/* image_1：シチュエーション（列番号だけ共通。意味は上表でキャラ別に読む） */
.ctx1 { background-position-x: 0%; }
.ctx2 { background-position-x: 33.333%; }
.ctx3 { background-position-x: 66.666%; }
.ctx4 { background-position-x: 100%; }
```

**同じフォルダにHTMLと画像を並べる場合**（例: デプロイ用 `dist/` に `images/` へコピー）:

```css
.img0 { background-image: url('./images/image_0.png'); }
.img1 { background-image: url('./images/image_1.png'); }
```

---

## 図解内での表情ルール

1. **キャラと行を一致**: みらいのセリフは必ず `.mirai-pos`、ハルは `.haru-pos`、さくらは `.sakura-pos`。
2. **`img0` と `img1` は同時に使わない**（どちらか一方の `background-image` のみ）。
3. **説明文・定義・比較表の直前**は `img1` の `.ctx1`〜`.ctx4` で **落ち着いた〜前向き**の幅を出す。
4. **感情の山場**（驚き・怒り・爆笑オチ）は `img0` の `.emo-*`。
5. **1セリフにつき1組み合わせ**（会話が続く場合は、内容が変わるたびに表情クラスを差し替える）。
6. `aria-label` は「**キャラ名（感情またはシチュの短い説明）**」例: `aria-label="さくら（不安・パニック）"`.

---

## トラブルシュート

| 現象 | 対処 |
|------|------|
| 顔が切れる | まず `400% 300%` と行の基準を確認。さくらは **`calc(94% - 24px)`** を基準に、切れるなら `24px` を **18〜20px** に下げる。 |
| 列がずれる | 列は4等分前提。`33.333%` / `66.666%` を微調整。 |
| 画像が表示されない | `url()` の相対パスを、HTMLファイルの保存場所から見直す。`output/` 配下なら `../zukaisukiru-kasa2/`。 |
