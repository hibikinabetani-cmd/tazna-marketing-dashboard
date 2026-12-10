# tazna マーケティングダッシュボード：更新ルール

## 週次更新（「ダッシュボード更新して」）で必ず残すもの

深掘りインサイトは、週次で作り直すデータとは別に保存している。週次更新では次の3つを消さない・書き換えない。

1. `insights.enc.json`：深掘りの本文。ダッシュボードと同じパスワードで暗号化（AES-GCM / PBKDF2-SHA256 / 210,000回）。週次更新では触らない。
2. `index.html` の `KEEP:insights` で囲まれた部分（4か所）
   - CSS：`/* KEEP:insights */` 〜 `/* /KEEP:insights */`
   - ③コンテンツ（`<section id="contents">`）の一番下：`<div id="ct-insights"></div>`
   - `<script>` ブロック：`<!-- KEEP:insights -->` 〜 `<!-- /KEEP:insights -->`（`window.__loadInsights` を定義）
   - パスワードゲートの `tryOpen` 内、`window.__boot(data);` の直後：`if(window.__loadInsights) window.__loadInsights(pw);`
3. 表示の仕様：③コンテンツタブの一番下に、閉じたトグル（`<details>`、open属性なし）で表示する。

`index.html` を一から作り直す場合も、上の4か所を同じ位置に入れ直す。更新後は、パスワードを入れて③コンテンツの一番下にトグルが出ることを確かめる（`fetch` を使うため、`file://` ではなく `python3 -m http.server` などで開いて確認する）。

## 深掘りを追加・修正するとき

- `insights.enc.json` を復号すると `{"items":[…]}` になっている。新しい深掘りは `items` に追加する（新しいものを先頭に）。既存の項目は、依頼がない限り消さない。
- 各項目の形式：`{id, title, period, as_of, blocks:[…]}`。`blocks` の種類は `summary`（items: 文字列の配列）、`h`、`p`、`note`（text）、`ul`（items: `[太字, 本文]` の配列）、`table`（cols, rows, 任意で cls。cls に `heat` を入れると「n (xx%)」のセルが割合に応じて色付く）。セル内の改行は `\n`。
- 暗号化し直すときは、salt と iv を毎回新しく作る。
