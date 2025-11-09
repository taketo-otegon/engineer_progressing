---
tags:
  - gcloud
  - configuration
  - multi-account
---

# Gcloud の設定をアカウントごとに分ける（configuration 活用）

gcloud は「構成（configuration）」を使うと、アカウント・プロジェクト・リージョン/ゾーンなどの設定を名前付きで切り替えできます。1 台の PC で仕事用/個人用など複数アカウントを安全に併用する基本手法です。

## 最小手順（まずはこれ）

```bash
# 例: 仕事用の構成を作成・有効化
gcloud config configurations create work
gcloud config configurations activate work
gcloud auth login --account=work@example.com
gcloud config set account work@example.com
gcloud config set project my-work-project
gcloud config set compute/region asia-northeast1
gcloud config set compute/zone asia-northeast1-b

# 例: 個人用の構成を作成・有効化
gcloud config configurations create personal
gcloud config configurations activate personal
gcloud auth login --account=personal@gmail.com
gcloud config set account personal@gmail.com
gcloud config set project my-personal-project
gcloud config set compute/region asia-northeast1
gcloud config set compute/zone asia-northeast1-a
```

以降は、使いたい方を切り替えてからコマンドを実行します。

```bash
# 構成の切り替え
gcloud config configurations activate work
# または
gcloud config configurations activate personal
```

## よく使うコマンド早見表

```bash
# 構成の一覧
gcloud config configurations list

# 構成の作成 / 有効化 / 削除
gcloud config configurations create <name>
gcloud config configurations activate <name>
gcloud config configurations delete <name>

# 現在の設定を確認
gcloud config list
gcloud info

# アカウントの認証/確認/失効
gcloud auth login --account=<email>
gcloud auth list
gcloud auth revoke <email>    # 特定アカウントの認証を失効
gcloud auth revoke --all      # すべて失効

# Application Default Credentials(ADC) が必要な場合
gcloud auth application-default login
# またはユーザ認証と同時にADC更新（新しめの環境）
gcloud auth login --update-adc
```

## おすすめ構成と運用のコツ

- 構成名は分かりやすく短く（例: `work`, `personal`, `stg`, `prod`）
- 各構成ごとに以下を必ず設定
  - `account`（メールアドレス）
  - `project`（誤操作防止の要）
  - `compute/region` と `compute/zone`（デフォルト指定で打鍵ミス減）
- 切り替え前に `gcloud config configurations list` と `gcloud config list` を確認する癖をつける

## シェル起動時にデフォルト構成を固定する

一時的な切替は `activate` で十分ですが、ターミナル起動直後のデフォルトを固定したい場合は環境変数を使います。

### PowerShell（Windows）

```powershell
# 現在セッションのみ
$env:CLOUDSDK_ACTIVE_CONFIG_NAME = "work"

# 永続化（ユーザー環境変数）
[System.Environment]::SetEnvironmentVariable("CLOUDSDK_ACTIVE_CONFIG_NAME","work","User")
```

### Bash（macOS/Linux）

```bash
# ~/.bashrc や ~/.zshrc に追記
export CLOUDSDK_ACTIVE_CONFIG_NAME=work
```

必要に応じて `work` を `personal` などに切り替えてください。

## プロジェクト/リージョン/ゾーンの設定

```bash
gcloud config set project <PROJECT_ID>
gcloud config set compute/region <REGION>      # 例: asia-northeast1
gcloud config set compute/zone <ZONE>          # 例: asia-northeast1-b
```

誤ったプロジェクトで操作しないための重要なガードです。

## CI やスクリプトで一時的に構成を指定

コマンド単位で `--configuration` を明示できます。

```bash
gcloud --configuration=work run services list
```

## ADC（アプリ/SDK からの認証）が必要な場合

ローカル開発で Google 公式 SDK/ライブラリを使う場合、ADC が必要になることがあります。

```bash
# 構成をアクティブにした上で
gcloud auth application-default login
# あるいは
gcloud auth login --update-adc
```

## 保存場所のメモ

- Windows: `C:\Users\<ユーザー>\AppData\Roaming\gcloud\configurations\`
- macOS/Linux: `~/.config/gcloud/configurations/`
- 同一 PC 上に複数構成を並行して保持できます。

## gsutil / bq との連携

Cloud SDK に同梱の `gsutil` や `bq` は、基本的に同じ認証と構成を利用します（構成を切り替えれば連動）。

## トラブルシューティング

- どのアカウント/構成で動いているか分からない → `gcloud info` と `gcloud auth list` を確認
- 別アカウントでやり直したい → `gcloud auth revoke <email>` → その構成で `gcloud auth login --account=<email>`
- 構成自体を初期化したい → 新しく作り直す（削除は `gcloud config configurations delete <name>`）

## 補足：既存の単一設定運用から移行する場合

既に単一設定（`default` 構成）で使っている場合は、以下の流れで安全に分離できます。

```bash
# 1) 現状の確認
gcloud config configurations list
gcloud config list

# 2) 新しい構成を作成
gcloud config configurations create work
gcloud config configurations activate work

# 3) 仕事用のアカウント/プロジェクト/リージョンを設定
gcloud auth login --account=work@example.com
gcloud config set account work@example.com
gcloud config set project my-work-project
gcloud config set compute/region asia-northeast1
gcloud config set compute/zone asia-northeast1-b

# 4) 個人用も同様に作成
gcloud config configurations create personal
gcloud config configurations activate personal
gcloud auth login --account=personal@gmail.com
gcloud config set account personal@gmail.com
gcloud config set project my-personal-project
gcloud config set compute/region asia-northeast1
gcloud config set compute/zone asia-northeast1-a
```

---
