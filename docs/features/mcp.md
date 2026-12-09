---
layout: default
title: MCP（外部サービス連携）
description: MCP の考え方と、Claude Code に MCP サーバーを追加する方法を説明します。
---
<p class="lead">MCP（Model Context Protocol）は、AI を外部のサービスやデータにつなぐための共通規格です。USB のように「差し込み口の形」が決まっているので、対応するサービスなら同じ方法でつなげます。</p>

<div class="diagram">
  <div class="box">Claude Code</div>
  <div class="arrow">⇄ MCP ⇄</div>
  <div class="box alt">MCP サーバー<small>Notion・Slack・DB・ブラウザ など</small></div>
</div>

## つなぐと何ができる？

- Notion や Google Drive の資料を読んで要約する
- Slack にメッセージを投稿する
- データベースに問い合わせる
- ブラウザを操作する

「ブラウザで見ている情報をいちいちコピペしている」と感じたら、MCP の出番です。

## 追加のしかた

ターミナル（Claude Code の外）で `claude mcp add` を実行します。

### インターネット上のサーバー（HTTP）

```bash
claude mcp add --transport http <名前> <URL>

# 例：Notion につなぐ
claude mcp add --transport http notion https://mcp.notion.com/mcp
```

### 自分のパソコンで動かすサーバー（stdio）

```bash
claude mcp add [オプション] <名前> -- <起動コマンド>

# 例：Airtable 用のサーバー（APIキーは環境変数で渡す）
claude mcp add --env AIRTABLE_API_KEY=あなたのキー --transport stdio airtable \
  -- npx -y airtable-mcp-server
```

`--` より後ろが、サーバーを起動するためのコマンドです。

### ログインが必要なサービス

追加したあと、Claude Code の中で `/mcp` を実行し、表示に従ってブラウザでログインします。接続状況も `/mcp` で確認できます。

## 設定の保存先（スコープ）

| スコープ | 使える範囲 | 保存先 |
|---|---|---|
| local（標準） | 今のプロジェクト・自分だけ | `~/.claude.json` |
| project | 今のプロジェクト・チームで共有 | プロジェクト直下の `.mcp.json` |
| user | 自分のすべてのプロジェクト | `~/.claude.json` |

`--scope project` のように指定します。

## 注意点

> - **信頼できるサーバーだけをつなぎましょう。** 外部の情報を取り込むサーバーは、悪意ある指示を紛れ込ませる攻撃（プロンプトインジェクション）の入り口になることがあります。
> - APIキーなどの秘密情報は、チームで共有する `.mcp.json` に直接書かず、`${環境変数名}` の形で参照します。
> - プロジェクトの `.mcp.json` に書かれたサーバーは、使う前に確認を求められます。
{: .warn}

## スキルと組み合わせる

MCP は「道具」、スキルは「道具の使い方」です。たとえば MCP でデータベースにつなぎ、スキルに「テーブルの構成とよく使う問い合わせ方」を書いておくと、より正確に使えるようになります。

実際の手順は「[事例5: MCPで外部サービスとつなぐ]({{ '/examples/connect-service.html' | relative_url }})」を見てください。

参考：[公式「MCP」](https://code.claude.com/docs/ja/mcp)
