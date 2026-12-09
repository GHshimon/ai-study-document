---
layout: default
title: パターン③ NotebookLMと連携する
description: 手元の資料を根拠にまとめ、スライド・図解・動画解説まで作る方法
---

**NotebookLM** は Google の「資料を読み込ませて使うAIノート」です。読み込んだ資料（**ソース**）を根拠に答えるので、出典つきでまとめたいときに強いのが特徴です。2026年7月16日に **「Gemini Notebook」** へ改名され、Gemini アプリからもノートブックを開けるようになりました（この資料では、なじみのある NotebookLM の名前も併記します）。

> 情報は 2026年12月6日時点。機能の提供範囲（言語・プラン・年齢）は順次変わります。

## できること（2026年時点の主な機能）

| 機能 | 内容 |
|---|---|
| ソースの読み込み | PDF、Webページ、YouTube、Googleドキュメント、EPUB（電子書籍）など |
| 根拠つきチャット | 回答に「どのソースのどこか」が引用として付く |
| スライド資料 | ソースからスライドを自動生成。スライドごとに修正指示ができ、**PPTX / PDF で書き出し**可能 |
| インフォグラフィック | 1枚の図解を生成。スケッチ風・プロフェッショナルなど10種類のスタイル |
| 音声解説（Audio Overview） | 2人の対話形式のポッドキャスト風音声を生成 |
| 動画解説（Video Overview） | ナレーションつきの解説動画を生成（アニメーション豊富な「シネマティック」版は英語のみ・上位プラン） |
| フラッシュカード・クイズ | 学習用の問題を自動作成 |

## 再現手順（例: 勉強会資料を作る）

1. [NotebookLM](https://notebooklm.google/) を開き、新しいノートブックを作る。
2. **ソースを追加**: 参考にしたい公式ドキュメントのURL、PDF、解説動画のURLなどを入れる。
3. **チャットで要点を確認**: 「初心者向けに大事なポイントを5つ、出典つきで」と質問し、引用元を見て内容を確かめる。
4. **スライドを生成**: Studio パネルからスライド資料を作成。気になるスライドには「もっと簡単な言葉で」などと修正指示を出す。
5. **書き出して仕上げる**: PPTX で書き出し、PowerPoint で微調整する。

## 他のパターンと組み合わせる

| 組み合わせ | 流れ | 向いている場面 |
|---|---|---|
| NotebookLM → 丸投げ | NotebookLM で要点と出典を整理 → その要約を Claude や ChatGPT に渡してデザインされたスライドに | 見た目重視の発表資料 |
| NotebookLM → CLI | NotebookLM の要約をMarkdownで保存 → Claude Code で自分の型（Marp など）に流し込む | 連載・定例など同じ形式の資料 |
| NotebookLM → 動画 | 同じノートブックから動画解説・音声解説も作る | 資料と一緒に復習用動画を配りたいとき |

## 長所と短所

**長所**
- 答えがソースに基づくので、誤りを見つけやすい（引用をクリックして確認できる）
- 1つのノートブックから、スライド・図解・音声・動画まで作れる

**短所**
- ソースに書いていないことは答えにくい（それが強みでもある）
- デザインの細かい指定や、会社テンプレートへの合わせ込みは苦手
- 一部の新機能は英語のみ・有料プランのみ・18歳以上のみなど提供範囲が限られる

## 注意

- 他人の著作物（書籍・有料記事など）をソースにした場合、生成物を **そのまま公開・販売しない**。要約でも元の表現が残ることがあります。
- 公開資料にするときは、引用元を明記しましょう。

## 出典

- [NotebookLM is now Gemini Notebook（Google 公式ブログ, 2026年7月16日）](https://blog.google/innovation-and-ai/products/gemini-notebook/notebooklm-gemini-notebook/)
- [New ways to customize and interact with your content in NotebookLM（Google Workspace Updates, 2026年3月20日）](https://workspaceupdates.googleblog.com/2026/03/new-ways-to-customize-and-interact-with-your-content-in-NotebookLM.html)
- [What's new in NotebookLM: Video Overviews and an upgraded Studio（Google 公式ブログ）](https://blog.google/technology/google-labs/notebooklm-video-overviews-studio-upgrades/)
