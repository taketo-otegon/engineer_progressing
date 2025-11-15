# GitHubで成長記録を管理する方法

## 概要

GitHubの各機能（Issue、Project、Pull Request）を活用して、学習記録や成長記録を体系的に管理する方法。

GitHubをただのコード管理ツールではなく、**個人の学習・成長プラットフォーム**として活用します。

## なぜGitHubを使うのか

✅ **可視化** - GitHub ContributionsでコミットやIssueの活動が見える化される

✅ **追跡性** - いつ何を学んだか、どう成長したかの履歴が残る

✅ **検索性** - Issue、PRでラベルやマイルストーンを活用し、後から探しやすい

✅ **振り返り** - GitHub Projectでカンバンボード形式で進捗管理

✅ **ポートフォリオ** - 公開リポジトリにすれば、学習の姿勢をアピールできる

## 基本的な運用フロー

```
学習テーマの発見
    ↓
GitHub Issueで課題を立てる
    ↓
GitHub Projectでタスク管理
    ↓
ブランチを切って学習・実践
    ↓
マークダウンでナレッジをまとめる
    ↓
Pull Requestで振り返り
    ↓
マージして完了（Issueクローズ）
```

## 0. 初期設定（最初に1回だけ実施）

まず最初に、GitHubリポジトリの基本設定を行います。

### ステップ1: リポジトリの作成

#### 1-1. GitHub.comにアクセス

ブラウザで https://github.com にアクセスし、ログインします。

#### 1-2. 新しいリポジトリを作成

1. 右上の「+」アイコンをクリック
2. 「New repository」を選択
3. 以下の項目を入力：

```
Repository name: engineer-progress
Description: 私の学習記録と成長の記録
Public/Private: お好みで（公開する場合はPublic、非公開ならPrivate）
✅ Add a README file にチェック
.gitignore template: なし（または必要に応じて選択）
License: MIT License（お好みで）
```

4. 「Create repository」をクリック

#### 1-3. ローカルにクローン

ターミナル（PowerShell）で以下を実行：

```powershell
# リポジトリをクローン
cd ~\Documents\private
git clone https://github.com/your-username/engineer-progress.git
cd engineer-progress

# フォルダ構造を作成
mkdir knowledge, daily-note, weekly, summary, thoughts, examples
```

### ステップ2: ラベルの作成

#### 2-1. ラベル画面に移動

1. リポジトリページで「Issues」タブをクリック
2. 「Labels」ボタンをクリック（右側にあります）

#### 2-2. ラベルを追加

「New label」をクリックして、以下のラベルを1つずつ追加：

**学習タイプのラベル：**

```
Label name: 📚 learning
Description: 学習中のテーマ
Color: #0075ca（青色）
```

```
Label name: 💡 knowledge
Description: ナレッジとしてまとめる
Color: #7057ff（紫色）
```

```
Label name: 🔧 practice
Description: 実践・手を動かす系
Color: #008672（緑色）
```

```
Label name: 🐛 troubleshooting
Description: エラー解決・トラブルシューティング
Color: #d73a4a（赤色）
```

```
Label name: 📝 summary
Description: 週次・月次の振り返り
Color: #0e8a16（濃い緑）
```

**技術カテゴリのラベル：**

```
Label name: frontend
Description: フロントエンド技術
Color: #fbca04（黄色）
```

```
Label name: backend
Description: バックエンド技術
Color: #d93f0b（オレンジ）
```

```
Label name: devops
Description: インフラ・DevOps
Color: #5319e7（紫）
```

### ステップ3: Issueテンプレートの作成

#### 3-1. .githubフォルダを作成

ローカルのリポジトリで以下を実行：

```powershell
# .githubディレクトリとサブディレクトリを作成
mkdir .github\ISSUE_TEMPLATE
```

#### 3-2. テンプレートファイルを作成

`.github\ISSUE_TEMPLATE\learning.md`を作成し、以下を記述：

```markdown
---
name: 学習課題
about: 新しく学習したいテーマを記録
title: '[LEARNING] '
labels: '📚 learning'
assignees: ''
---

## 目的
<!-- なぜこれを学ぶのか、どんな目標があるか -->

## 学習リソース
- [ ] 公式ドキュメントを読む
- [ ] 関連記事を読む
- [ ] チュートリアルを実施

## 成果物
<!-- 何を作る・まとめるか -->
- [ ] knowledge/○○.md（ナレッジファイル）
- [ ] examples/○○/（サンプルコード）

## 期限
<!-- いつまでに完了するか（例：2週間以内） -->

## 参考リンク
<!-- 関連する記事やドキュメントのURL -->
```

#### 3-3. コミットしてプッシュ

```powershell
git add .github/
git commit -m "Add: Issue template for learning tasks"
git push origin main
```

### ステップ4: GitHub Projectの作成

#### 4-1. Projectsタブに移動

1. リポジトリページで「Projects」タブをクリック
2. 「New project」（または「Link a project」の下の「New project」）をクリック

