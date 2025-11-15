gitでcommitするuserをprivateとして使う方法

## 概要

`Documents/private`配下のすべてのGitリポジトリで、自動的にprivate用のユーザー情報を使ってcommitする方法。

Gitの**条件付き設定（Conditional Includes）**機能を使用します。

## 設定手順

### 1. private用の設定ファイルを作成

`~/.gitconfig-private`というファイルを作成（ホームディレクトリに配置）

```
[user]
    name = Your Private Name
    email = your-private-email@example.com
```

### 2. グローバルのgitconfigに条件付き設定を追加

`~/.gitconfig`に以下を追加：

```
[includeIf "gitdir:~/Documents/private/"]
    path = ~/.gitconfig-private
```

**Windowsの場合**は、パスの書き方に注意：

```
[includeIf "gitdir:C:/Users/your-username/Documents/private/"]
    path = C:/Users/your-username/.gitconfig-private
```

または、相対パスも使用可能：

```
[includeIf "gitdir:~/Documents/private/"]
    path = ~/.gitconfig-private
```

### 3. 設定の確認

`Documents/private`配下のリポジトリで以下を実行：

```bash
cd ~/Documents/private/your-repo
git config user.name
git config user.email
```

private用の名前とメールアドレスが表示されればOK。

## 注意点

- `gitdir:`の後のパスは**スラッシュ（/）で終わる**必要があります（サブディレクトリすべてに適用するため）
- Windowsでもパス区切りは`/`（バックスラッシュではない）
- `~`は自動的にホームディレクトリに展開されます
- 設定は既存のリポジトリにも即座に適用されます（`.git/config`を変更する必要なし）

## 動作確認

以下のコマンドで、条件付き設定が正しく読み込まれているか確認できます：

```bash
# private配下のリポジトリで実行
cd ~/Documents/private/some-repo
git config --list --show-origin | grep user
```

`~/.gitconfig-private`から読み込まれていることが確認できます。
