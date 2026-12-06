---
layout: default
title: "事例5: MCPで外部サービスとつなぐ"
description: Notion を例に、MCP サーバーを追加して外部の情報を Claude Code から使う手順です。
---
<p class="lead">Notion にまとめた仕様や議事録を、毎回コピペして渡していませんか？MCP でつなげば、Claude Code が直接読みに行けるようになります。ここでは公式ドキュメントでも例に挙げられている Notion を使います。</p>

**この事例で使う機能**：MCP、`/mcp`、スキル（応用）

## 準備

- Claude Code をインストール済み
- Notion のアカウント（読ませたいページがあるもの）

## 再現手順

### 1. MCP サーバーを追加する

Claude Code の **外**（普通のターミナル）で実行します。

```bash
claude mcp add --transport http notion https://mcp.notion.com/mcp
```

全プロジェクトで使いたい場合は `--scope user` を付けます。

```bash
claude mcp add --transport http --scope user notion https://mcp.notion.com/mcp
```

### 2. Claude Code を起動してログインする

```bash
claude
```

```text
/mcp
```

一覧から `notion` を選び、表示に従ってブラウザで Notion にログインし、アクセスを許可します。

### 3. 使ってみる

```text
Notion の「勉強会メモ」ページを読んで、要点を3つにまとめて
Notion の議事録から、まだ終わっていない ToDo を一覧にして
```

### 4. うまく動かないとき

- `/mcp` で接続状態を確認する（失敗している場合は再接続・再ログイン）
- `claude mcp list` で登録済みのサーバーを確認する

## 応用：スキルと組み合わせる

「Notion の議事録から週報を作る」手順を [スキル]({{ '/features/skills.html' | relative_url }}) にしておけば、`/weekly-report` だけで「Notion を読む → 整理する → ファイルに保存する」までを毎回同じ形で実行できます。

> 外部サービスとつなぐと、Claude がそのサービスのデータを読み書きできるようになります。最初は読み取り中心の使い方から始め、書き込み（投稿・更新）を頼むときは内容をよく確認しましょう。
{: .warn}

関連：[MCP（外部サービス連携）]({{ '/features/mcp.html' | relative_url }})