#### 4-2. プロジェクトタイプを選択

1. 「Board」を選択（カンバン形式）
2. 「Create」をクリック

#### 4-3. プロジェクト名を設定

```
Project name: 学習管理ボード
Description: 学習の進捗を管理するカンバンボード
```

#### 4-4. カラムをカスタマイズ

デフォルトで「Todo」「In Progress」「Done」の3つのカラムがあります。
これに「Backlog」を追加します。

1. 一番左の「+ Add column」をクリック
2. Column name: `📋 Backlog`
3. 「Create column」をクリック

カラムをドラッグして以下の順番に並べ替え：

```
📋 Backlog → 🎯 Todo → 🚀 In Progress → ✅ Done
```

#### 4-5. カラム名を変更（オプション）

各カラムの「...」メニューから「Edit column」で名前を変更できます：

- `Todo` → `🎯 Todo`
- `In Progress` → `🚀 In Progress`
- `Done` → `✅ Done`

#### 4-6. 自動化を設定

各カラムの「...」メニューから「Manage automation」を選択：

**📋 Backlog カラム：**
- ✅ `Newly added` - 新しく追加されたIssue/PRを自動的に追加

**🚀 In Progress カラム：**
- ✅ `Pull request opened` - PRが作成されたら移動

**✅ Done カラム：**
- ✅ `Issue closed` - Issueがクローズされたら移動
- ✅ `Pull request merged` - PRがマージされたら移動

### ステップ5: Pull Requestテンプレートの作成

`.github\PULL_REQUEST_TEMPLATE.md`を作成：

```markdown
## 関連Issue
Closes #

## 学習内容
<!-- 何を学んだか、どんな技術を習得したか -->

## まとめたナレッジ
<!-- 追加・更新したファイル -->
- [ ] knowledge/○○.md
- [ ] daily-note/2025-11-XX.md

## 学んだこと（振り返り）

### 💡 新しく理解したこと
<!-- 今回の学習で初めて理解できたこと -->

### 🤔 まだ理解が浅い部分
<!-- もう少し深掘りが必要な部分、疑問点 -->

### 🎯 次のアクションアイテム
<!-- 次に取り組むべきこと、関連して学びたいこと -->

## 所要時間
学習時間: 約○時間

## チェックリスト
- [ ] ナレッジファイルに参考リンクを記載した
- [ ] コードサンプルは動作確認済み
- [ ] 自分が後で読んでも理解できる内容になっている
```

コミットしてプッシュ：

```powershell
git add .github/PULL_REQUEST_TEMPLATE.md
git commit -m "Add: Pull Request template for learning review"
git push origin main
```

これで初期設定は完了です！

## 1. GitHub Issue - 学習課題の管理

### 基本的な使い方

**Issue = 学習したいテーマや課題**として扱います。

### Issueの作成（詳細手順）

#### ステップ1: Issueページに移動

1. GitHubのリポジトリページを開く
2. 「Issues」タブをクリック
3. 緑色の「New issue」ボタンをクリック

#### ステップ2: テンプレートを選択

作成したテンプレートが表示されます：

- 「学習課題」の「Get started」ボタンをクリック
- （テンプレートを使わない場合は「Open a blank issue」）

#### ステップ3: Issueを記入

**タイトル例：**

```
[LEARNING] React Hooksの理解を深める
```

**本文例：**

```markdown
## 目的
useState、useEffect、useContextなどの基本的なHooksを実践的に理解する。
TODOアプリを作りながら、各Hookの使いどころを学ぶ。

## 学習リソース
- [ ] [React公式ドキュメント - Hooks](https://ja.react.dev/reference/react)
- [ ] Udemyの「React完全ガイド」セクション5-7
- [ ] サンプルアプリを自分で実装

## 成果物
- [ ] knowledge/React-Hooksの使い方.md（学習ノート）
- [ ] examples/react-hooks-todo/（TODOアプリのコード）
- [ ] daily-note/に学習の過程を記録

## 期限
2週間以内（〜2025-11-23）

## 参考リンク
- https://ja.react.dev/reference/react
- https://zenn.dev/miko/articles/react-hooks-guide
```

#### ステップ4: ラベルを設定

右サイドバーの「Labels」をクリックして、適切なラベルを選択：

- ✅ `📚 learning`（学習中）
- ✅ `frontend`（フロントエンド）
- ✅ `💡 knowledge`（ナレッジまとめ）

#### ステップ5: マイルストーンを設定（オプション）

右サイドバーの「Milestone」をクリックして、該当する目標を選択：

- 例：`2025年11月の学習目標`

#### ステップ6: Projectに追加

右サイドバーの「Projects」をクリックして、「学習管理ボード」を選択。

自動的に「📋 Backlog」カラムに追加されます。

#### ステップ7: Issueを作成

「Submit new issue」ボタンをクリック。

**これでIssue #1が作成されました！**

### Issue番号の確認

作成されたIssueには、`#1`のように番号が自動的に割り振られます。
この番号は、後でコミットメッセージやPRで使用します。

