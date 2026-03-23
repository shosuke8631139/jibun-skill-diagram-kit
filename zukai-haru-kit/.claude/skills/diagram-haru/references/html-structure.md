# HTML構造ガイド（Diagram Haru）

## 基本方針

- **Tailwind CSS CDN** + **Lucide**（絵文字禁止）。
- 配色は **3色程度** にまとめる（例: ハル＝ローズ系、さくら＝ピンク系、みらい＝シアン系）。
- フォント: `Noto Sans JP` を推奨。

---

## ページ構成（必須の順序）

1. **ヘッダー**（タイトル + 一言サブタイトル）
2. **全体像**（このセクションは最上部。図・フロー・3行サマリのいずれか）
3. **まず押さえる3つ**
4. **用語解説**（初出のやさしい言葉）
5. **本編**（セクションカード + 会話 + 図解）
6. **従来との違い**（表または対比図）
7. **自分のビジネスでは**（具体例・チェックリスト・次の一歩）
8. **まとめ会話**（3人）
9. （任意）**目次** フローティング ― デスクトップのみ表示可

---

## 基本テンプレート

```html
<!DOCTYPE html>
<html lang="ja">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>【図解タイトル】- Haru パーソナル図解</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://unpkg.com/lucide@latest"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Noto+Sans+JP:wght@400;500;700&display=swap" rel="stylesheet">
  <style>
    :root {
      --haru: hsl(350, 70%, 45%);
      --sakura: hsl(330, 75%, 55%);
      --mirai: hsl(190, 85%, 38%);
      --header-gradient: linear-gradient(105deg, hsl(350, 70%, 45%), hsl(190, 85%, 38%));
    }
    body { font-family: 'Noto Sans JP', sans-serif; }
    .header-gradient { background: var(--header-gradient); }
    .section-card {
      background: white;
      border-radius: 1rem;
      box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.08);
      padding: 2rem;
      margin-bottom: 2rem;
    }
    .term-explain {
      background: linear-gradient(135deg, #f5f3ff 0%, #ede9fe 100%);
      border-left: 4px solid #7c3aed;
      padding: 1.5rem;
      border-radius: 0.75rem;
      margin: 1.5rem 0;
    }
    .char-bubble {
      position: relative;
      padding: 1.25rem 1.5rem;
      border-radius: 1rem;
      margin-left: 0.5rem;
    }
    .char-bubble::before {
      content: '';
      position: absolute;
      left: -10px;
      top: 18px;
      border-width: 10px;
      border-style: solid;
    }
    .bubble-haru {
      background: linear-gradient(135deg, #fff1f2 0%, #ffe4e6 100%);
      border: 2px solid #fb7185;
    }
    .bubble-haru::before { border-color: transparent #fb7185 transparent transparent; }
    .bubble-sakura {
      background: linear-gradient(135deg, #fdf2f8 0%, #fce7f3 100%);
      border: 2px solid #ec4899;
    }
    .bubble-sakura::before { border-color: transparent #ec4899 transparent transparent; }
    .bubble-mirai {
      background: linear-gradient(135deg, #ecfeff 0%, #cffafe 100%);
      border: 2px solid #06b6d4;
    }
    .bubble-mirai::before { border-color: transparent #06b6d4 transparent transparent; }
    .big-picture {
      background: linear-gradient(135deg, #f8fafc 0%, #f1f5f9 100%);
      border: 2px dashed #94a3b8;
      border-radius: 1rem;
      padding: 1.5rem;
      margin-bottom: 2rem;
    }
    .code-block {
      background: #1e293b;
      color: #e2e8f0;
      padding: 1.5rem;
      border-radius: 0.75rem;
      overflow-x: auto;
      font-size: 0.875rem;
      line-height: 1.7;
    }
    .toc {
      position: fixed;
      right: 1.5rem;
      top: 50%;
      transform: translateY(-50%);
      background: white;
      padding: 1rem;
      border-radius: 0.75rem;
      box-shadow: 0 4px 6px -1px rgba(0, 0, 0, 0.1);
      max-height: 75vh;
      overflow-y: auto;
      z-index: 50;
      font-size: 0.875rem;
    }
    @media (max-width: 1280px) { .toc { display: none; } }

    /* --- キャラスプライト（zukaisukiru-kasa2） output/*.html からの相対パス --- */
    .haru-avatar {
      width: 150px;
      height: 150px;
      border-radius: 50%;
      overflow: hidden;
      flex-shrink: 0;
      background-repeat: no-repeat;
      /* 4列×3行の等分スプライト: 1セル＝表示域に一致させる */
      background-size: 400% 300%;
      background-color: #ffffff;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.08);
    }
    .img0 { background-image: url('../zukaisukiru-kasa2/image_0.png'); }
    .img1 { background-image: url('../zukaisukiru-kasa2/image_1.png'); }
    /* 円形アバター: 枠線回避の行微調整。ハル・さくらは calc で上方向に px オフセット */
    .mirai-pos { background-position-y: 6%; }
    .haru-pos { background-position-y: calc(47% - 14px); }
    .sakura-pos { background-position-y: calc(94% - 24px); }
    .emo-happy { background-position-x: 0%; }
    .emo-angry { background-position-x: 33.333%; }
    .emo-sad { background-position-x: 66.666%; }
    .emo-surprise { background-position-x: 100%; }
    .ctx1 { background-position-x: 0%; }
    .ctx2 { background-position-x: 33.333%; }
    .ctx3 { background-position-x: 66.666%; }
    .ctx4 { background-position-x: 100%; }
  </style>
</head>
<body class="bg-slate-50">
  <header class="header-gradient text-white py-8">
    <div class="max-w-4xl mx-auto px-4">
      <h1 class="text-3xl md:text-4xl font-bold">【タイトル】</h1>
      <p class="mt-2 text-lg opacity-95">30秒で説明できるように整理したメモ</p>
    </div>
  </header>
  <main class="max-w-4xl mx-auto px-4 py-8">
    <!-- 全体像 → まず3つ → … -->
  </main>
  <script>lucide.createIcons();</script>
</body>
</html>
```

