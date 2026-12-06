---
layout: default
title: 動画づくりの再現手順
description: 初心者でも再現できる3つの動画制作フロー
---

難易度の低い順に、3つの作り方を紹介します。

> 情報は 2026年12月6日時点で確認したものです。

## フロー1: NotebookLM で解説動画（いちばん簡単）

**所要時間の目安: 15分 / 費用: 無料〜**

1. [NotebookLM](https://notebooklm.google/)（Gemini Notebook）でノートブックを作り、資料（PDF・URL）を追加する。
2. Studio パネルから **動画解説（Video Overview）** を選ぶ。
3. 「初心者向けに」「5分程度で」などの指示を入れて生成する。
4. 内容を確認し、問題なければダウンロードして共有する。

**向いている用途**: 勉強会の予習・復習動画。
**注意**: アニメーション豊富なシネマティック版は英語のみ・上位プラン向け。他人の著作物をソースにした動画は公開・販売しない。

## フロー2: スライド＋ナレーション＋字幕（定番）

**所要時間の目安: 1〜2時間 / 費用: 無料〜**

1. **台本を作る**: AI に「このスライドの各ページで話す原稿を、1枚30秒で」と頼む。
2. **スライドを作る**: [資料の作り方]({{ '/making-docs/overview.html' | relative_url }}) のどれかの方法で作り、画像（PNG）として書き出す。
3. **音声を作る**: VOICEVOX に台本を貼り、1スライドごとに音声ファイル（WAV）を書き出す。
   - 使う声の規約を確認し、動画の説明欄などにクレジットを書く。
4. **編集ソフトで組み立てる**: CapCut や Vrew にスライド画像と音声を並べる。Vrew なら音声から字幕を自動生成できる。
5. **書き出して確認**: 音ズレ・字幕の誤変換・読み間違い（固有名詞は特に）をチェック。

## フロー3: Claude Code ＋ Remotion（量産向け）

**所要時間の目安: 初回は半日〜 / 費用: Claude のプラン＋（企業なら）Remotion ライセンス**

Remotion は「動画をプログラムで作る」ためのライブラリです。Claude Code に専用スキルを入れると、言葉で指示するだけで動画のコードを書いてくれます。

1. Node.js をインストールし、作業フォルダで Remotion プロジェクトを作る。
2. Remotion のスキルを入れる（公式ドキュメントのコマンド）:
   ```bash
   npx remotion skills add
   ```
3. Claude Code に依頼する:
   ```
   「生成AIとは」を説明する60秒の縦型動画を作って。
   タイトル → 3つのポイント → まとめ の構成で、文字はアニメーションで出して。
   ```
4. プレビューで確認しながら「2つ目のポイントの表示時間を長く」などと修正する。
5. 動画ファイル（MP4）に書き出す。

**応用**: 台本ファイル（Markdown など）と読み上げ音声を用意して、毎回中身だけ差し替えれば、同じ型の動画を量産できます。このリポジトリには、台本・読み上げ音声・字幕を組み立てて解説動画を作る **ai-video-studio**（Claude Code で作った例）の提案も別に出ています。

## 公開・収益化の前に

- [ ] 使ったツールすべての **商用利用条件** を確認した
- [ ] 実在の人物・キャラクター・ロゴ・既存の曲を使っていない
- [ ] 音声ソフトのクレジットを書いた
- [ ] YouTube なら、テンプレの使い回しだけの量産になっていない（独自の解説・構成がある）
- [ ] 事実関係（数字・日付）を確認した

## 出典

- [What's new in NotebookLM: Video Overviews and an upgraded Studio（Google 公式ブログ）](https://blog.google/technology/google-labs/notebooklm-video-overviews-studio-upgrades/)
- [New ways to customize and interact with your content in NotebookLM（Google Workspace Updates, 2026年3月20日）](https://workspaceupdates.googleblog.com/2026/03/new-ways-to-customize-and-interact-with-your-content-in-NotebookLM.html)
- [Remotion Agent Skills（公式）](https://www.remotion.dev/docs/ai/skills)
- [Remotion License FAQ（公式）](https://www.remotion.dev/docs/license/faq)
- [VOICEVOX 公式サイト](https://voicevox.hiroshiba.jp/)
- [YouTube clarifies policies around AI slop and upsetting videos（TechCrunch, 2026年7月20日）](https://techcrunch.com/2026/07/20/youtube-clarifies-policies-around-ai-slop-and-upsetting-videos/)
