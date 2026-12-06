---
layout: default
title: フック（自動実行）
description: フックの仕組み、主なイベント、設定例を説明します。
---
<p class="lead">フックは「Claude Code がある動作をしたとき、必ずこのコマンドを実行する」という自動化の仕組みです。AIの判断に任せず、<strong>毎回確実に</strong>実行されるのが特長です。</p>

## スキルや CLAUDE.md との違い

| | CLAUDE.md・スキル | フック |
|---|---|---|
| 実行するのは | Claude（指示を読んで判断する） | Claude Code 本体（プログラムとして実行） |
| 確実さ | お願いなので、守られないこともある | 条件に合えば必ず実行される |
| 向いていること | 考えて判断が必要な作業 | 整形・チェック・通知・危険な操作のブロック |

「`.env` ファイルは絶対に編集しないで」のような、必ず守らせたいルールはフックで強制するのが安全です。

## 主なイベント（いつ動くか）

| イベント | タイミング |
|---|---|
| `SessionStart` | 会話を開始・再開したとき |
| `UserPromptSubmit` | あなたが指示を送信したとき（Claude が読む前） |
| `PreToolUse` | ツールを使う直前。ここで止めることもできる |
| `PostToolUse` | ツールの実行が成功した後 |
| `Notification` | Claude Code が通知を出すとき（入力待ち・許可待ちなど） |
| `Stop` | Claude が返答を終えたとき |
| `SubagentStop` | サブエージェントが作業を終えたとき |
| `PreCompact` | 会話を要約（コンパクト）する前 |

ほかにも多くのイベントがあります。一覧は [公式のフックリファレンス](https://code.claude.com/docs/en/hooks) を見てください。

## 設定のしかた

フックは設定ファイル（`settings.json`）の `hooks` に書きます。

| ファイル | 効く範囲 |
|---|---|
| `~/.claude/settings.json` | 自分のすべてのプロジェクト |
| `.claude/settings.json` | そのプロジェクト（Git で共有できる） |
| `.claude/settings.local.json` | そのプロジェクト・自分だけ |

### 例1：ファイル編集のたびにコードを整形する

`Edit` か `Write`（ファイル編集）の後に、Prettier という整形ツールを実行します。

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "f=$(jq -r '.tool_input.file_path') && npx prettier --write --ignore-unknown \"$f\""
          }
        ]
      }
    ]
  }
}
```

- `matcher` で、どのツールのときに動かすかを絞り込みます。
- フックには、実行内容が JSON で渡されます（ここでは `jq` で編集したファイル名を取り出しています）。

### 例2：入力待ちになったらデスクトップ通知（Mac）

```json
{
  "hooks": {
    "Notification": [
      {
        "matcher": "",
        "hooks": [
          {
            "type": "command",
            "command": "osascript -e 'display notification \"Claude Code が呼んでいます\" with title \"Claude Code\"'"
          }
        ]
      }
    ]
  }
}
```

手順の詳細は「[事例4: 作業完了を通知で受け取る]({{ '/examples/notify-hook.html' | relative_url }})」にあります。

## 確認と作成

- 設定されたフックは `/hooks` で一覧できます。
- 「ファイルを編集したら Prettier をかけるフックを作って」のように、Claude に書いてもらうこともできます。

## 注意点

> フックはあなたのパソコンの権限でコマンドを実行します。他人が作った設定をそのまま使わず、中身を理解してから追加しましょう。
{: .warn}

参考：[公式「Hooks guide」](https://code.claude.com/docs/ja/hooks-guide)
