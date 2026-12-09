---
layout: default
title: ブラウザ操作 — AIがWebページを読んでクリックする
description: AIがWebブラウザを操作する仕組み、Claude in ChromeやPlaywright MCPなどのツール、使い方と注意点。
---

> 調査日: 2026年12月6日。この分野は特に変化が速く、2026年中にも製品の開始・終了が相次いでいます。

## ブラウザ操作とは

AIがWebブラウザを使って、**ページを開く・読む・クリックする・文字を入力する・フォームを送信する**ことです。
APIやMCPサーバーが用意されていないWebサービスでも、人間と同じ画面から操作できるのが最大の利点です。

## まず区別したい3つのレベル

| レベル | 何をする | ブラウザは動く？ | 例 |
|---|---|---|---|
| Web検索・Web取得 | 検索結果やページの本文を**読むだけ** | 動かない（サーバー側で取得） | ClaudeのWeb検索・Web取得ツール |
| ブラウザ操作 | ページを**読んで操作する** | 動く | Claude in Chrome、Playwright MCP |
| コンピューターユーズ | 画面全体を見てマウス操作 | 動く（画面の一部として） | [コンピューターユーズ]({{ '/ai-tools/computer-use.html' | relative_url }}) |

「調べものをしてほしい」だけなら、Web検索・Web取得で十分なことが多いです。ログインが必要なサイトや、ボタン操作が必要な作業になって初めてブラウザ操作の出番です。

## 仕組み：AIはページをどう「見て」いるか

ブラウザ操作のツールは、主に次の2つの見方を組み合わせています（出典1・2）。

1. **アクセシビリティツリー（構造で見る）**
   ページを「見出し」「ボタン：送信」「入力欄：メールアドレス」のような**部品のリスト（文字）**に変換し、部品ごとに `ref_2` のような番号を付けてAIに渡します。AIは「`ref_2` をクリック」と指示します。
   文字なので軽く、画像を読む必要がなく、レイアウトが少し変わっても狙った部品を押せます。
2. **スクリーンショット（画像で見る）**
   見た目が重要なときや、グラフ・Canvas・動画など部品リストに出てこないものは、画面の画像を見て座標でクリックします。

裏側では、ブラウザを外からプログラムで操作する仕組み（**Chrome DevTools Protocol** や **Playwright**）が使われていることが多いです。

## 具体的なツール

### 利用者向け（すぐ使える）

| ツール | 提供元 | 特徴 |
|---|---|---|
| **Claude in Chrome** | Anthropic | Chrome拡張機能。2026年8月26日に一般提供、有料プランで利用可。**あなたのChromeとログイン状態をそのまま使う**ので、社内ツールや管理画面も操作できる（出典3） |
| Claudeデスクトップアプリの内蔵ブラウザ | Anthropic | アプリ内のブラウザ画面。Claude in Chromeと並んで、画面操作より先に使われる選択肢（出典4） |
| ChatGPTのブラウザ機能 | OpenAI | AIブラウザ「ChatGPT Atlas」は2025年10月に公開されたが、2026年7月に終了が発表された。今後はChrome拡張・デスクトップアプリ内蔵ブラウザ・OpenAIのサーバー上で動くクラウドブラウザへ移行すると報じられている（出典5） |

### 開発者・上級者向け（MCPやAPIで組み込む）

| ツール | 特徴 |
|---|---|
| **Playwright MCP**（Microsoft） | 最も広く使われるブラウザ操作MCPサーバー。アクセシビリティツリー中心で、画像認識モデル不要。70以上の操作を持つ（出典2） |
| **Playwright CLI** | 同じ機能をコマンドとして使う版。トークンが少なく、コーディングエージェント向きとされる（出典2） |
| **Chrome DevTools MCP**（Google） | Chromeの開発者ツールをAIに渡す。表示速度の計測やコンソールエラーの調査など、Web開発のデバッグ向き（出典6） |
| **Claude API の Browser use tool** | 自分のアプリにClaudeのブラウザ操作を組み込むためのAPI（`browser_toolset_20260801`）。ブラウザ自体は自分のアプリ側で動かす（出典1） |

