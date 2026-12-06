---
layout: default
title: サブエージェント
description: サブエージェントの役割、組み込みのエージェント、自分で作る方法を説明します。
---
<p class="lead">サブエージェントは、メインの会話とは別の部屋（別のコンテキスト）で働く「助手」です。たくさんのファイルを読むような作業を任せても、メインの会話には要約だけが返ってくるので、会話がすっきり保てます。</p>

<div class="diagram">
  <div class="box">メインの会話<small>あなた + Claude</small></div>
  <div class="arrow">⇄</div>
  <div class="box alt">サブエージェント<small>別室で調査・作業</small></div>
  <div class="arrow">→</div>
  <div class="box">要約だけを報告</div>
</div>

## どんなときに使う？

- 大量のファイルを読んで「どこに何があるか」を探すとき
- 本筋と関係ない寄り道の作業で、会話を散らかしたくないとき
- 複数の調査を並行して進めたいとき
- 「レビュー担当」のように、役割を決めた専門家に任せたいとき

## 最初から入っているサブエージェント

| 名前 | 役割 |
|---|---|
| **Explore** | コードを読むだけの高速な調査担当（ファイルは編集しない） |
| **Plan** | プランモードで、計画を立てるための調査をする |
| **general-purpose** | 調査も変更もこなす、汎用の担当 |

Claude は必要に応じて自分でこれらを呼び出します。

## 自分で作る

### 置き場所

| 場所 | 使える範囲 |
|---|---|
| `.claude/agents/` | そのプロジェクト（Git で共有できる） |
| `~/.claude/agents/` | 自分のすべてのプロジェクト |

### ファイルの書き方

Markdown ファイルの先頭に設定を書き、本文がそのエージェントへの指示（システムプロンプト）になります。

```markdown
---
name: code-reviewer
description: コードの品質とベストプラクティスをレビューする
tools: Read, Glob, Grep
model: sonnet
---

あなたはコードレビュー担当です。呼び出されたら、コードを分析し、
品質・セキュリティ・ベストプラクティスについて具体的で実行可能な指摘をしてください。
```

| 項目 | 意味 |
|---|---|
| `name` | 名前（必須） |
| `description` | いつ任せるか（必須）。Claude はこれを見て任せるか判断する |
| `tools` | 使ってよいツール。省略するとほぼ全部。読むだけなら `Read, Glob, Grep` |
| `model` | `sonnet` / `opus` / `haiku` / `inherit`（親と同じ）など |

### おすすめの作り方：Claude に頼む

現在の公式ドキュメントでは、Claude に作ってもらう方法が推奨されています。

```text
~/.claude/agents/ に、読みやすさと性能の観点でファイルを見て改善案を出す
「code-improver」というサブエージェントを作って。読み取り専用で、Sonnet を使うようにして
```

できたファイルの中身を確認しておきましょう。

## 呼び出し方

- **ふつうに頼む**：「code-reviewer エージェントでこの変更をレビューして」
- **@で指名する**：`@` を打って一覧から選ぶ（または `@agent-code-reviewer`）
- **会話全体をそのエージェントにする**：`claude --agent code-reviewer`

参考：[公式「Subagents」](https://code.claude.com/docs/ja/sub-agents)
