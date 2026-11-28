# 業界マップ

業界のバリューチェーンと主要企業の決算・沿革・事業領域を見るための自分用 PWA。
業界ごとのデータは `web/data/<業界>.js`（IT・通信メディアほか）。

```
web/
  index.html            アプリ本体（データも index.html 内の C オブジェクトに含む）
  manifest.webmanifest  ホーム画面に追加したときの名前・アイコン
  sw.js                 オフライン用キャッシュ
  icons/                アイコン
.github/workflows/pages.yml  main に push すると GitHub Pages へ自動公開
```

## 公開と iPhone への追加

1. Settings → Pages → Build and deployment → Source を **GitHub Actions** にする（初回のみ）
2. main に push すると数分で `https://okazawayu.github.io/map/` に反映される
3. iPhone の Safari で上記 URL を開き、共有ボタン →「ホーム画面に追加」

## データを更新するとき

- 企業データは `web/data/<業界>.js` にある。業界の層構成は `IMAP.ind`、企業は `IMAP.c`（1社＝1エントリ）。新しい業界は data にファイルを足し、`index.html` と `sw.js` の読み込みリストに追加する
- 数値は決算短信・決算発表の通期実績。出典は各社の `src` に記載
- `sw.js` の `CACHE` の版数（`itmap-v1`）を上げると、端末側のキャッシュも確実に入れ替わる

## 注意

- 無料プランの GitHub Pages は公開リポジトリが必要。メモ欄の内容は各端末のブラウザ内にだけ保存され、リポジトリには含まれない
