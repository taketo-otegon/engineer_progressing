# GitHub CLIを使ってみる

## 概要

GitHub CLIを実際に使って、IssueやPRの作成を試してみました。また、TIL管理のための良い方法についても考えました。

## 実施したこと

### GitHub CLIの導入と活用

- GitHub CLIをインストールして認証設定を実施
- Issueの作成をMarkdownファイルから実行
- Issueの編集・更新方法を確認
- 日本語使用時の文字化け対策を実践

### 作成したドキュメント

- [GitHub CLIの使い方](../knowledge/GitHub-CLIの使い方.md)
  - インストール方法
  - 基本的なコマンド
  - MarkdownファイルからIssue/PRを作成する方法
  - 日本語使用時の文字化け対策
  - Issue/PRの編集・更新方法

- [GitHubで成長記録を管理する方法](../knowledge/GitHubで成長記録を管理する方法.md)
  - Issue、Project、Pull Requestを使った運用フロー

## 良いと思う管理方法

### GitHub CLIを活用したワークフロー

- **GitHub CLIを使ってIssueもPRもAIに作成してもらう方法**
  - Markdownファイルを用意して、`gh issue create`や`gh pr create`で作成
  - エンコーディング設定を適切に行うことで日本語も扱える

- **IssueやPRのファイルはgitignoreで保存しておく**
  - `issues/`や`pr/`フォルダにテンプレートとして保存
  - バージョン管理から除外して、ローカルで管理

- **思考関連をもとにPRを書いておく**
  - `thoughts/`フォルダの内容を基にPRを作成
  - 自分の言葉で書くと振り返りに役立つ

### やりたいこと

- ぱっと思いついたやりたいことをいつかやるとして簡単に残しておきたい。簡単にIssueが作れたらいいな。
  - MCPサーバーとかもやりたい。
- 振り返りは週の事業としてやっておいた方がいいかも。
- ラベリングとかも一気に追加できるのかな

## 変更内容

- `knowledge/GitHub-CLIの使い方.md` - 新規作成
- `knowledge/GitHubで成長記録を管理する方法.md` - 既存ファイル
- `summary/githubを使って、成長記録を可視化してみよう.md` - 新規作成
- `issues/githubを使って成長記録を可視化してみよう.md` - 新規作成
- `.cursor/rules/ai-write.mdc` - GitHub CLIで日本語を使用する際の注意点を追加

## 学んだこと

- GitHub CLIを使うことで、ブラウザを開かずにIssueやPRを効率的に作成できる
- Markdownファイルから読み込むことで、テンプレート化して再利用できる
- PowerShellでの日本語処理にはエンコーディング設定が重要
- IssueやPRの編集もCLIから可能で、ワークフローを改善できる

## 次のステップ

- [ ] Issueテンプレートを整備
- [ ] PRテンプレートを整備
- [ ] 週次振り返りの運用を開始
- [ ] ラベルの一括追加方法を確認

