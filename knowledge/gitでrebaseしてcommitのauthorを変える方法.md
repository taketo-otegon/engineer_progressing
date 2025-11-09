# gitでrebaseしてcommitのauthorを変える方法

## 概要

既にcommitしてしまった後に、間違ったuser.emailやuser.nameでcommitしていたことに気づいた場合の対処法。
gitのinteractive rebaseを使って、過去のcommitのauthor情報を修正する。

## ⚠️ 注意事項

- **既にpushしたcommitを変更する場合は、force pushが必要になる**
- チーム開発では他のメンバーに影響が出るため、必ず事前に相談する
- 個人開発やまだpushしていない場合は問題なく実行可能
- commit履歴が変わるため、慎重に作業する

## 🔍 現在のcommit履歴を確認

まず、どのcommitを修正する必要があるか確認する：

```bash
# 詳細なcommit履歴を表示
git log --pretty=format:"%h - %an <%ae> : %s" -n 10

# またはシンプルに
git log --oneline -n 10
```

## 🛠️ 方法1: 直近のcommitのみ修正（最も簡単）

### 最後のcommitだけを修正する場合

```bash
# 正しいuser情報を設定
git config user.name "Your Name"
git config user.email "your.email@example.com"

# 最後のcommitのauthorを修正
git commit --amend --reset-author --no-edit
```

### 最後のcommitのメッセージも変更する場合

```bash
git commit --amend --reset-author
# エディタが開くので、必要に応じてメッセージを編集して保存
```

## 🔧 方法2: 複数のcommitを修正（Interactive Rebase）

### 手順

#### 1. Interactive Rebaseを開始

```bash
# 直近2つのcommitを修正する場合
git rebase -i HEAD~2

# 最初のcommitから修正する場合（--rootオプションを使用）
git rebase -i --root

# または、特定のcommit以降を修正する場合
git rebase -i <commit-hash>
```

#### ⚠️ エラー対処：`fatal: invalid upstream 'HEAD~2'`

このエラーが出た場合、リポジトリのcommit数が2つ未満です。

**解決方法：**

```bash
# 全てのcommitを修正対象にする
git rebase -i --root
```

このコマンドで、最初のcommit（initial commit）から全てのcommitが対象になります。

#### 2. エディタで修正したいcommitを指定

エディタが開き、以下のような表示が出る：

```
pick abc1234 First commit message
pick def5678 Second commit message

# Rebase ...
# Commands:
# p, pick = use commit
# e, edit = use commit, but stop for amending
# ...
```

修正したいcommitの `pick` を `edit` (または `e`) に変更：

```
edit abc1234 First commit message
edit def5678 Second commit message
```

保存して閉じる。

#### 3. 各commitでauthorを修正

rebaseが開始され、最初の `edit` 指定したcommitで停止する：

```bash
# 正しいuser情報を設定（必要に応じて）
git config user.name "Your Name"
git config user.email "your.email@example.com"

# authorを修正
git commit --amend --reset-author --no-edit

# 次のcommitへ進む
git rebase --continue
```

次の `edit` 指定したcommitでも同様の操作を繰り返す。

#### 4. 完了確認

```bash
# 修正されたか確認
git log --pretty=format:"%h - %an <%ae> : %s" -n 5
```

## 🚀 方法3: 特定のemailを一括で置換（filter-branch）

### 全履歴から特定のemailを置換

```bash
git filter-branch --env-filter '
OLD_EMAIL="old.email@example.com"
CORRECT_NAME="Your Name"
CORRECT_EMAIL="correct.email@example.com"

if [ "$GIT_COMMITTER_EMAIL" = "$OLD_EMAIL" ]
then
    export GIT_COMMITTER_NAME="$CORRECT_NAME"
    export GIT_COMMITTER_EMAIL="$CORRECT_EMAIL"
fi
if [ "$GIT_AUTHOR_EMAIL" = "$OLD_EMAIL" ]
then
    export GIT_AUTHOR_NAME="$CORRECT_NAME"
    export GIT_AUTHOR_EMAIL="$CORRECT_EMAIL"
fi
' --tag-name-filter cat -- --branches --tags
```

### ⚠️ filter-branchの注意点

- `filter-branch` は古い方法で、gitは `filter-repo` の使用を推奨している
- 大きなリポジトリでは時間がかかる
- バックアップを取ってから実行する

## 🆕 方法4: git filter-repo（推奨・高速）

### インストール

```bash
# pipでインストール
pip install git-filter-repo

# またはHomebrewで（Mac）
brew install git-filter-repo
```

### 使い方

```bash
# 特定のemailを置換
git filter-repo --email-callback '
  return email.replace(b"old.email@example.com", b"new.email@example.com")
'

# または、mailmapファイルを使用
# .mailmapファイルを作成
echo "Correct Name <correct@email.com> Old Name <old@email.com>" > .mailmap
git filter-repo --use-mailmap
```

## 📤 リモートリポジトリへの反映

### まだpushしていない場合

```bash
# 普通にpush
git push origin main
```

### 既にpushしている場合（force pushが必要）

```bash
# ⚠️ 注意：force pushは慎重に！
git push origin main --force

# より安全なforce-with-lease（他の人の変更を上書きしない）
git push origin main --force-with-lease
```

## 🔄 失敗した場合の対処法

### rebase中に問題が発生した場合

```bash
# rebaseを中止して元に戻す
git rebase --abort
```

### 変更前の状態に戻したい場合

```bash
# reflogで履歴を確認
git reflog

# 特定の状態に戻す
git reset --hard HEAD@{n}  # nは戻したい番号
```

## 💡 実践例：2つのcommitのauthorを変更

```bash
# ステップ1: 現在の状態を確認
git log --pretty=format:"%h - %an <%ae> : %s" -n 3

# ステップ2: 正しいuser情報を設定
git config user.name "Your Name"
git config user.email "your.private@email.com"

# ステップ3: 直近2つのcommitをinteractive rebaseで修正
# ⚠️ エラーが出る場合は下の「--root」を使う方法を試す
git rebase -i HEAD~2

# 🔧 エラーが出た場合：全てのcommitを対象にする
git rebase -i --root

# ステップ4: エディタで両方のcommitを「edit」に変更して保存

# ステップ5: 1つ目のcommitを修正
git commit --amend --reset-author --no-edit
git rebase --continue

# ステップ6: 2つ目のcommitを修正
git commit --amend --reset-author --no-edit
git rebase --continue

# ステップ7: 結果を確認
git log --pretty=format:"%h - %an <%ae> : %s" -n 3

# ステップ8: リモートに反映（force pushが必要）
git push origin main --force-with-lease
```

## 📋 チェックリスト

author修正前に確認すべき項目：

- [ ] 正しいuser.nameとuser.emailを設定済み
- [ ] どのcommitを修正するか特定済み
- [ ] リモートにpush済みかどうか確認
- [ ] チーム開発の場合は、メンバーに確認済み
- [ ] バックアップまたはブランチを作成済み（念のため）

## 🔗 関連ドキュメント

- [gitでcommitするuserをprivateとして使う方法](./gitでcommitするuserをprivateとして使う方法.md)
- [SSHの設定を分ける方法-private用の鍵を使う](./SSHの設定を分ける方法-private用の鍵を使う.md)

## 参考リンク

- [Git公式ドキュメント - git-rebase](https://git-scm.com/docs/git-rebase)
- [Git公式ドキュメント - git-filter-repo](https://github.com/newren/git-filter-repo)
- [GitHub - Changing author info](https://docs.github.com/en/account-and-profile/setting-up-and-managing-your-personal-account-on-github/managing-email-preferences/setting-your-commit-email-address)

