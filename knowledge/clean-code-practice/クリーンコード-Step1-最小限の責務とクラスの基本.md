# クリーンコード Step1: 最小限の責務とクラスの基本

## 目標
- クラスの基本構造を理解する
- 単一責任の原則（Single Responsibility Principle）を学ぶ
- 最小限の責務を持つクラスを作成する

## クラスの基本構造

### 基本的なクラス定義

```typescript
// 最小限のクラス例
class User {
  private _name: string;
  private _email: string;

  constructor(name: string, email: string) {
    this._name = name;
    this._email = email;
  }

  getName(): string {
    return this._name;
  }

  getEmail(): string {
    return this._email;
  }
}
```

### ポイント
1. **コンストラクタ**: オブジェクトの初期化を行う
2. **プロパティ**: クラスの状態を保持（`private`でカプセル化）
   - プライベート変数にはアンダースコア（`_`）プレフィックスを付ける命名規則が推奨される
3. **メソッド**: クラスの振る舞いを定義

## 単一責任の原則（SRP: Single Responsibility Principle）

**原則**: 1つのクラスは1つの理由でしか変更されてはいけない

### ❌ 悪い例: 複数の責務を持つクラス

```typescript
// ユーザー管理、メール送信、データベース操作が混在している
class UserManager {
  private _name: string;
  private _email: string;

  constructor(name: string, email: string) {
    this._name = name;
    this._email = email;
  }

  // 責務1: ユーザー情報の管理
  getName(): string {
    return this._name;
  }

  // 責務2: メール送信（本来は別のクラスにすべき）
  sendEmail(subject: string, body: string): void {
    console.log(`Sending email to ${this._email}: ${subject}`);
    // メール送信ロジック...
  }

  // 責務3: データベース操作（本来は別のクラスにすべき）
  saveToDatabase(): void {
    console.log(`Saving ${this._name} to database...`);
    // データベース保存ロジック...
  }
}
```

**問題点**:
- ユーザー情報の変更、メール送信の変更、データベース操作の変更で、すべてこのクラスが影響を受ける
- テストが困難
- 再利用性が低い

### ✅ 良い例: 単一の責務を持つクラス

```typescript
// 責務: ユーザー情報の保持と基本的な操作のみ
class User {
  private _name: string;
  private _email: string;

  constructor(name: string, email: string) {
    this._name = name;
    this._email = email;
  }

  getName(): string {
    return this._name;
  }

  getEmail(): string {
    return this._email;
  }

  // ユーザー情報の更新も、このクラスの責務の範囲内
  updateName(newName: string): void {
    if (newName.trim().length === 0) {
      throw new Error('Name cannot be empty');
    }
    this._name = newName;
  }
}
```

**メリット**:
- ユーザー情報の変更だけがこのクラスに影響する
- テストが簡単
- 他のクラスと組み合わせやすい

## 実践例: 最小限の責務を持つクラス

### 例1: 商品クラス

```typescript
// 責務: 商品情報の保持のみ
class Product {
  private _id: string;
  private _name: string;
  private _price: number;

  constructor(id: string, name: string, price: number) {
    this._id = id;
    this._name = name;
    this._price = price;
  }

  getId(): string {
    return this._id;
  }

  getName(): string {
    return this._name;
  }

  getPrice(): number {
    return this._price;
  }
}
```

### 例2: 本クラス

```typescript
// 責務: 本の情報の保持のみ
class Book {
  private _title: string;
  private _author: string;
  private _isbn: string;

  constructor(title: string, author: string, isbn: string) {
    this._title = title;
    this._author = author;
    this._isbn = isbn;
  }

  getTitle(): string {
    return this._title;
  }

  getAuthor(): string {
    return this._author;
  }

  getIsbn(): string {
    return this._isbn;
  }
}
```

## チェックリスト

クラスを設計する際に確認すべきこと：

- [ ] このクラスは何を「知っている」か？（データ）
- [ ] このクラスは何を「できる」か？（振る舞い）
- [ ] クラス名が責務を明確に表しているか？
- [ ] 1つの理由でしか変更されないか？
- [ ] 他のクラスと組み合わせやすいか？