### ラベルの活用

学習テーマをカテゴライズするため、ラベルを設定します。

**推奨ラベル例：**

| ラベル | 用途 | 色 |
|--------|------|-----|
| `📚 learning` | 学習中のテーマ | `#0075ca` |
| `💡 knowledge` | ナレッジとしてまとめる | `#7057ff` |
| `🔧 practice` | 実践・手を動かす系 | `#008672` |
| `🐛 troubleshooting` | エラー解決・トラブルシューティング | `#d73a4a` |
| `📝 summary` | 週次・月次の振り返り | `#0e8a16` |
| `frontend` | フロントエンド技術 | `#fbca04` |
| `backend` | バックエンド技術 | `#d93f0b` |
| `devops` | インフラ・DevOps | `#5319e7` |

### マイルストーンの活用

期間や目標でグループ化します。

**マイルストーン例：**

- `2025年11月の学習目標`
- `Q4の重点テーマ`
- `React完全理解への道`
- `AWS認定資格取得`

### テンプレートの作成

`.github/ISSUE_TEMPLATE/learning.md`を作成：

```markdown
---
name: 学習課題
about: 新しく学習したいテーマを記録
title: '[LEARNING] '
labels: '📚 learning'
assignees: ''
---

## 目的
<!-- なぜこれを学ぶのか -->

## 学習リソース
- [ ] 
- [ ] 

## 成果物
<!-- 何を作る・まとめるか -->

## 期限
<!-- いつまでに完了するか -->

## 参考リンク
<!-- 関連する記事やドキュメント -->
```

## 2. GitHub Project - 学習の進捗管理

### プロジェクトボードの作成

**リポジトリ → Projects → New project**

**推奨構成：Board（カンバン方式）**

```
📋 Backlog    → 🎯 Todo    → 🚀 In Progress    → ✅ Done
   学習候補        今週やる        学習中              完了
```

### カラムの活用方法

#### 📋 Backlog（学びたいことリスト）

- 興味があるテーマ
- 将来やりたい技術
- まだ優先度が決まっていないIssue

#### 🎯 Todo（今週/今月の目標）

- 今週取り組むIssue
- 期限が近いもの
- 優先度が高いもの

#### 🚀 In Progress（学習中）

- 現在進行中のIssue
- **同時に3つ以内**に絞る（集中するため）
- ブランチが切られている状態

#### ✅ Done（完了）

- PRがマージされた
- ナレッジがまとまった
- Issueがクローズされた

### 自動化の設定

**GitHub Projectの自動化機能を使う：**

- Issue作成時 → 自動的に`📋 Backlog`に追加
- Pull Request作成時 → `🚀 In Progress`に移動
- Pull Requestマージ時 → `✅ Done`に移動
- Issueクローズ時 → `✅ Done`に移動

### プロジェクトビューのカスタマイズ

**フィルター例：**

```
# 今週の学習（ラベルでフィルター）
label:📚 learning is:open

# トラブルシューティング中の課題
label:🐛 troubleshooting is:open

# 完了した学習（今月）
is:closed closed:>2025-11-01
```

## 3. Pull Request - 学習の振り返りと記録

### PRの作成方法

#### ステップ1: ブランチを切る

```bash
# Issueに対応するブランチを作成
git checkout -b learning/react-hooks-#12
```

命名規則：`learning/<テーマ>-#<Issue番号>`

#### ステップ2: 学習内容をコミット

```bash
# ナレッジファイルの追加
git add knowledge/React-Hooksの使い方.md

# コミットメッセージにIssue番号を含める
git commit -m "Add: React Hooksの学習まとめ #12"
```

**コミットメッセージの規約：**

```
Add: 新しいナレッジの追加
Update: 既存ナレッジの更新
Fix: 間違いの修正
Refactor: 構成の変更
```

#### ステップ3: PRを作成

```bash
git push origin learning/react-hooks-#12
```

GitHub上でPull Requestを作成します。

### PRの説明テンプレート

`.github/PULL_REQUEST_TEMPLATE.md`を作成：

```markdown
## 関連Issue
Closes #

## 学習内容
<!-- 何を学んだか -->

## まとめたナレッジ
<!-- 追加・更新したファイル -->
- [ ] knowledge/○○.md
- [ ] daily-note/2025-11-XX.md

## 学んだこと（振り返り）
### 💡 新しく理解したこと


### 🤔 まだ理解が浅い部分


### 🎯 次のアクションアイテム


## 所要時間
学習時間: 約○時間
```

### PRのレビューを自分で行う

**セルフレビューの観点：**

✅ ナレッジは理解しやすくまとまっているか？

✅ コードサンプルは動作するか？

✅ 参考リンクは記載されているか？

✅ 次に自分が見返したときに分かりやすいか？

### マージと完了

```bash
# PRをマージ
# GitHub上で "Merge pull request" をクリック

# ローカルのmainブランチを更新
git checkout main
git pull origin main

# 作業ブランチを削除
git branch -d learning/react-hooks-#12
```

