---
layout: default
title: コンピューターユーズ — AIが画面を見てマウスとキーボードを操作する
description: コンピューターユーズ（デスクトップ操作）の仕組み、Claude・Gemini・OpenAIの提供状況、使い方と注意点。
---

> 調査日: 2026年12月6日。

## コンピューターユーズとは

**コンピューターユーズ（Computer use）** は、AIが**パソコンの画面をスクリーンショットで見て、マウスのクリックやキーボード入力で操作する**方式です。
人間がパソコンを使うのとほぼ同じやり方なので、理屈の上では**画面に映るものなら何でも操作できます**。APIもMCPサーバーもない古い業務アプリでも使えるのが強みです。

その代わり、4つの方式の中で**いちばん遅く、間違いやすく、費用（トークン）もかかります**。
Claudeデスクトップアプリでも「コネクタ → ブラウザ → 画面操作」の順に、画面操作は最後の手段として使う設計になっています（出典2）。

## 仕組み：見る → 考える → 操作する のループ

1. AIに「コンピューター操作ツール」を渡す
2. AIが「スクリーンショットを撮って」と依頼 → 実行役が画面を撮って画像を返す
3. AIが画像を見て「座標(640, 320)を左クリック」「`hello` と入力」などと依頼
4. 実行役が実際にマウス・キーボードを動かし、また画面を撮って返す
5. 作業が終わるまで繰り返す

ClaudeのAPIでは、現在のツールは `computer_toolset_20260801` で、スクリーンショット・ズーム・各種クリック・ドラッグ・スクロール・文字入力・キー入力・待機など**17種類の操作**が定義されています（出典1）。
AIが返すのはあくまで「この座標をクリックしたい」という依頼で、**実際に操作するのは利用者側のプログラム**です。

## 具体的なツール・サービス

| ツール | 提供元 | 状況・特徴 |
|---|---|---|
| **Claudeのコンピューターユーズ（デスクトップアプリ）** | Anthropic | macOS・WindowsのClaudeデスクトップアプリ（CoworkとClaude Code）で利用可。Pro・Max・Ultraプランで提供、Team・Enterpriseは管理者が有効化するベータ（出典2） |
| **Claude API の Computer use tool** | Anthropic | 自分のアプリに組み込む開発者向け。Docker上で試せる公式デモ（computer-use-demo）あり（出典1） |
| **Gemini Computer Use** | Google | Gemini APIで提供。2025年10月に「Gemini 2.5 Computer Use」モデルとして発表、主にブラウザ画面の操作に最適化（出典3・4） |
| **OpenAI CUA（Computer-Using Agent）** | OpenAI | 2025年1月に「Operator」とともに発表された画面操作モデル。現在はChatGPTのエージェント機能に統合されている（出典5） |

## 活用例

- **APIのない古いデスクトップアプリ**へのデータ入力・転記
- **複数アプリをまたぐ作業**：Excelの表を見ながら別の業務アプリに入力する、など
- **アプリの操作テスト**：自作アプリの画面を実際に操作して不具合を探す
- **定型的な画面操作**：設定画面を開いて決まった項目を変更する

逆に、Gmail・Slack・Google Driveなど**MCP（コネクタ）があるものはそちらを使う**ほうが、速く正確で安全です。

## 使い方・再現方法

### Claudeデスクトップアプリで試す（出典2）

1. Claudeデスクトップアプリを最新版に更新する
2. 設定 → Capabilities（または System）で **Enable computer use** をオンにする
3. Coworkなどで「〇〇アプリを開いて××して」と依頼する
4. Claudeが**アプリごとに使用許可を求めてくる**ので、内容を確認して許可する
5. 作業中はClaudeの動きを見守り、いつでも停止できる

許可の仕組み（出典2）:

- 許可は**アプリ単位**。セッション終了・2時間操作なし・最大24時間で切れる
- **ブラウザや投資・暗号資産アプリは「見るだけ」**（クリック・入力不可）
- **ターミナルやコードエディタはクリック・スクロールのみ**（文字入力不可）
- 音楽・動画配信・電子書籍アプリなどは初期状態で使用不可

### 開発者として試す

Anthropic公式の `computer-use-demo`（Docker）を使うと、隔離された仮想デスクトップ上で安全に試せます（出典1）。

## リスクと注意点

- **サンドボックスがない**：デスクトップアプリ版のコンピューターユーズは、Claudeとあなたのアプリの間に隔離がありません（出典2）。最初は失敗しても困らない簡単な作業から始めましょう。
- **スクリーンショットに個人情報が写る**：画面の画像は会話と一緒に保存されます。通知やほかのウィンドウに写り込む情報にも注意（出典2）。
- **使わないほうがよいアプリ**：銀行・医療・行政・法務・金融アプリや、他人の個人情報を扱うアプリ（出典2）。
- **プロンプトインジェクション**：画面に映ったWebページや画像の中の文字が、AIへの指示として働いてしまうことがあります。Anthropicは分類器で対策しつつも、引き続き注意が必要としています（出典1）。
- **開発者向けの推奨**：専用の仮想マシンやコンテナで最小権限で動かす、ログイン情報を渡さない、接続先ドメインを制限する、重要な操作の前に人間が確認する（出典1）。

## 出典

1. Anthropic「Computer use tool」ドキュメント <https://platform.claude.com/docs/en/agents-and-tools/tool-use/computer-use-tool>（日本語版 <https://platform.claude.com/docs/ja/agents-and-tools/tool-use/computer-use-tool>）（2026年12月確認）
2. Anthropic ヘルプセンター「Let Claude use your computer in Cowork」 <https://support.claude.com/en/articles/14128542-let-claude-use-your-computer-in-cowork>（2026年12月確認）
3. Google「Introducing the Gemini 2.5 Computer Use model」 <https://blog.google/technology/google-deepmind/gemini-computer-use-model/>
4. Gemini API ドキュメント「Computer Use」 <https://ai.google.dev/gemini-api/docs/computer-use>
5. OpenAI「Introducing Operator」 <https://openai.com/index/introducing-operator/> / 「Computer-Using Agent」 <https://openai.com/index/computer-using-agent/>