### スプライト画像のパス

- 図解HTMLを **`output/{slug}.html`** に置く前提なら、テンプレートの `../zukaisukiru-kasa2/` で問題ない。
- 単一フォルダにまとめてデプロイする場合は `image_0.png` / `image_1.png` を **`images/`** にコピーし、`.img0` / `.img1` の `url()` を `./images/...` に書き換える。
- クラス名・感情とシチュの使い分けは [sprite-sheets.md](sprite-sheets.md)。

---

## 全体像セクションの例

```html
<section class="section-card" id="big-picture">
  <div class="flex items-center gap-3 mb-4">
    <div class="w-12 h-12 bg-slate-800 rounded-xl flex items-center justify-center">
      <i data-lucide="map" class="w-6 h-6 text-white"></i>
    </div>
    <div>
      <h2 class="text-2xl font-bold text-slate-800">全体像（まずここだけ）</h2>
      <p class="text-slate-500">この後の細かい話は、全部この図のどこかを説明しているだけ</p>
    </div>
  </div>
  <div class="big-picture">
    <!-- フロー図・3つの箱・1枚の図など -->
  </div>
</section>
```

---

## 「自分のビジネスでは」セクションの例

```html
<section class="section-card" id="my-business">
  <div class="flex items-center gap-3 mb-4">
    <div class="w-12 h-12 bg-rose-100 rounded-xl flex items-center justify-center">
      <i data-lucide="briefcase" class="w-6 h-6 text-rose-600"></i>
    </div>
    <div>
      <h2 class="text-2xl font-bold text-slate-800">自分のビジネスでは</h2>
      <p class="text-slate-500">レンタルスペース・物販・YouTube・自動化のどれに当てはまるか想像して読む</p>
    </div>
  </div>
  <ul class="space-y-3">
    <li class="flex gap-2">
      <i data-lucide="check-circle" class="w-5 h-5 text-emerald-500 flex-shrink-0 mt-0.5"></i>
      <span>例：在庫や問い合わせ対応で〇〇を減らす</span>
    </li>
  </ul>
</section>
```

---

## Lucide（よく使う）

| 用途 | アイコン |
|------|----------|
| 全体像 | `map`, `layout-grid` |
| 比較 | `git-compare`, `scale` |
| 行動 | `rocket`, `list-checks` |
| 注意 | `alert-circle` |
| コード | `code` |

---

## コードブロックの前

コードを載せる直前に、必ず **「このコードがやること」** を日本語で書く（sample の `diagram-maji` と同じ方針）。