## 4. 実践的な運用例（完全ガイド）

ここでは、実際に「React Hooksを学ぶ」という例で、最初から最後までの流れを詳しく説明します。

### 🎯 完全な実例：React Hooksを学ぶ

#### ステップ1: Issueを作成（月曜日）

1. GitHubの「Issues」タブ → 「New issue」
2. テンプレート「学習課題」を選択
3. 以下の内容で作成：

```markdown
タイトル: [LEARNING] React Hooksの理解を深める

## 目的
useState、useEffect、useContextを実践的に理解する

## 学習リソース
- [ ] React公式ドキュメントを読む
- [ ] TODOアプリを作成

## 成果物
- [ ] knowledge/React-Hooksの使い方.md
- [ ] examples/react-hooks-todo/

## 期限
1週間以内（〜2025-11-16）
```

ラベル：`📚 learning`, `frontend`

→ **Issue #1 が作成され、自動的にProjectの「📋 Backlog」に追加されます**

#### ステップ2: 学習を開始（火曜日）

**2-1. Projectで管理**

1. 「Projects」タブ → 「学習管理ボード」を開く
2. Issue #1のカードを「📋 Backlog」から「🚀 In Progress」にドラッグ

**2-2. ブランチを作成**

ローカルのターミナルで：

```powershell
# 最新のmainブランチを取得
git checkout main
git pull origin main

# 学習用のブランチを作成
git checkout -b learning/react-hooks-#1
```

**ブランチ名の命名規則：**
- `learning/<テーマ>-#<Issue番号>`
- 例：`learning/react-hooks-#1`

**2-3. 学習を開始**

React公式ドキュメントを読みながら、ノートを取っていきます。

#### ステップ3: 学習内容をナレッジにまとめる（火〜木曜日）

**3-1. ナレッジファイルを作成**

`knowledge/React-Hooksの使い方.md`を作成：

```markdown
# React Hooksの使い方

## 概要
React Hooksは関数コンポーネントで状態管理やライフサイクルを扱うための機能。

## useState - 状態管理

### 基本的な使い方

```javascript
import { useState } from 'react';

function Counter() {
  const [count, setCount] = useState(0);
  
  return (
    <button onClick={() => setCount(count + 1)}>
      Count: {count}
    </button>
  );
}
```

### ポイント
- `useState(初期値)`で状態を作成
- 配列の1つ目が現在の値、2つ目が更新関数
- 状態が更新されると再レンダリングされる

...（続く）
```

**3-2. 少しずつコミット**

学習内容をまとめたら、こまめにコミットします：

```powershell
# useStateの部分をコミット
git add knowledge/React-Hooksの使い方.md
git commit -m "Add: useStateの基本的な使い方 #1"

# （翌日、useEffectの部分を追加）
git add knowledge/React-Hooksの使い方.md
git commit -m "Add: useEffectとクリーンアップ処理 #1"

# （さらに翌日、サンプルコードを追加）
git add examples/react-hooks-todo/
git commit -m "Add: React Hooks TODOアプリのサンプル #1"
```

**コミットメッセージのポイント：**
- `Add:` 新しい内容の追加
- `Update:` 既存内容の更新
- 最後に `#1` とIssue番号を入れる（GitHubが自動的にリンク）

**3-3. 学習過程をDaily Noteに記録（オプション）**

`daily-note/2025-11/2025-11-12.md`：

```markdown
# 2025-11-12

## 学習記録

### React Hooks (#1)
- useState の基本を理解
- TODOアプリの状態管理を実装
- 配列の状態更新では新しい配列を作る必要があることを学んだ

### つまずいたポイント
- useEffect の依存配列を空にするとマウント時のみ実行される
- オブジェクトや配列の更新は参照を変える必要がある

### 参考にした記事
- https://ja.react.dev/reference/react/useState
```

これもコミット：

```powershell
git add daily-note/2025-11/2025-11-12.md
git commit -m "Add: Daily note for React Hooks learning #1"
```

#### ステップ4: Pull Requestを作成（金曜日）

**4-1. ブランチをプッシュ**

```powershell
git push origin learning/react-hooks-#1
```

**4-2. GitHubでPRを作成**

プッシュすると、GitHubのリポジトリページに黄色いバナーが表示されます：

```
learning/react-hooks-#1 had recent pushes
[Compare & pull request]
```

「Compare & pull request」をクリック。

**4-3. PRの内容を記入**

テンプレートに沿って記入：

