# AI勉強会 資料集（GitHub Pages）

このフォルダは GitHub Pages（Jekyll）で公開される資料サイトです。

## ページやカテゴリを増やす

1. `docs/<カテゴリID>/<ページ名>.md` を作る。先頭に次を書く:
   ```
   ---
   layout: default
   title: ページのタイトル
   ---
   ```
2. `docs/_data/nav.yml` にページ（新カテゴリならカテゴリごと）を追記する。`path` は出力後の `.html` で書く。
3. トップのカテゴリ一覧・サイドバー・前後リンクは自動で更新される。

## ローカルで確認する

```bash
gem install jekyll
cd docs && jekyll serve --baseurl /ai-study-document
# http://localhost:4000/ai-study-document/ を開く
```
