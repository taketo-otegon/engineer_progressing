# VS CodeでMarkdownリンクを自動更新する設定

## 概要

VS Codeでマークダウンファイルやリンク先のファイルを移動した際に、相対リンクを自動的に更新する設定方法。

ファイル整理やフォルダ構造の変更時に、リンク切れを防ぐことができます。

## 設定方法

プロジェクトルートに`.vscode/settings.json`を作成し、以下の設定を追加：

```json
{
    "markdown.updateLinksOnFileMove.enabled": "always",
    "markdown.updateLinksOnFileMove.include": ["**/*.md", "**/*.png", "**/*.jpg", "**/*.svg"]
}
```

## 設定項目の説明

### `markdown.updateLinksOnFileMove.enabled`

ファイル移動時にマークダウンリンクを自動更新するかどうかを指定します。

**設定値：**

- `"always"` - 常に自動更新（確認なし）
- `"prompt"` - 更新するか確認ダイアログを表示
- `"never"` - 自動更新しない（デフォルト）

### `markdown.updateLinksOnFileMove.include`

リンクの更新対象となるファイルの種類をglobパターンで指定します。

**設定例：**

```json
["**/*.md", "**/*.png", "**/*.jpg", "**/*.svg"]
```

- `**/*.md` - すべてのマークダウンファイル
- `**/*.png`, `**/*.jpg` - 画像ファイル
- `**/*.svg` - SVG画像

## 動作例

### 例1: マークダウンファイルを移動

**移動前の状態：**

```txt
project/
├── README.md          → [リンク](./docs/guide.md)
└── docs/
    └── guide.md
```

**移動後：**`docs/guide.md` → `docs/tutorials/guide.md`に移動

```txt
project/
├── README.md          → [リンク](./docs/tutorials/guide.md) ← 自動更新！
└── docs/
    └── tutorials/
        └── guide.md
```

### 例2: 画像ファイルを移動

**移動前の状態：**

```markdown
# ドキュメント

![スクリーンショット](./screenshot.png)
```

**移動後：**`screenshot.png` → `images/screenshot.png`に移動

```markdown
# ドキュメント

![スクリーンショット](./images/screenshot.png) ← 自動更新！
```

### 例3: マークダウンファイルを別フォルダに移動

**移動前の構造：**

```txt
project/
├── guide.md           → [参考](./knowledge/config.md)
└── knowledge/
    └── config.md
```

**移動後：**`guide.md` → `docs/guide.md`に移動

```txt
project/
├── docs/
│   └── guide.md       → [参考](../knowledge/config.md) ← パスを自動調整！
└── knowledge/
    └── config.md
```

## メリット

✅ **リンク切れを防止** - ファイル移動時の手動修正が不要

✅ **リファクタリングが容易** - フォルダ構造を自由に変更できる

✅ **複数ファイルの一括移動に対応** - まとめて移動しても自動更新

✅ **相対パスを自動計算** - ディレクトリの深さが変わっても正確に更新

## 注意点

### ⚠️ 絶対パスは更新されない

```markdown
<!-- これは更新されない -->
[リンク](/absolute/path/to/file.md)
[リンク](https://example.com/file.md)
```

### ⚠️ VS Code外での移動は検知されない

コマンドライン（`mv`、`git mv`など）でファイルを移動した場合、自動更新は行われません。
必ずVS Codeのエクスプローラーでファイルをドラッグ&ドロップして移動してください。

### ⚠️ Gitでの移動も考慮

`git mv`ではなく、VS Code上でファイルを移動してから`git add`することを推奨します。

## 実際の使用シーン

### シーン1: ドキュメントをフォルダで整理

知識ベースが増えてきたので、`knowledge/`フォルダに整理する：

```txt
移動前: gitの設定.md
移動後: knowledge/gitの設定.md
```

他のファイルからのリンク `[Git設定](./gitの設定.md)` が
自動的に `[Git設定](./knowledge/gitの設定.md)` に更新されます。

### シーン2: インデックスファイルを作成後に再編成

`README.md`で各ファイルにリンクを張った後、ファイルをカテゴリ別フォルダに移動：

```txt
移動前:
├── README.md → [A](./fileA.md), [B](./fileB.md)
├── fileA.md
└── fileB.md

移動後:
├── README.md → [A](./docs/fileA.md), [B](./tools/fileB.md)
├── docs/
│   └── fileA.md
└── tools/
    └── fileB.md
```

### シーン3: 画像をまとめて整理

マークダウンに埋め込んだ画像を`images/`フォルダに整理する際も、
すべての参照が自動的に更新されます。

## トラブルシューティング

### リンクが更新されない場合

1. **設定が正しいか確認**

   ```bash
   # .vscode/settings.jsonの内容を確認
   cat .vscode/settings.json
   ```

2. **VS Codeを再起動**
   設定を反映するために再起動してみる

3. **ファイル移動方法を確認**
   - ✅ VS Codeのエクスプローラーでドラッグ&ドロップ
   - ✅ VS Codeのエクスプローラーで右クリック → 名前の変更
   - ❌ コマンドラインで`mv`
   - ❌ エクスプローラー（Windows）で移動

4. **対象ファイルが含まれているか確認**
   `markdown.updateLinksOnFileMove.include`に該当の拡張子が含まれているか

## まとめ

この設定により、マークダウンファイルの整理やリファクタリングが非常に楽になります。

特に以下のような場合に便利です：

- 📁 ドキュメントをカテゴリ別にフォルダ分けする
- 🖼️ 画像ファイルを専用フォルダに整理する
- 📝 プロジェクト構造の変更に伴うファイル移動
- 🔗 インデックスファイル作成後の再編成

VS Codeでマークダウンベースのドキュメント管理をする際の必須設定です！
