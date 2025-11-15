# GitHub CLIの使い方

## 概要

GitHub CLI（`gh`）は、コマンドラインからGitHubの機能を操作できる公式ツールです。ブラウザを開かずに、Issueの作成、Pull Requestの管理、リポジトリの操作などが可能になります。

**主なメリット：**
- ブラウザを開かずにGitHub操作ができる
- スクリプト化しやすい
- ターミナルから直接操作できて効率的

## インストール

### Windows

#### 方法1: wingetを使用（推奨）

```bash
winget install --id GitHub.cli
```

#### 方法2: Scoopを使用

```bash
scoop install gh
```

#### 方法3: Chocolateyを使用

```bash
choco install gh
```

### macOS

```bash
brew install gh
```

### Linux

```bash
# Debian/Ubuntu
sudo apt install gh

# Fedora
sudo dnf install gh

# Arch Linux
sudo pacman -S github-cli
```

### インストール確認

```bash
gh --version
```

## 初期設定（認証）

### 1. ログイン

```bash
gh auth login
```

対話形式で以下を選択：
- **GitHub.com** を選択
- **HTTPS** または **SSH** を選択（通常はHTTPS）
- **Git credential helper** を有効化するか選択
- **ブラウザで認証** または **トークン入力** を選択

### 2. 認証状態の確認

```bash
gh auth status
```

### 3. ログアウト

```bash
gh auth logout
```

## 基本的なコマンド

### リポジトリ操作

#### リポジトリのクローン

```bash
# 現在のディレクトリ名でクローン
gh repo clone owner/repo-name

# 別名でクローン
gh repo clone owner/repo-name my-project
```

#### リポジトリの作成

```bash
# 現在のディレクトリをリポジトリとして作成
gh repo create my-repo --public

# プライベートリポジトリとして作成
gh repo create my-repo --private

# リモートを追加せずに作成のみ
gh repo create my-repo --public --source=. --remote=origin
```

#### リポジトリ情報の表示

```bash
gh repo view

# 別のリポジトリを表示
gh repo view owner/repo-name
```

### Issue操作

#### Issueの一覧表示

```bash
# 現在のリポジトリのIssue一覧
gh issue list

# オープンなIssueのみ
gh issue list --state open

# クローズ済みのIssue
gh issue list --state closed

# 自分にアサインされているIssue
gh issue list --assignee @me
```

#### Issueの作成

```bash
# 対話形式で作成
gh issue create

# タイトルと本文を指定して作成
gh issue create --title "バグ修正" --body "説明文"

# Markdownファイルから本文を読み込む
gh issue create --title "バグ修正" --body-file issue-body.md

# ラベルを付けて作成
gh issue create --title "新機能" --body "説明" --label "enhancement"

# アサインして作成
gh issue create --title "タスク" --body "説明" --assignee @me

# Markdownファイルから本文を読み込み、ラベルも付ける
gh issue create --title "新機能" --body-file feature.md --label "enhancement"
```

**Markdownファイルから作成する例：**

`issue-template.md`というファイルがある場合：

```markdown
# バグの概要

## 再現手順
1. 手順1
2. 手順2

## 期待される動作
期待される動作の説明

## 実際の動作
実際の動作の説明

## 環境
- OS: Windows 11
- バージョン: 1.0.0
```

このファイルからIssueを作成：

```bash
gh issue create --title "バグ修正: タイトル" --body-file issue-template.md
```

**タイトルもMarkdownファイルから取得する場合：**

Markdownファイルの最初の行（`# タイトル`）をタイトルとして使用したい場合：

```bash
# 最初の行（# で始まる行）をタイトルとして取得
TITLE=$(head -n 1 issue-template.md | sed 's/^# //')
gh issue create --title "$TITLE" --body-file issue-template.md
```

PowerShellの場合（日本語を含む場合）：

```powershell
# エンコーディングを設定
$OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

# 最初の行からタイトルを取得（UTF-8で読み込む）
$title = (Get-Content issue-template.md -Encoding UTF8 -First 1) -replace '^#\s+', ''
gh issue create --title $title --body-file issue-template.md
```

**⚠️ 日本語使用時の注意点：**

PowerShellで日本語のタイトルを直接コマンドライン引数として渡すと、文字化けする可能性があります。以下の方法を推奨します：

1. **タイトルもファイルから読み込む**（上記の方法）
2. **英語のタイトルを使用する**
3. **作成後にブラウザで確認**（`gh issue view <番号> --web`）