```markdown
## 関連Issue
Closes #1

## 学習内容
React Hooksの基本（useState、useEffect、useContext）を学習し、
TODOアプリを作成しながら実践的に理解を深めました。

## まとめたナレッジ
- [x] knowledge/React-Hooksの使い方.md
- [x] examples/react-hooks-todo/
- [x] daily-note/2025-11/2025-11-12.md

## 学んだこと（振り返り）

### 💡 新しく理解したこと
- useStateは再レンダリングをトリガーする
- useEffectの依存配列の重要性
- カスタムHookで共通ロジックを切り出せる

### 🤔 まだ理解が浅い部分
- useCallbackとuseMemoの使い分け
- useReducerがどんな時に有効か

### 🎯 次のアクションアイテム
- パフォーマンス最適化（useCallback、useMemo）を学ぶ
- より複雑なアプリでuseReducerを試す

## 所要時間
学習時間: 約5時間（3日間）

## チェックリスト
- [x] ナレッジファイルに参考リンクを記載した
- [x] コードサンプルは動作確認済み
- [x] 自分が後で読んでも理解できる内容になっている
```

**4-4. PRを作成**

「Create pull request」をクリック。

→ **PRが作成され、自動的にProjectの「🚀 In Progress」に追加されます**
→ **Issue #1にもPRへのリンクが自動的に追加されます**

#### ステップ5: セルフレビュー

PRの「Files changed」タブで、自分が追加・変更した内容を確認：

1. ナレッジの内容は分かりやすいか？
2. 誤字脱字はないか？
3. コードサンプルは正しいか？
4. 参考リンクは記載されているか？

必要に応じて修正：

```powershell
# 修正
git add knowledge/React-Hooksの使い方.md
git commit -m "Fix: 誤字の修正"
git push origin learning/react-hooks-#1
```

→ PRに自動的に反映されます

#### ステップ6: PRをマージ

セルフレビューが完了したら、PRをマージします。

1. PRページで「Merge pull request」をクリック
2. 「Confirm merge」をクリック
3. 「Delete branch」をクリック（リモートのブランチを削除）

→ **PRがマージされ、自動的にProjectの「✅ Done」に移動**
→ **Issue #1が自動的にクローズ**（PR本文に`Closes #1`と書いたため）

#### ステップ7: ローカルのブランチを整理

```powershell
# mainブランチに戻る
git checkout main

# 最新の状態を取得
git pull origin main

# 作業ブランチを削除
git branch -d learning/react-hooks-#1
```

**🎉 1つの学習サイクルが完了しました！**

### 週次の学習サイクル

#### 月曜日：今週の学習計画

**手順：**

1. GitHub Projectの「学習管理ボード」を開く
2. 「📋 Backlog」から今週取り組みたいIssueを選ぶ
3. 「🎯 Todo」カラムにドラッグ（3〜5個程度）
4. 優先順位を考えて上から並べる

**例：**

```
🎯 Todo カラム:
1. [LEARNING] React Hooksの理解を深める #1
2. [LEARNING] TypeScriptの型定義を学ぶ #2
3. [LEARNING] GitHub Actionsの基本 #3
```

#### 火〜金：学習と記録

毎日、以下のサイクルを繰り返します：

1. **朝：今日取り組むIssueを選ぶ**
   - 「🎯 Todo」から1つ選んで「🚀 In Progress」に移動

2. **日中：学習とまとめ**
   - ブランチを切る
   - 学習する
   - ナレッジにまとめる
   - コミット

3. **夕方：PRを作成**
   - プッシュしてPR作成
   - 振り返りを記入

4. **夜：レビュー＆マージ**
   - セルフレビュー
   - 問題なければマージ

#### 週末（土日）：振り返り

**日曜日の夜に実施：**

1. **今週の成果を確認**
   - Projectの「✅ Done」カラムを見る
   - どのIssueを完了したか確認

2. **週次サマリーを作成**

`weekly/2025-W46.md`：

```markdown
# 2025年第46週の振り返り（11/11〜11/17）

## 📊 統計
- 完了したIssue: 3件
- マージしたPR: 3件
- コミット数: 15回
- 学習時間: 約12時間

## ✅ 完了した学習
1. React Hooksの理解を深める (#1)
2. TypeScriptの型定義を学ぶ (#2)
3. GitHub Actionsの基本 (#3)

## 💡 今週の学び
- React HooksでTODOアプリを作れるようになった
- TypeScriptの型推論の仕組みを理解
- GitHub Actionsで自動テストを設定できた

## 🤔 課題
- パフォーマンス最適化の理解が浅い
- TypeScriptの高度な型は難しい

## 🎯 来週の目標
- [ ] React Hooksのパフォーマンス最適化を学ぶ
- [ ] Next.jsの基本を学ぶ
- [ ] TypeScriptの実践的な使い方を学ぶ
```

3. **来週のIssueを作成**
   - 来週取り組みたいテーマのIssueを作成
   - 自動的に「📋 Backlog」に追加される

### 月次の振り返り

**月末に以下を実施：**

```markdown
# 2025年11月の振り返り

## 📊 統計
- 完了したIssue: 12件
- マージしたPR: 15件
- 追加したナレッジ: 8ファイル
- コミット数: 45回

## 📚 主な学習テーマ
1. React Hooks
2. TypeScript の型定義
3. GitHub Actions

## 💡 印象に残った学び
- useState と useReducer の使い分け
- ...

## 🎯 来月の目標
- Next.js を使ったアプリ開発
- ...
```

