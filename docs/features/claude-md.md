---
layout: default
title: CLAUDE.md（プロジェクトの説明書）
description: CLAUDE.md の役割、置き場所、書き方のコツを説明します。
---
<p class="lead">Claude Code は会話のたびに記憶がリセットされます。CLAUDE.md は、毎回最初に読み込まれる「プロジェクトの説明書」で、ルールや前提知識を覚えさせておくためのファイルです。</p>

## まずは /init で作る

プロジェクトのフォルダで Claude Code を起動し、次を実行します。

```text
/init
```

Claude がプロジェクトを調べて、たたき台となる `CLAUDE.md` を作ってくれます。あとは自分で直していきましょう。編集は `/memory` からもできます。

## 何を書くか

```markdown
# このプロジェクトについて
- 社内勉強会の資料サイト。docs/ 以下の Markdown を GitHub Pages で公開している

# ルール
- 文章は「です・ます」調、初心者向けにやさしく書く
- 専門用語を初めて使うときは、かっこ書きで説明を添える
- 新しいページを作ったら docs/_data/nav.yml にも追加する

# よく使うコマンド
- プレビュー: cd docs && jekyll serve
```

向いている内容：ビルドやテストのコマンド、書き方のルール、フォルダ構成、「これは絶対にしない」こと。

## 置き場所と読み込まれる範囲

| 種類 | 場所 | 効く範囲 |
|---|---|---|
| ユーザー用 | `~/.claude/CLAUDE.md` | 自分のすべてのプロジェクト |
| プロジェクト用 | `./CLAUDE.md` または `./.claude/CLAUDE.md` | そのプロジェクト（Git で共有できる） |
| 個人のプロジェクト用 | `./CLAUDE.local.md` | 自分だけ・そのプロジェクトだけ（`.gitignore` に入れる） |
| 組織の管理用 | OSごとの管理フォルダ | 組織の全員（管理者が配布） |

- 複数ある場合は **すべてが合わさって** 読み込まれます。
- サブフォルダに置いた CLAUDE.md は、そのフォルダで作業するときに読み込まれます。

## 便利な書き方

### 別のファイルを取り込む（@インポート）

```markdown
詳しい書き方のルールは @docs/style-guide.md を参照
```

`@パス` と書くと、そのファイルの内容も一緒に読み込まれます。

### ファイルの種類ごとにルールを分ける（.claude/rules/）

`.claude/rules/` フォルダにルールを分けて置けます。特定のファイルを扱うときだけ読み込むように設定でき、CLAUDE.md を短く保てます。

### AGENTS.md がある場合

他のAIツール用の `AGENTS.md` があるプロジェクトでは、CLAUDE.md がなければ Claude Code はそれを読みます。両方を使う場合は CLAUDE.md の中で `@AGENTS.md` と取り込むのが簡単です。

## 自動メモリ（auto memory）

CLAUDE.md は「自分で書く」説明書ですが、Claude Code には **Claude が自分でメモを取る** 自動メモリもあります。あなたが訂正したことや好みを覚え、次の会話で活かします。`/memory` でオン・オフや内容の確認ができます。

## コツ

- **200行以内**を目安に短く。長い資料はスキルに分ける。
- 同じ注意を2回したら、会話で言うのではなく CLAUDE.md に書き足す。
- 「必ず守らせたい」ことは CLAUDE.md ではなく[フック]({{ '/features/hooks.html' | relative_url }})で強制する。

参考：[公式「How Claude remembers your project」](https://code.claude.com/docs/ja/memory)
