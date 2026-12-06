---
layout: default
title: インストールとログイン
description: Claude Code をパソコンにインストールし、ログインするまでの手順です。
---
<p class="lead">ターミナルにコマンドを1行貼り付けるだけでインストールできます。ターミナルを使ったことがなくても大丈夫です。</p>

> ターミナルを使わずに試したい場合は、[Claude のデスクトップアプリ](https://code.claude.com/docs/ja/desktop) や Web版（[claude.ai/code](https://claude.ai/code)）からも使えます。

## 手順1：ターミナルを開く

- **Mac**：「アプリケーション」→「ユーティリティ」→「ターミナル」
- **Windows**：スタートメニューで「PowerShell」と検索して開く

## 手順2：インストールコマンドを実行する

使っているパソコンに合わせて、次のコマンドを1つ貼り付けて `Enter` を押します（公式推奨の「ネイティブインストール」）。

**Mac / Linux / WSL**

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

**Windows（PowerShell）**

```powershell
irm https://claude.ai/install.ps1 | iex
```

**Windows（コマンドプロンプト / CMD）**

```batch
curl -fsSL https://claude.ai/install.cmd -o install.cmd && install.cmd && del install.cmd
```

> - ダウンロード中は進み具合が表示されません。終わるまで待ちましょう。
> - Windows では [Git for Windows](https://git-scm.com/downloads/win) を入れておくことが推奨されています。
> - ネイティブインストールは、バックグラウンドで自動的に最新版へ更新されます。

ほかに、Mac の Homebrew（`brew install --cask claude-code`）や Windows の WinGet（`winget install Anthropic.ClaudeCode`）でも入れられます。この2つは自動更新されないので、ときどき手動で更新してください。

## 手順3：インストールできたか確認する

**新しいターミナルウィンドウを開いて** 次を実行します。

```bash
claude --version
```

バージョン番号と `(Claude Code)` が表示されれば成功です。

`claude` が見つからないと言われた場合は、インストール先がパス（PATH）に入っていません。公式の [インストールのトラブルシューティング](https://code.claude.com/docs/en/troubleshoot-install) を見てください。

## 手順4：作業フォルダで起動してログインする

```bash
cd 作業したいフォルダ
claude
```

初回はログインを求められます。表示に従ってブラウザでログインしてください。使えるアカウントは次のとおりです。

- Claude の有料プラン（Pro / Max / Ultra / Team / Enterprise）… おすすめ
- Claude Console（API。前払いクレジット）
- Amazon Bedrock などの企業向けクラウド

ログインすると、バージョン・使用中のモデル・作業フォルダが表示され、入力欄が出てきます。これで準備完了です。

> あとでアカウントを切り替えたいときは、起動中に `/login` と入力します。

## よくあるつまずき

| 症状 | 対処 |
|---|---|
| `claude: command not found` / 認識されない | ターミナルを開き直す。それでもだめならPATHの設定を確認 |
| `The token '&&' is not a valid statement separator` | PowerShell で CMD 用のコマンドを実行している。PowerShell 用を使う |
| `'irm' is not recognized` | CMD で PowerShell 用のコマンドを実行している。CMD 用を使う |
| 設定がおかしい気がする | Claude Code の中で `/doctor` を実行すると、診断と修正案を出してくれる |

参考：[公式クイックスタート](https://code.claude.com/docs/ja/quickstart)