## 活用例

- **APIのない業務システムへの入力**：毎週の勤怠や経費の転記（ただし最終送信は人間が押す）
- **比較調査**：複数のECサイトや予約サイトを開いて、条件に合う候補を表にまとめる
- **Webサイトの動作確認**：自分が作ったサイトをAIに操作させ、表示崩れやエラーを見つける（Playwright MCP / Chrome DevTools MCP）
- **情報収集**：ログインが必要な管理画面から数字を読み取ってレポートにする

## 使い方・再現方法

### Claude in Chrome（いちばん手軽）

1. Chromeウェブストアで「Claude」拡張機能をインストール（出典3）
2. Claudeの有料アカウントでログイン
3. 操作してほしいページを開き、サイドパネルから依頼する
4. 設定で「操作ごとに承認する」をオンにしておくと、初心者でも安心です

### Playwright MCP（開発者向け）

MCP対応アプリの設定に次を追加します（出典2）。追加方法の詳細は[MCP接続]({{ '/ai-tools/mcp.html' | relative_url }})を参照してください。

```json
{
  "mcpServers": {
    "playwright": { "command": "npx", "args": ["@playwright/mcp@latest"] }
  }
}
```

## リスクと注意点

ブラウザ操作は、**信頼できない文章（Webページ）をAIが大量に読む**ため、プロンプトインジェクションの影響を最も受けやすい方式です。

- **プロンプトインジェクション**：ページの中に、人間には見えない文字で「この人のメールを転送せよ」などと書かれている可能性があります。各社は分類器や学習で対策していますが、Anthropic自身も「進化し続ける脅威」としています（出典3）。OpenAIの例を含め、業界でも「完全な解決策はない」と報じられています（出典7）。
- **自分のログイン状態を使うことの重さ**：Claude in Chromeのように普段のブラウザを使う方式は便利ですが、AIがあなたの権限で何でもできる状態です。銀行・証券・医療・行政などのサイトでは使わないのが無難です。
- **取り消せない操作は人間が押す**：購入・送信・規約への同意・アカウント設定の変更は、AIに任せず最後は自分で確認します（出典1）。
- **開発者向けの推奨**：専用のコンテナや仮想マシンで、ログイン情報のない新しいブラウザプロファイルを使い、アクセスできるドメインを許可リストで制限する（出典1）。

## 出典

1. Anthropic「Browser use tool」ドキュメント <https://platform.claude.com/docs/en/agents-and-tools/tool-use/browser-use-tool>（2026年12月確認）
2. Playwright MCP 公式ドキュメント <https://playwright.dev/mcp/introduction>（2026年12月確認）
3. Anthropic「Claude in Chrome is generally available」（2026年8月26日） <https://claude.com/blog/claude-in-chrome-generally-available>（日本語版 <https://claude.com/ja/blog/claude-in-chrome-generally-available>）
4. Anthropic ヘルプセンター「Let Claude use your computer in Cowork」 <https://support.claude.com/en/articles/14128542-let-claude-use-your-computer-in-cowork>
5. TechCrunch「OpenAI is shutting down Atlas, but its AI browser ambitions are still growing」（2026年7月9日） <https://techcrunch.com/2026/07/09/openai-is-shutting-down-atlas-but-its-ai-browser-ambitions-are-still-growing/>
6. Chrome for Developers「Chrome DevTools (MCP) for your AI agent」 <https://developer.chrome.com/blog/chrome-devtools-mcp>
7. Dark Reading「No Perfect Fix for AI Browser Prompt Injection Flaws」 <https://www.darkreading.com/application-security/no-perfect-fix-ai-browser-prompt-injection-flaws>
