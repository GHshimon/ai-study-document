---
layout: default
title: AIで動画を作る4つのタイプ
description: 映像生成・アバター解説・スライド＋ナレーション・コードで作る動画の違いと選び方
---

「AIで動画を作る」と言っても、やり方はかなり違います。まずは **どんな動画を作りたいか** で4つのタイプに分けて考えると迷いません。

> 情報は 2026年12月6日時点で確認したものです。動画AIは特に変化が速く、2026年にはOpenAI の Sora アプリが終了するなどの大きな動きもありました。

## 4つのタイプ

| タイプ | どんな動画？ | 代表的なツール | 向いている用途 |
|---|---|---|---|
| ① 映像生成AI | 文章や画像から数秒〜数十秒の映像クリップを生成 | Google Flow / Veo、Kling、Runway、Adobe Firefly、Hailuo など | SNS用のショート動画、イメージ映像、広告素材 |
| ② アバター解説 | AIの人物（アバター）が原稿を読み上げる | HeyGen、Synthesia など | 社内研修、商品説明、多言語化 |
| ③ スライド＋ナレーション | スライドに音声と字幕をつけた解説動画 | NotebookLM の動画解説、Vrew、CapCut、VOICEVOX | 勉強会の復習動画、YouTube 解説 |
| ④ コードで作る動画 | プログラムで画面・文字・音声を組み立てる | Claude Code ＋ Remotion など | 同じ型の動画を量産、データを使った動画 |

## 用語の補足

- **クリップ**: 短い映像の断片。映像生成AIは1回で 5〜30秒程度しか作れないものが多く、つなげて1本にします。
- **TTS**（Text To Speech）: 文章を読み上げて音声にする技術。VOICEVOX や ElevenLabs など。
- **クレジット**: 多くの動画AIは「月◯クレジット」の使い放題ではない料金体系で、1本作るごとにクレジットを消費します。
- **透かし（ウォーターマーク）**: 無料プランで出力すると動画にロゴが入ることがあります。

## 選び方

1. **勉強会・解説動画を作りたい** → ③ がいちばん簡単で確実。まずは NotebookLM の動画解説か、スライド＋VOICEVOX で試す。
2. **顔出しせずに「人が話している」動画にしたい** → ②。
3. **SNSで目を引く映像がほしい** → ①。ただし1本数秒なので、編集ソフトでつなぐ前提。
4. **毎週同じ形式の動画を出したい** → ④。最初の仕組みづくりは大変だが、2本目からが速い。

## どのタイプでも共通の注意

- **商用利用の条件はツール・プランごとに違う**: 無料プランは商用不可、という例が多いです。詳しくは [ツールと料金]({{ '/making-video/tools.html' | relative_url }}) を参照。
- **実在の人物・キャラクター・ブランドを出さない**: 肖像権・著作権・商標の問題になります。
- **収益化のルール**: YouTube は2026年7月16日から、テンプレートで量産した繰り返しの多い動画や、実在の人物のAIアバターがお金・法律・健康を語る動画などを、広告収益の対象外と明確化しました。「AIで作ったからダメ」ではなく、「独自性のない量産」がダメ、という考え方です。
- **サービス終了リスク**: Sora はアプリが2026年4月、API が2026年9月に終了しました。作った動画は手元に保存しておきましょう。

次のページ:
- [動画AIツールと料金]({{ '/making-video/tools.html' | relative_url }})
- [動画づくりの再現手順]({{ '/making-video/workflows.html' | relative_url }})

## 出典

- [OpenAI to discontinue Sora video app（Axios, 2026年3月24日）](https://www.axios.com/2026/03/24/openai-discontinue-sora-video-app)
- [動画生成AIおすすめ29選 商用利用の条件と料金（COACH AI, 2026年12月2日更新）](https://aitech-japan.co.jp/coachai/column/video-generation-ai/)
- [YouTube clarifies policies around AI slop and upsetting videos（TechCrunch, 2026年7月20日）](https://techcrunch.com/2026/07/20/youtube-clarifies-policies-around-ai-slop-and-upsetting-videos/)
- [YouTube パートナープログラムの収益化ポリシー（YouTube ヘルプ）](https://support.google.com/youtube/answer/1311392)