### 学習記録の可視化

#### GitHub Contributionsを意識

- 毎日少しでもコミットする習慣
- コミットのストリーク（連続記録）を楽しむ
- グリーンのマスを埋める達成感

#### Insightsを活用

**リポジトリ → Insights → Contributors**

- コミット数の推移
- 追加/削除行数
- 週次のアクティビティ

#### GitHub Profile README

自分のプロフィールページに学習記録をアピール：

```markdown
# 👋 こんにちは！

## 🌱 現在学習中
- React & Next.js
- AWS & Terraform

## 📊 今月の学習記録
- 完了したIssue: 12件
- 追加したナレッジ: 8ファイル

## 📝 最近の学習ノート
[Engineer Progressリポジトリ](https://github.com/yourusername/engineer-progress)
```

## 5. 応用テクニック

### Issue間の関連付け

```markdown
## 関連Issue
- Relates to #10
- Blocked by #8
- Depends on #5
```

### GitHub Actionsで自動化

#### 例1: 週次レポートの自動生成

`.github/workflows/weekly-summary.yml`

```yaml
name: Weekly Summary

on:
  schedule:
    # 毎週日曜日 20:00 (JST)
    - cron: '0 11 * * 0'
  workflow_dispatch:

jobs:
  create-summary:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v3
      
      - name: Create Issue for Weekly Summary
        uses: actions/github-script@v6
        with:
          script: |
            const now = new Date();
            const weekNumber = getWeekNumber(now);
            
            github.rest.issues.create({
              owner: context.repo.owner,
              repo: context.repo.repo,
              title: `📝 週次振り返り - 2025-W${weekNumber}`,
              labels: ['📝 summary'],
              body: `## 今週の振り返り\n\n- [ ] 完了したIssueの確認\n- [ ] 来週の目標設定`
            });
```

#### 例2: マークダウンのリンクチェック

`.github/workflows/link-check.yml`

```yaml
name: Check Markdown Links

on:
  push:
    paths:
      - '**.md'
  pull_request:
    paths:
      - '**.md'

jobs:
  markdown-link-check:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      
      - name: Check links
        uses: gaurav-nelson/github-action-markdown-link-check@v1
        with:
          use-quiet-mode: 'yes'
          config-file: '.github/markdown-link-check-config.json'
```

### GitHub Discussions の活用

**リポジトリ → Settings → Features → Discussions を有効化**

#### 使い方

- **Q&A** - 学習中の疑問点を記録
- **Ideas** - 将来学びたいテーマのアイデア
- **Show and tell** - 作った成果物の共有
- **General** - 学習に関する雑記

#### Discussionのカテゴリ例

- 💭 学習の悩み相談
- 💡 学習方法の共有
- 🎯 目標設定・進捗報告
- 📖 おすすめリソース

### Wiki の活用

**リポジトリ → Wiki**

#### Wikiの用途

- **知識の索引（Index）** - すべてのナレッジへのリンク集
- **学習ロードマップ** - 技術ごとの学習パス
- **用語集（Glossary）** - よく出てくる用語の説明
- **FAQ** - よくある疑問と回答

#### Wikiページ例

```markdown
# 知識の索引

## Git関連
- [Git でcommit する user を private として使う方法](../knowledge/gitでcommitするuserをprivateとして使う方法.md)
- [Git で rebase して commit の author を変える方法](../knowledge/gitでrebaseしてcommitのauthorを変える方法.md)

## VS Code関連
- [VS Code で Markdown リンクを自動更新する設定](../knowledge/VS%20CodeでMarkdownリンクを自動更新する設定.md)
- [Markdown の操作性を向上させる拡張機能](../knowledge/markdownの操作性を向上させる拡張機能.md)
```

## 6. GitHub を使った学習記録のベストプラクティス

### ✅ DO（推奨すること）

#### 1. 小さく頻繁にコミット

```bash
# 悪い例：1週間分をまとめてコミット
git add .
git commit -m "今週の学習"

# 良い例：学習のたびにコミット
git add knowledge/React-Hooks.md
git commit -m "Add: useStateの基本的な使い方 #12"

