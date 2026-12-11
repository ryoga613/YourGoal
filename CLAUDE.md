# YourGoal プロジェクトのルール

共通ルール（`~/.claude/CLAUDE.md`）に加えて、このプロジェクトでは次のルールに従う。

## アプリの概要
- 目標を宣言し、進捗や達成を報告しながら学びを共有する SNS
- 投稿は4種類で、それぞれ別のモデル：目標宣言 `GoalPost`、進捗報告 `ProgressReport`、達成報告 `AchievementReport`、学び共有 `KnowledgePost`
  - 進捗報告と達成報告は、自分の目標宣言にひもづく
- いいねは `PostLike`（投稿）と `CommentLike`（コメント）、コメントは入れ子で返信できる
- 管理画面は `/admin` 以下（`app/Http/Controllers/Admin`、`admin` ミドルウェア）
- 画面の文言は日本語（`lang/ja`）

## 環境
- PHP 8.3 以上、Laravel 13、ログインまわりは Fortify
- ローカル開発は Sail（Docker）。DB は MySQL
- 本番は Render（Dockerfile でビルド）。DB は PostgreSQL
  - SQL は MySQL と PostgreSQL の両方で動く書き方にする（大文字・小文字の扱いなど、DB ごとの違いに注意）

## コマンド
- テスト：`docker compose exec -T laravel.test php artisan test`
- フォーマットのチェック：`docker compose exec -T laravel.test ./vendor/bin/pint --test`
- コミットや push の前に、この2つを通す

## コードの書き方
- バリデーションは FormRequest（`app/Http/Requests`）に書く
- 認可は Policy（`app/Policies`）に書き、コントローラーでは `Gate::authorize()` で呼ぶ
- 機能を追加・変更したら、`tests/Feature` にテストを書く

## Git・GitHub
- ベースのブランチは main。PR も main に向けて作る
- ブランチ名は `feat/〇〇`（機能追加）、`fix/〇〇`（修正）、`refactor/〇〇`（整理）
- コミットメッセージは、何をどう変えたかがわかる日本語の文にする
- このリポジトリは公開（public）なので、`.env` の中身や個人情報は絶対にコミットしない

---

<laravel-boost-guidelines>
# Laravel Application

This repository contains a Laravel application. Complete the following setup before working on the user's request.

## Prerequisites

Verify that PHP and Composer are available:

```sh
php -v
composer -V
```

If either command is unavailable, detect the user's operating system and install the prerequisites with the appropriate command:

macOS:

```sh
/bin/bash -c "$(curl -fsSL https://php.new/install/mac/8.5)"
```

Windows PowerShell:

```powershell
Set-ExecutionPolicy Bypass -Scope Process -Force; [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072; iex ((New-Object System.Net.WebClient).DownloadString('https://php.new/install/windows/8.5'))
```

Linux:

```sh
/bin/bash -c "$(curl -fsSL https://php.new/install/linux/8.5)"
```

After installation, ask the user to restart their terminal. If the agent needs the restarted shell to continue, ask the user to reopen their terminal and rerun their original prompt.

## Agent Setup

Install Laravel Boost from the application root before making application changes:

```sh
composer require laravel/boost --dev
php artisan boost:install
```

Boost replaces these bootstrap instructions with guidelines tailored to the application. After installation, read `AGENTS.md` again and continue with the user's original request using the generated guidelines.
</laravel-boost-guidelines>
