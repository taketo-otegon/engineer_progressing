**# CursorのAIが使うTerminalを変更する方法

## 概要

CursorのAIアシスタントがコマンドを実行する際に使用するターミナル（シェル）を変更する方法。

デフォルトでは、Cursorはシステムのデフォルトシェルを使用しますが、日本語のコミットメッセージが文字化けするなどの問題がある場合、別のシェルに変更することで解決できる場合があります。

## 問題の背景

### よくある問題

- **日本語のコミットメッセージが文字化けする**
  - PowerShellで日本語を扱う際のエンコーディング問題
  - Gitのコミットメッセージが正しく保存されない

- **コマンドの実行結果が文字化けする**
  - ターミナルの出力が正しく表示されない
  - エラーメッセージが読めない

### 原因

PowerShellのデフォルトエンコーディングがUTF-8ではないため、日本語を含むテキストが正しく処理されない場合があります。

## 解決方法

### 方法1: Cursorの設定でターミナルを変更

1. **Cursorの設定を開く**
   - `Ctrl + ,`（Windows）または `Cmd + ,`（macOS）で設定を開く
   - または、メニューから「File」→「Preferences」→「Settings」

2. **ターミナルの設定を検索**
   - 設定の検索バーで「terminal」と検索
   - 「Terminal > Integrated > Default Profile: Windows」を探す

3. **デフォルトのターミナルプロファイルを変更**
   - Windowsの場合：
     - `PowerShell` → `Git Bash` または `Command Prompt`
     - または、カスタムシェルを指定

4. **設定例（settings.json）**

```json
{
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "terminal.integrated.profiles.windows": {
    "Git Bash": {
      "path": "C:\\Program Files\\Git\\bin\\bash.exe",
      "args": ["--login"]
    },
    "PowerShell": {
      "source": "PowerShell",
      "args": ["-NoExit", "-Command", "$OutputEncoding = [System.Text.Encoding]::UTF8; [Console]::OutputEncoding = [System.Text.Encoding]::UTF8"]
    }
  }
}
```

### 方法2: PowerShellのエンコーディングを設定

PowerShellを使い続ける場合、エンコーディングを設定します。

**PowerShellプロファイルに設定を追加：**

```powershell
# プロファイルのパスを確認
$PROFILE

# プロファイルを開く（存在しない場合は作成）
notepad $PROFILE

# 以下を追加
$OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::OutputEncoding = [System.Text.Encoding]::UTF8
[Console]::InputEncoding = [System.Text.Encoding]::UTF8
chcp 65001 | Out-Null
```

**Cursorの設定でPowerShell起動時に自動実行：**

```json
{
  "terminal.integrated.profiles.windows": {
    "PowerShell (UTF-8)": {
      "source": "PowerShell",
      "args": [
        "-NoExit",
        "-Command",
        "$OutputEncoding = [System.Text.Encoding]::UTF8; [Console]::OutputEncoding = [System.Text.Encoding]::UTF8; chcp 65001 | Out-Null"
      ]
    }
  },
  "terminal.integrated.defaultProfile.windows": "PowerShell (UTF-8)"
}
```

### 方法3: Git Bashを使用する（推奨）

Git BashはUTF-8をデフォルトでサポートしており、日本語の扱いが簡単です。

**設定手順：**

1. Git for Windowsがインストールされていることを確認
2. Cursorの設定でデフォルトターミナルをGit Bashに変更

**settings.jsonの設定：**

```json
{
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "terminal.integrated.profiles.windows": {
    "Git Bash": {
      "path": "C:\\Program Files\\Git\\bin\\bash.exe",
      "args": ["--login"],
      "icon": "terminal-bash"
    }
  }
}
```

**Git Bashのパスが異なる場合：**

Gitのインストール場所によってパスが異なる場合があります。以下で確認できます：

```powershell
# Git Bashのパスを確認
where.exe bash
```

### 方法4: WSL（Windows Subsystem for Linux）を使用する

WSLがインストールされている場合、Linuxシェルを使用できます。

**設定例：**

```json
{
  "terminal.integrated.defaultProfile.windows": "Ubuntu",
  "terminal.integrated.profiles.windows": {
    "Ubuntu": {
      "path": "C:\\Windows\\System32\\wsl.exe",
      "args": ["-d", "Ubuntu"]
    }
  }
}
```

## 設定の確認方法

### 現在のターミナルを確認

1. Cursorで新しいターミナルを開く（`` Ctrl + ` ``）
2. ターミナルのタイトルバーで使用中のシェルを確認

### エンコーディングを確認

```bash
# Git Bash / Linux
echo $LANG

# PowerShell
[Console]::OutputEncoding
chcp
```

## トラブルシューティング

### 設定が反映されない場合

1. **Cursorを完全に再起動**
   - 設定変更後は再起動が必要な場合があります

2. **設定ファイルの場所を確認**
   - Windows: `%APPDATA%\Cursor\User\settings.json`
   - macOS: `~/Library/Application Support/Cursor/User/settings.json`
   - Linux: `~/.config/Cursor/User/settings.json`

3. **JSONの構文エラーを確認**
   - カンマの位置、引用符の閉じ忘れなど

### Git Bashが見つからない場合

```powershell
# Gitのインストール場所を確認
where.exe git

# 一般的なパス
# C:\Program Files\Git\bin\bash.exe
# C:\Program Files (x86)\Git\bin\bash.exe
```

### 日本語がまだ文字化けする場合

1. **フォントの確認**
   - ターミナルで日本語フォントが使用されているか確認
   - 設定でフォントを変更：`"terminal.integrated.fontFamily": "Consolas, 'Courier New', monospace"`

2. **Gitの設定を確認**
   ```bash
   git config --global core.quotepath false
   ```

## 推奨設定

### Windows環境での推奨設定

```json
{
  "terminal.integrated.defaultProfile.windows": "Git Bash",
  "terminal.integrated.profiles.windows": {
    "Git Bash": {
      "path": "C:\\Program Files\\Git\\bin\\bash.exe",
      "args": ["--login"],
      "icon": "terminal-bash"
    },
    "PowerShell (UTF-8)": {
      "source": "PowerShell",
      "args": [
        "-NoExit",
        "-Command",
        "$OutputEncoding = [System.Text.Encoding]::UTF8; [Console]::OutputEncoding = [System.Text.Encoding]::UTF8; chcp 65001 | Out-Null"
      ]
    }
  },
  "terminal.integrated.fontFamily": "Consolas, 'Courier New', monospace"
}
```

## 注意点

- ターミナルを変更すると、既存のターミナルセッションには反映されません
- 新しいターミナルを開いたときに設定が適用されます
- プロジェクトごとに異なる設定を使いたい場合は、ワークスペース設定（`.vscode/settings.json`）を使用できます
- **重要**: CursorのAgentモードでデフォルトターミナル設定を適用するには、「Legacy Terminal Tool」オプションをONにする必要があります。このオプションがOFFの場合、Agentはデフォルトターミナル設定を使用せず、PowerShellなどを使用する場合があります
  - 参考: [Agent mode not using default terminal on Windows](https://forum.cursor.com/t/agent-mode-not-using-default-terminal-on-windows/136758/2)

## 参考リンク

- [Cursor公式ドキュメント](https://cursor.sh/docs)
- [VS Code Terminal設定](https://code.visualstudio.com/docs/terminal/basics)

**