# 図解ハル（diagram-haru）原本キット

Netlify や一覧用 `index.html` などは含めず、**スキルとキャラ画像だけ**の最小セットです。このフォルダを丸ごとコピーして、別プロジェクトのルートに置けば同じように使えます。

## 含まれるもの

| パス | 内容 |
|------|------|
| `.claude/skills/diagram-haru/` | スキル本体（`SKILL.md` と `references/`） |
| `zukaisukiru-kasa2/` | スプライト画像 `image_0.png` / `image_1.png` |
| `output/` | 図解 HTML の出力先（空のときは `.gitkeep` のみ） |

## 使い方

1. **`zukai-haru-kit` フォルダ全体**をデスクトップなど好きな場所にコピーする（名前は任意で変更可）。
2. Cursor でそのフォルダをワークスペースとして開く。
3. チャットで「このトピックをパーソナル図解して」「diagram-haru で図解して」など、スキルに沿って依頼する。
4. 生成された HTML は **`output/`** に置く想定です（スキル内の `html-structure.md` の相対パス `../zukaisukiru-kasa2/` と一致させる）。

## 含めないもの（本リポジトリの他パーツ）

- `netlify.toml`、Netlify 用の設定
- 図解一覧用のルート `index.html`
- サンプル図解 HTML（必要ならエージェントに作らせるか、本リポジトリの `output/` からコピー）

## メインリポジトリと揃えたいとき

スキルやスプライトの調整を本リポジトリでしたら、`diagram-haru` フォルダや `zukaisukiru-kasa2/*.png` を、このキット側に上書きコピーすると同期できます。