ターミナル上で文字化けしていても、GitHub上では正しく表示されている場合があります。必ずブラウザで確認してください。

#### Issueの表示

```bash
# Issue番号を指定
gh issue view 123

# ブラウザで開く
gh issue view 123 --web
```

#### Issueのクローズ

```bash
gh issue close 123
```

#### Issueのコメント追加

```bash
gh issue comment 123 --body "コメント内容"
```

#### Issueの編集・更新

既存のIssueのタイトルや本文を更新できます：

```bash
# タイトルを変更
gh issue edit 123 --title "新しいタイトル"

# 本文を変更
gh issue edit 123 --body "新しい本文"

# Markdownファイルから本文を読み込んで更新
gh issue edit 123 --body-file updated-body.md

# タイトルと本文を同時に更新
gh issue edit 123 --title "新しいタイトル" --body-file updated-body.md

# ラベルを追加・削除
gh issue edit 123 --add-label "bug" --remove-label "enhancement"

# アサインを追加・削除
gh issue edit 123 --add-assignee @me --remove-assignee username

# マイルストーンを設定
gh issue edit 123 --milestone "Version 1.0"
```

**Markdownファイルから本文を更新する例：**

```powershell
# エンコーディングを設定
$OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

# Markdownファイルから本文を読み込んで更新
gh issue edit 123 --body-file issues/updated-issue.md
```

**注意点：**
- `--body`と`--body-file`は既存の本文を完全に置き換えます（追記ではありません）
- 追記したい場合は、まず現在の本文を取得してから編集する必要があります

### Pull Request操作

#### PRの一覧表示

```bash
# 現在のリポジトリのPR一覧
gh pr list

# オープンなPRのみ
gh pr list --state open

# 自分が作成したPR
gh pr list --author @me
```

#### PRの作成

```bash
# 対話形式で作成
gh pr create

# タイトルと本文を指定
gh pr create --title "機能追加" --body "説明文"

# Markdownファイルから本文を読み込む
gh pr create --title "機能追加" --body-file pr-description.md

# ブランチを指定
gh pr create --base main --head feature-branch

# レビュアーを指定
gh pr create --title "PR" --body "説明" --reviewer username

# ラベルを付けて作成
gh pr create --title "PR" --body "説明" --label "bug"

# Markdownファイルから本文を読み込み、レビュアーも指定
gh pr create --title "機能追加" --body-file pr-description.md --reviewer username
```

**MarkdownファイルからPRを作成する例：**

`pr-template.md`というファイルがある場合：

```markdown
# 変更内容

## 概要
このPRでは、新機能を追加しました。

## 変更点
- 機能Aを追加
- 機能Bを改善

## テスト
- [ ] 単体テストを追加
- [ ] 統合テストを実行

## 関連Issue
Closes #123
```

このファイルからPRを作成：

```bash
gh pr create --title "新機能追加" --body-file pr-template.md
```

**タイトルもMarkdownファイルから取得する場合：**

```bash
# 最初の行（# で始まる行）をタイトルとして取得
TITLE=$(head -n 1 pr-template.md | sed 's/^# //')
gh pr create --title "$TITLE" --body-file pr-template.md
```

PowerShellの場合（日本語を含む場合）：

```powershell
# エンコーディングを設定
$OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

# 最初の行からタイトルを取得（UTF-8で読み込む）
$title = (Get-Content pr-template.md -Encoding UTF8 -First 1) -replace '^#\s+', ''
gh pr create --title $title --body-file pr-template.md
```

**⚠️ 日本語使用時の注意点：**

PowerShellで日本語のタイトルを直接コマンドライン引数として渡すと、文字化けする可能性があります。以下の方法を推奨します：

1. **タイトルもファイルから読み込む**（上記の方法）
2. **英語のタイトルを使用する**
3. **作成後にブラウザで確認**（`gh pr view <番号> --web`）

ターミナル上で文字化けしていても、GitHub上では正しく表示されている場合があります。必ずブラウザで確認してください。

#### PRの表示

```bash
# PR番号を指定
gh pr view 456

# ブラウザで開く
gh pr view 456 --web

# 差分を表示
gh pr diff 456
```

#### PRの編集・更新

既存のPRのタイトルや本文を更新できます：

