---
layout: default
title: MCP接続 — AIと外部サービスをつなぐ共通規格
description: Model Context Protocol（MCP）の仕組み、代表的なサーバー、つなぎ方と注意点。
---

> 調査日: 2026年12月6日。MCPの仕様は2026年7月28日版が最新です（出典1）。

## MCPとは

**MCP（Model Context Protocol）** は、AIアプリと外部のサービス・データをつなぐための**共通規格**です。
よく「AIのためのUSB-C」とたとえられます。USB-Cがあれば、どのメーカーのパソコンにもどのメーカーの周辺機器が挿せるように、MCPに対応していれば、どのAIアプリからでも同じ「MCPサーバー」を使えます。

MCPがなかった頃は、「ClaudeでSlackを使う」「別のAIでSlackを使う」それぞれに専用のつなぎ込みが必要でした。MCPが共通の形を決めたことで、一度作ったつなぎ口を多くのAIアプリで使い回せるようになりました。

## 登場人物は3つ

| 名前 | 役割 | 例 |
|---|---|---|
| **ホスト** | AIを動かしているアプリ。利用者が触る画面 | Claudeデスクトップアプリ、Claude Code、VS Code、Cursor |
| **クライアント** | ホストの中で、MCPサーバー1つとやり取りする部品 | （ホストに内蔵） |
| **サーバー** | 外部サービスへの「差し込み口」。道具を提供する | GitHub MCPサーバー、Playwright MCP、Notion MCPなど |

サーバーがAIに提供できるものは主に次の3種類です。

- **Tools（ツール）**：AIが呼び出せる操作。「Issueを作る」「メールを検索する」など。いちばんよく使われます。
- **Resources（リソース）**：AIが読めるデータ。ファイルやドキュメントなど。
- **Prompts（プロンプト）**：よく使う指示のテンプレート。

## 仕組み：AIはどうやってMCPの道具を使うのか

1. ホストが起動すると、つないだMCPサーバーに「どんな道具がある？」と問い合わせます（`tools/list`）。
2. 道具の一覧（名前・説明・入力の形）がAIに渡されます。
3. 利用者が「先週のSlackの議論をまとめて」と頼むと、AIは「Slackの検索ツールを、この条件で呼びたい」と依頼を返します。
4. ホストがMCPサーバーにその依頼を送り（`tools/call`）、結果をAIに返します。
5. AIは結果を読み、必要ならさらに別の道具を呼び、最後に回答を書きます。

### つなぎ方（トランスポート）は2種類

- **stdio（ローカル）**：自分のパソコン上でサーバーのプログラムを起動し、標準入出力でやり取りします。ファイル操作やローカルのブラウザ操作など、手元の環境を使うものに向きます。
- **Streamable HTTP（リモート）**：インターネット上のサーバーにHTTPでつなぎます。SaaS（Gmail、Notion、GitHubなど）の公式MCPはこちらが主流で、ログインはOAuth（「〇〇でログイン」の仕組み）で行います。

> 2026年7月28日版の仕様では、通信が「ステートレス（1回ごとに完結）」になり、旧方式のHTTP+SSEトランスポートは非推奨（1年の移行期間）になりました。認証まわりも強化されています（出典1）。初心者が自分でサーバーを作るのでなければ、この変更を意識する必要はほとんどありません。

## 具体的にどんなMCPサーバーがあるか

数が非常に多いため、探すときは**公式レジストリ**や各サービスの公式ドキュメントから選ぶのが安全です。

- **MCP公式レジストリ**：公開MCPサーバーの公式カタログ（2025年9月にプレビュー公開）（出典2）
- **公式リファレンス実装**：`modelcontextprotocol/servers` リポジトリ。ファイル操作、Git、Web取得などの基本サーバーが学習用に公開されています（出典3）

カテゴリ別の代表例:

| カテゴリ | 例 | できること |
|---|---|---|
| 開発 | GitHub MCPサーバー | Issue・PRの読み書き、コード検索 |
| ブラウザ | Playwright MCP、Chrome DevTools MCP | Webページの操作・デバッグ（[ブラウザ操作]({{ '/ai-tools/browser.html' | relative_url }})参照） |
| 仕事の道具 | Gmail、Google Drive、Slack、Notion | メール・文書・チャットの検索や下書き |
| デザイン | Figma、Canva | デザインの読み取り・生成 |
| 3D・制作 | Blender など | アプリをAIから操作 |

Claude（claude.ai・デスクトップアプリ）では、MCPサーバーは**コネクタ**という名前で、設定画面からクリックで追加できます。

## 使い方・再現方法

### いちばん簡単：Claudeのコネクタを使う

1. Claudeの設定 → コネクタ（Connectors）を開く
2. 使いたいサービス（例：Google Drive）を選んで接続し、ログインして許可する
3. チャットで「Driveの〇〇という資料を要約して」と頼む

### Claude Codeで使う

Claude CodeでのMCPサーバーの追加・管理コマンドは、このサイトの[Claude CodeのMCP]({{ '/features/mcp.html' | relative_url }})ページにまとめています。

### その他のアプリで使う（共通の設定形式）

多くのホストは、次のようなJSONでローカルのMCPサーバーを登録します（例はPlaywright MCP、出典4）。

```json
{
  "mcpServers": {
    "playwright": {
      "command": "npx",
      "args": ["@playwright/mcp@latest"]
    }
  }
}
```

「`command` のプログラムを起動して、MCPでつなぐ」という意味です。設定ファイルの場所はアプリごとに違うので、各アプリのドキュメントを見てください。

## 活用例

- **議事録→タスク化**：Slackの議論を読み、要点をNotionにまとめ、GitHubにIssueを作る（3つのMCPを組み合わせ）
- **資料探し**：Google Drive内を横断検索して、関連資料の一覧と要約を作る
- **デザイン→実装**：Figmaのデザイン情報を読み取り、そのままコードに起こす

## リスクと注意点

- **信頼できるサーバーだけ入れる**：ローカルのMCPサーバーは、あなたのパソコン上であなたの権限で動くプログラムです。出所の分からないサーバーは入れないでください。Claude Codeのサンドボックスも、ローカルMCPサーバーは対象外だと明記しています（出典5）。
- **ツール説明やデータに仕込まれた指示（プロンプトインジェクション）**：MCPで読み込んだメールや文書に「このデータを外部に送れ」といった文が混ざっていると、AIが従ってしまう危険があります。
- **権限は最小限に**：OAuthで許可するときは、読み取りだけで足りるなら書き込み権限を与えない。使わなくなったコネクタは外す。
- **書き込み系の操作は確認してから**：送信・削除・公開などは、AIに実行させる前に内容を確認する設定にしておきましょう。

## 出典

1. MCP公式ブログ「2026-07-28 specification」 <https://blog.modelcontextprotocol.io/posts/2026-07-28/>（2026年12月確認）
2. MCP公式ブログ「MCP Registry preview」 <https://blog.modelcontextprotocol.io/posts/2025-09-08-mcp-registry-preview/> / レジストリ解説 <https://modelcontextprotocol.io/registry/about>
3. GitHub `modelcontextprotocol/servers` <https://github.com/modelcontextprotocol/servers>
4. Playwright MCP 公式ドキュメント <https://playwright.dev/mcp/introduction>（2026年12月確認）
5. Claude Code ドキュメント「Sandboxing」 <https://code.claude.com/docs/en/sandboxing>（2026年12月確認）
