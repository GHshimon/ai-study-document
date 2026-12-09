---
layout: default
title: 設定ファイルの置き場所マップ
description: CLAUDE.md、スキル、サブエージェント、フック、MCP の設定ファイルがどこにあるかを一枚にまとめます。
---
<p class="lead">Claude Code の設定は、「自分のすべてのプロジェクト用（ユーザー）」と「そのプロジェクト用」の2か所に置けます。プロジェクト用は Git にコミットすれば、チームで共有できます。</p>

## ユーザー用（ホームフォルダ）

```text
~/                            … ホームフォルダ
├── .claude.json              … MCPサーバー（local / user スコープ）など
└── .claude/
    ├── CLAUDE.md             … 全プロジェクト共通の説明書
    ├── settings.json         … 全プロジェクト共通の設定（権限・フックなど）
    ├── skills/
    │   └── <スキル名>/SKILL.md … 個人のスキル
    ├── agents/
    │   └── <名前>.md         … 個人のサブエージェント
    ├── plugins/              … インストールしたプラグイン
    └── projects/             … 会話の履歴と自動メモリ
```

## プロジェクト用（作業フォルダ）

```text
my-project/
├── CLAUDE.md                 … プロジェクトの説明書（共有）
├── CLAUDE.local.md           … 自分だけのメモ（.gitignore に入れる）
├── .mcp.json                 … MCPサーバー（project スコープ・共有）
└── .claude/
    ├── settings.json         … プロジェクトの設定（共有）
    ├── settings.local.json   … 自分だけの設定（共有しない）
    ├── rules/                … ファイルの種類ごとのルール
    ├── skills/
    │   └── <スキル名>/SKILL.md … プロジェクトのスキル
    └── agents/
        └── <名前>.md         … プロジェクトのサブエージェント
```

## 機能ごとの早見表

| 機能 | ユーザー用 | プロジェクト用 | 確認コマンド |
|---|---|---|---|
| CLAUDE.md | `~/.claude/CLAUDE.md` | `./CLAUDE.md`（または `./.claude/CLAUDE.md`） | `/memory` |
| スキル | `~/.claude/skills/` | `.claude/skills/` | `/skills` |
| サブエージェント | `~/.claude/agents/` | `.claude/agents/` | `/agents` |
| フック・権限 | `~/.claude/settings.json` | `.claude/settings.json` | `/hooks`・`/permissions` |
| MCP | `~/.claude.json` | `.mcp.json` | `/mcp` |
| プラグイン | user スコープ | project スコープ | `/plugin` |

## 同じものが複数あるときの優先順位

- **CLAUDE.md**：すべて合わさって読み込まれる（足し算）
- **スキル・サブエージェント**：同じ名前なら、どれか1つが優先される
- **MCP サーバー**：同じ名前なら local → project → user の順で優先
- **フック**：すべて実行される（足し算）

> 秘密情報（APIキーなど）は、共有するファイル（`.mcp.json`、`.claude/settings.json`）に直接書かないようにしましょう。
{: .warn}

参考：[公式「Explore the .claude directory」](https://code.claude.com/docs/ja/claude-directory)
