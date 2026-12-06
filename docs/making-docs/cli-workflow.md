---
layout: default
title: パターン② CLI（Claude Code）で作る
description: Claude Code と Marp / pptx スキルで、再現性のある資料づくりをする方法
---

資料を **テキストファイル（Markdown）として書き、Claude Code に作らせて・直させて・書き出す** 方法です。最初の準備は少し必要ですが、「同じ品質の資料を何度も作る」ことに強いのが特徴です。

> 情報は 2026年12月6日時点で確認したものです。

## なぜ CLI で作るのか

- **1行単位で直せる**: 「4枚目の2行目だけ直して」が確実にできる。
- **手順を残せる**: 作り方のルール（文字数・色・構成）をファイルに書いておけば、次回も同じ品質になる。
- **Git で履歴が残る**: どこをいつ変えたか追える。間違えても戻せる。
- **他の作業とつなげやすい**: 調査メモ・データ・図をまとめて1つのフォルダで扱える。

## 2つのやり方

### A. Claude Code ＋ Marp（Markdown → スライド）

Marp は、Markdown を `---` で区切るだけでスライドになるツールです。

```markdown
---
marp: true
theme: default
paginate: true
---

# 生成AIとは何か
AI勉強会 第1回

---

## 今日のゴール
- 生成AIの仕組みをひとことで説明できる
- 明日から使えるツールを1つ知る
```

**再現手順**

1. Node.js をインストールし、作業用フォルダを作る。
2. フォルダで Claude Code を起動し、こう頼む:
   ```
   slides.md に Marp 形式で「生成AIとは何か」の勉強会スライドを10枚作って。
   1スライドの箇条書きは3つまで。専門用語には注釈をつけて。
   ```
3. 中身を確認しながら修正を頼む（「5枚目を表にして」など）。
4. 書き出す:
   ```bash
   npx @marp-team/marp-cli slides.md --pdf
   npx @marp-team/marp-cli slides.md --pptx
   ```
   VS Code の Marp 拡張機能を入れると、編集しながらプレビューできます。

### B. Claude Code ＋ pptx スキル（PowerPoint を直接作る）

**スキル**（Skills）は、Claude に「この作業はこの手順でやる」という手順書を渡す仕組みです。Anthropic が公開している pptx スキルなどを使うと、Claude Code がプログラムで PowerPoint ファイルを組み立てます。会社指定の .pptx テンプレートに合わせたいときに向いています。

1. スキルを Claude Code に導入する（導入方法は各スキルの説明を参照）。
2. テンプレートの .pptx と原稿（Markdown など）を同じフォルダに置く。
3. 「template.pptx のレイアウトで、原稿.md の内容をスライドにして output.pptx に保存して」と頼む。
4. 出来上がったファイルを PowerPoint で開いて確認する。

## 自分専用の「型」を作る（再現性のカギ）

同じ形式の資料を量産するなら、ルールを `CLAUDE.md` やスキルとしてフォルダに置いておきます。

```markdown
# スライド作成ルール
- 対象: AI初心者。専門用語には必ず一言の説明をつける
- 1スライドの箇条書きは3つまで、1行は30文字以内
- 最後のスライドは「まとめ」と「次の一歩」
- 数字・料金には確認日と出典URLを入れる
```

Claude Code は作業フォルダの `CLAUDE.md` を自動で読むので、毎回説明しなくても同じルールで作ってくれます。

## 長所と短所

| 長所 | 短所 |
|---|---|
| 細かい修正が確実 | 最初の環境構築（Node.js、Claude Code）が必要 |
| 手順・ルールを残して何度でも再現できる | デザインはテンプレート次第（凝った見た目は苦手） |
| Git で履歴管理・共同作業ができる | ターミナル操作に慣れが必要 |

## 出典

- [Marp 公式サイト](https://marp.app/)
- [How to use Claude Code and Marp to think through presentations（freeCodeCamp）](https://www.freecodecamp.org/news/how-to-use-claude-code-and-marp-to-think-through-presentations/)
- [Anthropic 公式 Skills（pptx を含む）](https://github.com/anthropics/skills)
