---
layout: default
title: エージェントループと全体構成
description: Claude Code の中心にあるエージェントループと、モデル・ツール・拡張機能の関係を説明します。
---
<p class="lead">Claude Code は「考えるAIモデル」と「手を動かすツール」を、Claude Code 本体（ハーネス）がつないで動いています。その中心にあるのが、目標に向かって作業を繰り返す <strong>エージェントループ</strong> です。</p>

## エージェントループ

指示を受けると、Claude は次の3つを目標達成まで繰り返します。

<div class="diagram">
  <div class="box alt">あなたの指示</div>
  <div class="arrow">→</div>
  <div class="box">① 情報を集める<small>ファイルを読む・検索する</small></div>
  <div class="arrow">→</div>
  <div class="box">② 作業する<small>編集する・コマンドを実行する</small></div>
  <div class="arrow">→</div>
  <div class="box">③ 結果を確かめる<small>テストを実行する・確認する</small></div>
  <div class="arrow">↺</div>
  <div class="box alt">完了</div>
</div>

たとえば「失敗しているテストを直して」と頼むと、Claude はおおよそ次のように動きます。

1. テストを実行して、何が失敗しているか見る
2. エラーメッセージを読む
3. 関係するファイルを検索する
4. ファイルを読んで、コードを理解する
5. ファイルを編集して直す
6. もう一度テストを実行して、直ったか確かめる

あなたはいつでもこのループに割り込めます（`Esc` で止める、追加の指示を送る）。

## 全体の構成

<div class="stack">
  <div class="layer"><b>あなた</b>：指示を出す、許可する、途中で方向を修正する</div>
  <div class="layer"><b>インターフェース</b>：ターミナル / デスクトップアプリ / VS Code など / Web / GitHub Actions</div>
  <div class="layer"><b>Claude Code 本体（ハーネス）</b>：ツールを用意し、コンテキストを管理し、権限をチェックする</div>
  <div class="layer"><b>モデル（Claude）</b>：状況を理解し、次に何をするか決める（Opus / Sonnet / Haiku）</div>
  <div class="layer"><b>組み込みツール</b>：ファイル操作 / 検索 / コマンド実行 / Web / コードインテリジェンス</div>
  <div class="layer"><b>拡張機能</b>：CLAUDE.md・スキル・サブエージェント・MCP・フック・プラグイン</div>
</div>

## 組み込みツールの5分類

| 分類 | できること |
|---|---|
| ファイル操作 | ファイルを読む、編集する、新しく作る、名前を変える |
| 検索 | ファイル名のパターンで探す、中身を検索する |
| 実行 | シェルコマンド、テスト、サーバー起動、Git |
| Web | Web 検索、ドキュメントの取得 |
| コードインテリジェンス | 型エラーの検出、定義へのジャンプ（対応プラグインが必要） |

このほか、サブエージェントを呼ぶ、あなたに質問する、といった進行役のツールもあります。

## Claude が触れられる範囲

`claude` を起動したフォルダを起点に、次のものにアクセスできます。

- **プロジェクトのファイル**（フォルダの外は許可が必要）
- **ターミナル**（あなたが実行できるコマンド）
- **Git の状態**（ブランチ、未コミットの変更、履歴）
- **CLAUDE.md と自動メモリ**
- **設定した拡張機能**（MCP サーバー、スキルなど）

だからこそ、[権限モードとチェックポイント]({{ '/features/safety.html' | relative_url }}) で安全を確保することが大切です。

参考：[公式「How Claude Code works」](https://code.claude.com/docs/ja/how-claude-code-works)
