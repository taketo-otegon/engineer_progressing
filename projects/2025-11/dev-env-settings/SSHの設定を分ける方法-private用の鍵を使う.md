SSHの設定を分ける方法 - private用の鍵を使う

## 概要

同じパソコンで、仕事用とプライベート用で異なるSSH鍵を使い分ける方法。

SSH Configファイルを使って、接続先やパスに応じて自動的に適切なSSH鍵を選択します。

## 設定手順

### 1. private用のSSH鍵を生成

プライベート用の新しいSSH鍵を作成します：

```bash
# private用のSSH鍵を生成（Ed25519形式、推奨）
ssh-keygen -t ed25519 -C "your-private-email@example.com" -f ~/.ssh/id_ed25519_private

# または、RSA形式の場合
ssh-keygen -t rsa -b 4096 -C "your-private-email@example.com" -f ~/.ssh/id_rsa_private
```

パスフレーズを設定することを推奨します。

### 2. SSH Configファイルを編集

`~/.ssh/config`ファイルを作成または編集します：

```
# ========================================
# Private用のGitHub設定
# ========================================
Host github-private
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_private
    IdentitiesOnly yes

# ========================================
# 仕事用のGitHub設定（デフォルト）
# ========================================
Host github.com
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes

# ========================================
# Private用のGitLab設定
# ========================================
Host gitlab-private
    HostName gitlab.com
    User git
    IdentityFile ~/.ssh/id_ed25519_private
    IdentitiesOnly yes

# ========================================
# 仕事用のGitLab設定（デフォルト）
# ========================================
Host gitlab.com
    HostName gitlab.com
    User git
    IdentityFile ~/.ssh/id_ed25519
    IdentitiesOnly yes
```

### 3. GitHubにprivate用の公開鍵を登録

```bash
# 公開鍵の内容を表示（コピーしてGitHubに登録）
cat ~/.ssh/id_ed25519_private.pub
```

1. GitHubにログイン（private用アカウント）
2. Settings → SSH and GPG keys → New SSH key
3. 上記の公開鍵をペースト

### 4. Gitリポジトリのリモート設定

**新規クローンの場合：**

```bash
# github-privateホストを使ってクローン
git clone git@github-private:username/repo.git
```

**既存リポジトリの場合：**

```bash
# 現在のリモートURLを確認
git remote -v

# private用のホスト名に変更
git remote set-url origin git@github-private:username/repo.git
```

### 5. 設定の確認

```bash
# SSH接続テスト
ssh -T git@github-private

# 成功すると以下のようなメッセージが表示される
# Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

## Windowsでの注意点

### パスの書き方

Windowsでも`~`や`/`を使用できます：

```
Host github-private
    HostName github.com
    User git
    IdentityFile C:/Users/your-username/.ssh/id_ed25519_private
    IdentitiesOnly yes
```

### ファイルのパーミッション

Windows 10/11では、`.ssh`ディレクトリと秘密鍵のパーミッションを適切に設定：

```powershell
# PowerShellで実行
icacls "$env:USERPROFILE\.ssh\id_ed25519_private" /inheritance:r
icacls "$env:USERPROFILE\.ssh\id_ed25519_private" /grant:r "$env:USERNAME:R"
```

## 使い分けパターン例

### パターン1: アカウントごとに使い分け

```
# Private用のGitHubアカウント
Host github-private
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_private

# 仕事用のGitHubアカウント
Host github-work
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
```

### パターン2: 組織ごとに使い分け

```
# 特定の組織のリポジトリ用
Host github.com-mycompany
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
```

### パターン3: サーバーごとに使い分け

```
# 自社のGitサーバー
Host git.company.com
    HostName git.company.com
    User git
    IdentityFile ~/.ssh/id_ed25519_work
    Port 22

# 個人のGitサーバー
Host git.personal.com
    HostName git.personal.com
    User git
    IdentityFile ~/.ssh/id_ed25519_private
    Port 22
```

## 便利なSSH Config設定

その他の便利な設定オプション：

```
Host github-private
    HostName github.com
    User git
    IdentityFile ~/.ssh/id_ed25519_private
    IdentitiesOnly yes
    # 接続を保持（高速化）
    ControlMaster auto
    ControlPath ~/.ssh/control-%r@%h:%p
    ControlPersist 600
    # 接続タイムアウト
    ConnectTimeout 10
    # 圧縮を有効化
    Compression yes
```

## トラブルシューティング

### 接続がうまくいかない場合

詳細なログを確認：

```bash
ssh -vvv git@github-private
```

### どの鍵が使われているか確認

```bash
GIT_SSH_COMMAND="ssh -v" git fetch
```

### SSH Agentを使う場合

```bash
# SSH Agentに鍵を追加
ssh-add ~/.ssh/id_ed25519_private

# 登録されている鍵を確認
ssh-add -l
```

## まとめ

1. **private用のSSH鍵を生成**
2. **`~/.ssh/config`でホストごとに鍵を指定**
3. **GitHubなどに公開鍵を登録**
4. **リモートURLでホスト名を指定**（例：`git@github-private:...`）

この方法で、同じパソコンで複数のSSH鍵を使い分けられます。

gitconfigの条件付き設定と組み合わせることで、`Documents/private`配下では自動的にprivate用のユーザー情報と鍵を使用できます。