```bash
# タイトルを変更
gh pr edit 456 --title "新しいタイトル"

# 本文を変更
gh pr edit 456 --body "新しい本文"

# Markdownファイルから本文を読み込んで更新
gh pr edit 456 --body-file updated-pr.md

# タイトルと本文を同時に更新
gh pr edit 456 --title "新しいタイトル" --body-file updated-pr.md

# ラベルを追加・削除
gh pr edit 456 --add-label "bug" --remove-label "enhancement"

# レビュアーを追加・削除
gh pr edit 456 --add-reviewer username --remove-reviewer username2

# マイルストーンを設定
gh pr edit 456 --milestone "Version 1.0"
```

**Markdownファイルから本文を更新する例：**

```powershell
# エンコーディングを設定
$OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8

# Markdownファイルから本文を読み込んで更新
gh pr edit 456 --body-file pr/updated-pr.md
```

**注意点：**
- `--body`と`--body-file`は既存の本文を完全に置き換えます（追記ではありません）
- 追記したい場合は、まず現在の本文を取得してから編集する必要があります

#### PRのマージ

```bash
# マージ（デフォルトはマージコミット）
gh pr merge 456

# スカッシュマージ
gh pr merge 456 --squash

# リベースマージ
gh pr merge 456 --rebase

# マージせずにクローズ
gh pr close 456
```

#### PRのチェックアウト

```bash
# PRのブランチをローカルにチェックアウト
gh pr checkout 456
```

### ブランチ操作

#### ブランチの一覧

```bash
gh branch list
```

#### ブランチの作成

```bash
gh branch create feature-branch
```

### リリース操作

#### リリースの一覧

```bash
gh release list
```

#### リリースの作成

```bash
# 対話形式で作成
gh release create

# タグとタイトルを指定
gh release create v1.0.0 --title "Version 1.0.0" --notes "リリースノート"

# ファイルを添付
gh release create v1.0.0 --title "v1.0.0" --notes "ノート" dist.zip
```

## 便利な使い方

### エイリアスの設定

よく使うコマンドを短縮できます：

```bash
# エイリアス一覧
gh alias list

# エイリアスの追加
gh alias set prs "pr list --state open"
gh alias set issues "issue list --assignee @me"

# 使用例
gh prs
gh issues
```

### 設定の確認・変更

```bash
# 設定の表示
gh config list

# 設定の変更
gh config set editor "code --wait"
gh config set pager "less -R"
```

### ブラウザで開く

```bash
# リポジトリをブラウザで開く
gh repo view --web

# Issueをブラウザで開く
gh issue view 123 --web

# PRをブラウザで開く
gh pr view 456 --web
```

### 検索

```bash
# リポジトリを検索
gh search repos "keyword"

# Issueを検索
gh search issues "keyword"

# PRを検索
gh search prs "keyword"
```

## 実用的なワークフロー例

### 1. 新しい機能開発の流れ

```bash
# 1. ブランチを作成
gh branch create feature/new-feature

# 2. Issueを作成
gh issue create --title "新機能実装" --body "説明" --label "enhancement"

# 3. 開発・コミット...

# 4. PRを作成
gh pr create --title "新機能実装" --body "Issue #123 に対応" --label "enhancement"

# 5. PRを確認
gh pr view --web

# 6. マージ後、Issueをクローズ
gh issue close 123
```

### 2. バグ修正の流れ

```bash
# 1. Issueを作成
gh issue create --title "バグ修正" --body "再現手順..." --label "bug"

# 2. ブランチを作成
gh branch create fix/bug-fix

# 3. 修正・コミット...

# 4. PRを作成（Issueとリンク）
gh pr create --title "バグ修正" --body "Fixes #123" --label "bug"

# 5. マージ後、自動的にIssueがクローズされる（Fixes #123 の記述により）
```

### 3. 日々の作業確認

```bash
# 自分にアサインされているIssueを確認
gh issue list --assignee @me

# オープンなPRを確認
gh pr list --state open

# レビュー待ちのPRを確認
gh pr list --review-requested @me
```

## トラブルシューティング

### 認証エラーが発生する場合

```bash
# 認証状態を確認
gh auth status

# 再ログイン
gh auth login

# トークンを確認・更新
gh auth refresh
```

### 日本語のタイトルや本文が文字化けする場合

#### 症状
- IssueやPRのタイトルに日本語を使うと文字化けする
- PowerShellのターミナルで実行すると文字が正しく表示されない

#### 原因
PowerShellのデフォルトエンコーディングがUTF-8ではないため、GitHub CLIに渡される日本語が正しくエンコードされない

#### 解決方法

**方法1: エンコーディングを設定してから実行（推奨）**