## 次のステップ

Step2では、以下の内容を学びます：
- クラス間の関係性（依存関係）
- インターフェースの活用
- より複雑な責務の分離

## 練習問題

以下の要件でクラスを設計してみましょう：

**要件**: タスク管理アプリケーションの「タスク」クラス
- タスクにはタイトルと説明がある
- タスクは完了/未完了の状態を持つ
- タスクの状態を取得・変更できる

**ヒント**: 
- タスクの情報を保持する責務のみに集中する
- タスクの表示や保存は別のクラスに任せる

## Getter/Setter（アクセサー）

TypeScriptでは、`get`と`set`キーワードを使ってプロパティのアクセサーを定義できます。これにより、通常のメソッド呼び出しではなく、プロパティのようにアクセスできるようになります。

### 通常のメソッドとの比較

#### 通常のメソッド（従来の方法）

```typescript
class User {
  private _name: string;
  private _email: string;

  constructor(name: string, email: string) {
    this._name = name;
    this._email = email;
  }

  getName(): string {
    return this._name;
  }

  setName(newName: string): void {
    if (newName.trim().length === 0) {
      throw new Error('Name cannot be empty');
    }
    this._name = newName;
  }
}

// 使用例
const user = new User('太郎', 'taro@example.com');
console.log(user.getName()); // メソッド呼び出し
user.setName('花子'); // メソッド呼び出し
```

#### Getter/Setterを使った方法

```typescript
class User {
  private _name: string;
  private _email: string;

  constructor(name: string, email: string) {
    this._name = name;
    this._email = email;
  }

  // getter: プロパティのようにアクセスできる
  get name(): string {
    return this._name;
  }

  // setter: プロパティのように代入できる
  set name(newName: string) {
    if (newName.trim().length === 0) {
      throw new Error('Name cannot be empty');
    }
    this._name = newName;
  }

  get email(): string {
    return this._email;
  }

  // 読み取り専用にしたい場合は、setterを定義しない
  // set email(newEmail: string) {
  //   this._email = newEmail;
  // }
}

// 使用例
const user = new User('太郎', 'taro@example.com');
console.log(user.name); // プロパティのようにアクセス
user.name = '花子'; // プロパティのように代入
// user.email = 'new@example.com'; // setterがないためエラー
```

### Getter/Setterのメリット

1. **自然な構文**: プロパティのようにアクセスできるため、コードが読みやすい
2. **バリデーション**: setter内で値の検証を行える
3. **計算プロパティ**: getterで計算結果を返せる
4. **読み取り専用**: setterを定義しなければ読み取り専用プロパティになる

### 実践例: Getter/Setterを使ったクラス

```typescript
class Product {
  private _id: string;
  private _name: string;
  private _price: number;

  constructor(id: string, name: string, price: number) {
    this._id = id;
    this._name = name;
    this._price = price;
  }

  get id(): string {
    return this._id;
  }

  // idは読み取り専用（setterを定義しない）

  get name(): string {
    return this._name;
  }

  set name(newName: string) {
    if (newName.trim().length === 0) {
      throw new Error('Product name cannot be empty');
    }
    this._name = newName;
  }

  get price(): number {
    return this._price;
  }

  set price(newPrice: number) {
    if (newPrice < 0) {
      throw new Error('Price cannot be negative');
    }
    this._price = newPrice;
  }

  // 計算プロパティの例
  get priceWithTax(): number {
    return this._price * 1.1; // 消費税10%を含む価格
  }
}

// 使用例
const product = new Product('P001', 'ノートPC', 100000);
console.log(product.name); // 'ノートPC'
console.log(product.priceWithTax); // 110000（計算結果）

product.price = 90000; // setterでバリデーションが実行される
// product.price = -1000; // エラー: Price cannot be negative
```

### どちらを使うべきか？

- **Getter/Setter**: プロパティの読み書きが主な目的で、バリデーションや計算が必要な場合
- **通常のメソッド**: より複雑な操作や、複数のパラメータが必要な場合

どちらの方法も有効ですが、プロジェクトのコーディング規約に合わせて統一することが重要です。