git add knowledge/React-Hooks.md
git commit -m "Add: useEffectのクリーンアップ処理 #12"
```

#### 2. Issueには明確な成果物を定義

```markdown
## 成果物
- [ ] knowledge/○○.md（ナレッジファイル）
- [ ] examples/○○/（サンプルコード）
- [ ] daily-note/2025-11-XX.md（学習記録）
```

#### 3. PRでは振り返りを必ず書く

学習内容だけでなく、**学びの過程**や**つまずいた点**も記録する。

#### 4. ラベルとマイルストーンを活用

後から検索しやすいように、適切なラベル付けを心がける。

#### 5. GitHub Contributions を意識

毎日コミットを続けることで、学習習慣が身につく。

### ❌ DON'T（避けるべきこと）

#### 1. Issue を立てずに作業しない

「とりあえずやってみる」ではなく、Issue で目的を明確にしてから始める。

#### 2. PR を作らずに直接 main にコミット

振り返りの機会を失うため、必ず PR を経由する。

#### 3. Issueを大きくしすぎない

1つのIssueは1〜2週間で完了する粒度に分割する。

#### 4. PRの説明を空欄で提出

何を学んだか、振り返りを書かないと後で見返せない。

#### 5. 完了したIssue/PRを放置

Done カラムに溜まったら、定期的にクローズして整理する。

## 7. よくある質問（FAQ）

### Q1: IssueとPRの違いは何ですか？

**A:** 

- **Issue** = 「これから学ぶこと」を管理する（課題・計画）
- **PR** = 「学んだこと」をレビューする（成果・振り返り）

Issue は学習を始める前に立て、PR は学習が終わったら作成します。

### Q2: 毎回ブランチを切る必要がありますか？

**A:** はい、必須です。理由：

1. **振り返りの機会** - PRで学習内容を振り返れる
2. **履歴の整理** - 何を学んだかが明確に残る
3. **やり直しが簡単** - まずい内容でもブランチを削除するだけ

直接mainにコミットすると、振り返りの機会を失います。

### Q3: Issueのサイズはどれくらいが適切？

**A:** **1〜2週間で完了する粒度**が理想です。

**大きすぎる例（NG）：**
```
❌ [LEARNING] Web開発を学ぶ
```
→ 3ヶ月以上かかりそう、具体性に欠ける

**適切な例（OK）：**
```
✅ [LEARNING] React Hooksの基本を理解する
✅ [LEARNING] TypeScriptの型定義を学ぶ
✅ [LEARNING] Express.jsでREST APIを作る
```
→ 1〜2週間で完了できる、具体的

### Q4: 学習が途中で中断したらどうすればいい？

**A:** 以下の対応をしましょう：

**Issueを更新：**

```markdown
## 進捗メモ
- [x] useState の基本は理解
- [x] useEffect の使い方も理解
- [ ] useContext（ここで中断、再開予定）
```

**Projectで管理：**

- 一時的に「🎯 Todo」に戻す
- または「🚧 On Hold」カラムを作って移動

**ブランチは残しておく：**

```powershell
# ブランチは残したまま、mainに戻る
git checkout main
```

後で再開する時：

```powershell
git checkout learning/react-hooks-#1
# 続きから再開
```

### Q5: 学習時間が短くてもPRを作るべき？

**A:** はい、**どんなに小さくてもPRを作りましょう**。

**15分の学習でも：**

```markdown
## 学習内容
React公式ドキュメントのuseStateのページを読んだ。

## 学んだこと
### 💡 新しく理解したこと
- useStateは再レンダリングをトリガーする
- 初期値は最初のレンダリング時のみ使われる

## 所要時間
学習時間: 約15分
```

→ これでも十分！積み重ねが大事です。

### Q6: 公開リポジトリと非公開、どちらがいい？

**A:** それぞれメリットがあります：

**公開リポジトリ（Public）：**
- ✅ ポートフォリオとしてアピールできる
- ✅ GitHub Contributionsが見える
- ✅ 学習のモチベーションになる
- ❌ 失敗や試行錯誤も見える

**非公開リポジトリ（Private）：**
- ✅ 自由に試行錯誤できる
- ✅ 恥ずかしい内容も気にしない
- ❌ 他人には見えない

**おすすめ：**
- 最初はPrivateで始める
- ある程度まとまったら、厳選してPublicリポジトリに移行
- または両方を使い分ける

### Q7: GitHub Projectの自動化がうまく動かない

**A:** 以下を確認してください：

**1. Projectとリポジトリの紐付け**
- リポジトリの「Projects」タブから作成したか確認
- 作成済みの場合は「Link a project」で紐付け

**2. 自動化の設定**
- 各カラムの「...」→「Manage automation」
- 必要な自動化にチェックが入っているか確認

**3. Issueにプロジェクトを追加**
- IssueやPRの右サイドバーから「Projects」を選択
- 手動で追加してみる

### Q8: コミットメッセージに `#1` を入れ忘れた

**A:** 後から追記できます：

**方法1: 最新のコミットメッセージを修正**

```powershell
git commit --amend -m "Add: React Hooksの学習まとめ #1"
git push -f origin learning/react-hooks-#1
```

**方法2: PRで関連付ける**

コミットメッセージを直さなくても、PRの本文に `Closes #1` と書けばOK。

### Q9: 複数のIssueに関連する学習をした場合

**A:** メインのIssueを1つ決めて、他はPRで言及します：

```markdown
## 関連Issue
Closes #5
Relates to #3, #4

## 学習内容
TypeScriptの型定義を学習しました（#5）。
この過程でReactの型定義（#3）とNext.jsの型定義（#4）にも触れました。
```

### Q10: GitHub Actionsは必須ですか？

**A:** いいえ、**オプション**です。