```powershell
# PowerShellのエンコーディングをUTF-8に設定
$OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::InputEncoding = [System.Text.Encoding]::UTF8

# その後、通常通りコマンドを実行
gh issue create --title "日本語タイトル" --body "本文"
```

**方法2: Markdownファイルから読み込む（最も確実）**

日本語を含む内容は、UTF-8で保存したMarkdownファイルから読み込むと確実です：

```powershell
# UTF-8で保存したMarkdownファイルから読み込む
gh issue create --title "タイトル" --body-file issue-body.md
```

**方法3: PowerShellプロファイルに設定を追加（永続的）**

```powershell
# プロファイルを開く
notepad $PROFILE

# 以下を追加
$OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::InputEncoding = [System.Text.Encoding]::UTF8
chcp 65001 | Out-Null
```

**方法4: 環境変数を設定**

```powershell
# セッション開始時に実行
$env:PYTHONIOENCODING = "utf-8"
$env:LANG = "ja_JP.UTF-8"
```

**確認方法**

```powershell
# 作成したIssueを確認（JSON形式で見ると正確）
gh issue view <番号> --json title,body | ConvertFrom-Json

# ブラウザで確認（最も確実）
gh issue view <番号> --web
```

**注意点**
- GitHub上では正しく表示されている可能性があります（ブラウザで確認推奨）
- ターミナルの表示が文字化けしていても、実際のデータは正しい場合があります
- Markdownファイルは必ずUTF-8で保存してください

### リポジトリが見つからない場合

```bash
# 現在のディレクトリがGitリポジトリか確認
git remote -v

# リモートが設定されていない場合
git remote add origin https://github.com/owner/repo.git

# または、ghでリポジトリを作成
gh repo create --source=. --remote=origin --public
```

### コマンドが見つからない場合

#### 症状
- 通常のコマンドライン（PowerShell/CMD）では`gh`が使えるが、Cursor内のターミナルでは`gh: command not found`エラーが出る

#### 原因
Cursorのターミナルが起動時に読み込む環境変数（PATH）に、GitHub CLIのインストールパスが含まれていない

#### 解決方法

**方法1: Cursorを再起動（最も簡単）**

インストール直後は、Cursorを完全に再起動することで環境変数が再読み込みされます。

**方法2: システムの環境変数にPATHを追加（推奨）**

1. Windowsの設定を開く
   - `Win + X` → 「システム」→ 「詳細情報」→ 「システムの詳細設定」
   - または、コントロールパネル → 「システム」→ 「システムの詳細設定」

2. 「環境変数」ボタンをクリック

3. 「システム環境変数」または「ユーザー環境変数」の「Path」を選択して「編集」

4. 「新規」をクリックして以下を追加：
   ```
   C:\Program Files\GitHub CLI
   ```

5. 「OK」をクリックしてすべてのダイアログを閉じる

6. **Cursorを完全に再起動**（重要：再起動しないと反映されません）

**方法3: 現在のターミナルセッションで一時的に追加**

```powershell
# 現在のセッションでのみ有効（ターミナルを閉じると消える）
$env:PATH += ";C:\Program Files\GitHub CLI"

# 動作確認
gh --version
```

**方法4: PowerShellプロファイルに追加（永続的）**

```powershell
# プロファイルのパスを確認
$PROFILE

# プロファイルに以下を追加（ファイルが存在しない場合は作成）
Add-Content $PROFILE '$env:PATH += ";C:\Program Files\GitHub CLI"'
```

**確認方法**

```bash
# バージョンを確認
gh --version

# インストール場所を確認
where.exe gh
# または
Get-Command gh | Select-Object -ExpandProperty Source
```

**アップデート方法**

```bash
# Windows (winget)
winget upgrade --id GitHub.cli

# macOS
brew upgrade gh

# Linux
sudo apt update && sudo apt upgrade gh
```

## 参考リンク

- [GitHub CLI公式ドキュメント](https://cli.github.com/manual/)
- [GitHub CLI GitHubリポジトリ](https://github.com/cli/cli)

## よく使うコマンド一覧（チートシート）

```bash
# 認証
gh auth login
gh auth status
gh auth logout

# リポジトリ
gh repo clone owner/repo
gh repo create my-repo --public
gh repo view

# Issue
gh issue list
gh issue create --title "タイトル" --body "本文"
gh issue view 123
gh issue close 123

# Pull Request
gh pr list
gh pr create --title "タイトル" --body "本文"
gh pr view 456
gh pr merge 456
gh pr checkout 456

# その他
gh alias list
gh config list
gh search repos "keyword"
```


