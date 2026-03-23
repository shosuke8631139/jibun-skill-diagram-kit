# 模範となるページ構成（Diagram Haru）

## 成功パターンの流れ

```
1. ヘッダー（タイトル + サブタイトル）
2. 【必須】全体像（1図 or フロー or 3行要約）
3. 【必須】まず押さえる3つ
4. 用語解説ボックス（最初に出る難しめの言葉）
5. 本編セクション（会話を挟みながら）
6. 【必須】従来との違い（表 or ビフォーアフター図）
7. 【必須】自分のビジネスでは（例・チェックリスト・次の一歩）
8. まとめ会話（ハル・さくら・みらい）
9. （任意）フローティング目次
```

---

## 30秒説明のための「まとめ会話」例

みらいちゃんが **一文定義**、さくらが **感情**、ハルちゃんが **次の行動** を言うと締まる。

```html
<div class="flex items-start gap-4 mb-6">
  <div class="haru-avatar img1 ctx1 mirai-pos" role="img" aria-label="みらいちゃん（説明・明るい）"></div>
  <div class="char-bubble bubble-mirai flex-1">
    <p class="text-lg">
      <span class="font-bold text-cyan-800">みらいちゃん:</span><br>
      まとめると、これは「〇〇を△△するための仕組み」だよ。昔は□□だったけど、今は◇◇できるのが一番の違い。
    </p>
  </div>
</div>

<div class="flex items-start gap-4 mb-6">
  <div class="haru-avatar img0 emo-happy sakura-pos" role="img" aria-label="さくら（喜び・スッキリ）"></div>
  <div class="char-bubble bubble-sakura flex-1">
    <p class="text-lg">
      <span class="font-bold text-pink-800">さくら:</span><br>
      なるほど…「違い」がはっきりしたにゃ。さっきまでモヤモヤしてた。
    </p>
  </div>
</div>

<div class="flex items-start gap-4 mb-6">
  <div class="haru-avatar img1 ctx4 haru-pos" role="img" aria-label="ハルちゃん（次の一歩・前向き）"></div>
  <div class="char-bubble bubble-haru flex-1">
    <p class="text-lg">
      <span class="font-bold text-rose-800">ハルちゃん:</span><br>
      わたしは明日、〇〇を実際に1回だけ試す。うまくいったら店の□□に広げよう。
    </p>
  </div>
</div>
```

※ `<head>` 内に [html-structure.md](html-structure.md) の `.haru-avatar` 〜 `.ctx4` までの CSS を含める。パスは `output/` からの相対で `../zukaisukiru-kasa2/`。

---

## 従来との違い（表の例）

```html
<div class="overflow-x-auto my-6">
  <table class="min-w-full text-left border-collapse">
    <thead>
      <tr class="bg-slate-100">
        <th class="p-3 border">くらべる軸</th>
        <th class="p-3 border">従来（以前）</th>
        <th class="p-3 border">今回のトピック</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td class="p-3 border font-medium">誰が決める？</td>
        <td class="p-3 border text-slate-600">…</td>
        <td class="p-3 border text-slate-800">…</td>
      </tr>
    </tbody>
  </table>
</div>
```

---

## 品質チェック（作成後）

- [ ] 全体像セクションだけ読んで **筋が通るか**
- [ ] 「従来との違い」が **一言で言えるか**
- [ ] 「自分のビジネスでは」に **明日試せる一歩** があるか
- [ ] 3人のセリフが **役割と矛盾していないか**
- [ ] 各キャラの行（`mirai-pos` / `haru-pos` / `sakura-pos`）が正しく、**セリフの感情**に合わせて `img0`（`emo-*`）と `img1`（`ctx*`）を使い分けているか