**最初は不要：**
- Issue、Project、PRの基本を習得してから
- 必要性を感じたら導入

**便利な自動化例：**
- 週次レポートの自動生成
- マークダウンのリンクチェック
- 定期的なリマインダー

慣れてきたら挑戦してみましょう。

## 8. トラブルシューティング

### 問題1: Projectのカードが自動的に移動しない

**原因：**
- 自動化が設定されていない
- IssueがProjectに追加されていない

**解決方法：**

1. Projectを開く
2. 各カラムの「...」→「Manage automation」
3. 以下をチェック：
   - Backlog: `Newly added`
   - In Progress: `Pull request opened`
   - Done: `Issue closed`, `Pull request merged`

### 問題2: PRをマージしてもIssueがクローズされない

**原因：**
- PRの本文に`Closes #X`が書かれていない

**解決方法：**

1. Issueを手動でクローズする、または
2. PRの説明を編集して`Closes #1`を追加し、再度マージ

**正しい書き方：**
```markdown
## 関連Issue
Closes #1
```

**間違った書き方：**
```markdown
## 関連Issue
Issue #1  ← これではクローズされない
関連: #1  ← これもダメ
```

### 問題3: ブランチを間違えてmainで作業してしまった

**解決方法：**

```powershell
# 今の変更を一時退避
git stash

# 正しいブランチを作成
git checkout -b learning/correct-branch

# 退避した変更を戻す
git stash pop

# コミット
git add .
git commit -m "Add: 学習内容 #1"
```

### 問題4: GitHub Contributionsに反映されない

**原因：**
- コミットのメールアドレスがGitHubアカウントと一致していない

**確認方法：**

```powershell
git config user.email
```

**解決方法：**

```powershell
# GitHubのメールアドレスに変更
git config --global user.email "your-github-email@example.com"

# または、このリポジトリだけ変更
git config user.email "your-github-email@example.com"
```

### 問題5: マージ後、ローカルのブランチ削除でエラー

```
error: The branch 'learning/react-hooks-#1' is not fully merged.
```

**原因：**
- リモートではマージされているが、ローカルのmainに反映されていない

**解決方法：**

```powershell
# mainブランチを最新に更新
git checkout main
git pull origin main

# それから削除（-Dで強制削除）
git branch -D learning/react-hooks-#1
```

## 9. まとめ

GitHubの各機能を使い分けることで、効果的に学習記録を管理できます。

| 機能 | 使い方 |
|------|--------|
| **Issue** | 学習課題の管理・テーマの記録 |
| **Project** | 進捗の可視化・タスク管理 |
| **Pull Request** | 振り返り・学習内容のレビュー |
| **Discussions** | 学習の疑問点・アイデアの記録 |
| **Wiki** | 知識の索引・ロードマップ |
| **Actions** | 週次レポートの自動化 |

### 最初の一歩（チェックリスト）

#### 初期設定（30分〜1時間）

- [ ] GitHub でリポジトリを作成
- [ ] ローカルにクローン
- [ ] フォルダ構造を作成（knowledge, daily-note, weekly など）
- [ ] ラベルを作成（learning, knowledge, practice など）
- [ ] GitHub Project でカンバンボードを作成
- [ ] Issue テンプレートを作成（`.github/ISSUE_TEMPLATE/learning.md`）
- [ ] PR テンプレートを作成（`.github/PULL_REQUEST_TEMPLATE.md`）

#### 最初の学習サイクル（1週間）

- [ ] 学習したいテーマを1つ決める
- [ ] Issue を作成（ラベル、Projectを設定）
- [ ] ブランチを切る（`learning/テーマ-#1`）
- [ ] 学習する
- [ ] ナレッジファイルを作成（`knowledge/○○.md`）
- [ ] コミット（こまめに、Issue番号付きで）
- [ ] PR を作成（振り返りを記入）
- [ ] セルフレビュー
- [ ] マージ＆Issueクローズ
- [ ] ローカルブランチを削除

#### 習慣化（継続）

- [ ] 毎日少しでもコミット
- [ ] 週末に振り返り（`weekly/2025-W○○.md`）
- [ ] 月末に月次サマリー（`summary/2025-11.md`）
- [ ] GitHub Contributions のグリーンを楽しむ

### この運用の効果

📈 **可視化** - Contributions や Project で進捗が一目瞭然

🔍 **検索性** - Issue やラベルで過去の学習を簡単に探せる

💪 **継続性** - 毎日のコミットで学習習慣が身につく

📝 **振り返り** - PR で定期的に自分の成長を確認できる

🌟 **アピール** - 公開リポジトリで学習姿勢を示せる

### 最後に

最初は慣れないかもしれませんが、続けるうちに自然と身につきます。

**まずは小さく始めましょう：**

1. 今日、1つIssueを作る
2. 明日、15分だけ学習してコミット
3. 週末、PRを作って振り返る

この繰り返しが、あなたの成長の記録になります。

**GitHubを使って、あなたの成長を記録し続けましょう！** 🚀

