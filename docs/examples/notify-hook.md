---
layout: default
title: "事例4: 作業完了を通知で受け取る"
description: Claude Code が入力待ちになったらデスクトップ通知を出すフックを設定する手順です。
---
<p class="lead">長い作業を任せている間、ターミナルを見張っている必要はありません。Claude が確認や入力を待っているときに、デスクトップ通知で知らせてもらいましょう。</p>

**この事例で使う機能**：フック（`Notification` イベント）、設定ファイル

## 再現手順

### 1. 設定ファイルを開く

自分のすべてのプロジェクトで使いたいので、ユーザー設定 `~/.claude/settings.json` に書きます（ファイルがなければ作ります）。

### 2. OS に合わせて設定を書く

**Mac**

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

**Linux**：`command` を次に置き換えます。

```text
notify-send 'Claude Code' 'Claude Code が呼んでいます'
```

**Windows（PowerShell）**：`command` を次に置き換えます（メッセージボックスが表示されます）。

```text
powershell.exe -Command "[System.Reflection.Assembly]::LoadWithPartialName('System.Windows.Forms'); [System.Windows.Forms.MessageBox]::Show('Claude Code が呼んでいます', 'Claude Code')"
```

JSON の中に書くときは、`"` を `\"` に置き換えるのを忘れずに。

> すでに `settings.json` に `hooks` がある場合は、全体を置き換えず、`"Notification": [...]` をその中に追加します。
{: .warn}

自分で書くのが不安なら、Claude Code に「入力待ちになったらデスクトップ通知を出すフックを ~/.claude/settings.json に追加して」と頼んでもかまいません。

### 3. 設定されたか確認する

Claude Code の中で `/hooks` を実行し、`Notification` の下に表示されていれば OK です。

### 4. 動作テスト

1. `Shift+Tab` で **Manual** モードにする
2. 許可が必要な作業（例：「test.txt を作って」）を頼む
3. すぐに別のウィンドウに切り替える
4. 通知が届けば成功

## 応用

- `matcher` を `permission_prompt`（許可待ち）や `idle_prompt`（入力待ち）にすると、通知する場面を絞れます。
- `Stop` イベントを使うと、「返答が終わったとき」に通知できます。

関連：[フック]({{ '/features/hooks.html' | relative_url }})
