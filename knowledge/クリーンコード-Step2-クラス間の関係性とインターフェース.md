# クリーンコード Step2: クラス間の関係性とインターフェース

## 目標
- クラス間の依存関係を理解する
- インターフェースを使って疎結合な設計を学ぶ
- より複雑な責務の分離を実践する

## クラス間の関係性（依存関係）

### 依存関係とは

クラスAがクラスBを使う場合、クラスAはクラスBに依存していると言います。依存関係が強すぎると、変更の影響範囲が大きくなり、テストや保守が困難になります。

### ❌ 悪い例: 強い依存関係

```typescript
// データベースに直接依存している
class UserRepository {
  private db: MySQLDatabase; // 具体的な実装に依存

  constructor() {
    this.db = new MySQLDatabase(); // 直接インスタンス化
  }

  saveUser(user: User): void {
    this.db.connect();
    this.db.query(`INSERT INTO users VALUES ('${user.getName()}', '${user.getEmail()}')`);
    this.db.disconnect();
  }
}

// 問題点:
// - MySQLDatabaseに強く依存している
// - PostgreSQLに変更したい場合、UserRepositoryを変更する必要がある
// - テスト時に実際のデータベースが必要
```

### ✅ 良い例: インターフェースを使った疎結合

```typescript
// インターフェースを定義
interface Database {
  connect(): void;
  query(sql: string): void;
  disconnect(): void;
}

// MySQLの実装
class MySQLDatabase implements Database {
  connect(): void {
    console.log('MySQLに接続');
  }

  query(sql: string): void {
    console.log(`MySQLでクエリ実行: ${sql}`);
  }

  disconnect(): void {
    console.log('MySQLから切断');
  }
}

// PostgreSQLの実装
class PostgreSQLDatabase implements Database {
  connect(): void {
    console.log('PostgreSQLに接続');
  }

  query(sql: string): void {
    console.log(`PostgreSQLでクエリ実行: ${sql}`);
  }

  disconnect(): void {
    console.log('PostgreSQLから切断');
  }
}

// インターフェースに依存（具体的な実装には依存しない）
class UserRepository {
  private _db: Database; // インターフェースに依存

  constructor(db: Database) { // 依存性の注入（Dependency Injection）
    this._db = db;
  }

  saveUser(user: User): void {
    this._db.connect();
    this._db.query(`INSERT INTO users VALUES ('${user.getName()}', '${user.getEmail()}')`);
    this._db.disconnect();
  }
}

// 使用例
const mysqlDb = new MySQLDatabase();
const userRepo = new UserRepository(mysqlDb); // MySQLを使う

const postgresDb = new PostgreSQLDatabase();
const userRepo2 = new UserRepository(postgresDb); // PostgreSQLを使う

// テスト用のモックも簡単に作れる
class MockDatabase implements Database {
  connect(): void {}
  query(sql: string): void {
    console.log('テスト用のクエリ実行');
  }
  disconnect(): void {}
}
```

**メリット**:
- データベースの種類を変更しても、`UserRepository`を変更する必要がない
- テスト時にモックを使える
- 再利用性が高い

## インターフェースの活用

### インターフェースとは

インターフェースは、クラスが実装すべきメソッドの契約を定義します。具体的な実装ではなく、「何ができるか」を定義します。

### 基本的なインターフェース

```typescript
// 通知を送る能力を定義
interface Notifier {
  send(message: string): void;
}

// メール通知の実装
class EmailNotifier implements Notifier {
  send(message: string): void {
    console.log(`メール送信: ${message}`);
  }
}

// SMS通知の実装
class SMSNotifier implements Notifier {
  send(message: string): void {
    console.log(`SMS送信: ${message}`);
  }
}

// 通知機能を使うクラス
class OrderService {
  private _notifier: Notifier;

  constructor(notifier: Notifier) {
    this._notifier = notifier;
  }

  processOrder(orderId: string): void {
    // 注文処理...
    this._notifier.send(`注文 ${orderId} が処理されました`);
  }
}

// 使用例
const emailNotifier = new EmailNotifier();
const orderService = new OrderService(emailNotifier);
orderService.processOrder('ORD-001');
```

### 複数のインターフェースを実装

```typescript
// 読み取り可能
interface Readable {
  read(): string;
}

// 書き込み可能
interface Writable {
  write(data: string): void;
}

// 両方を実装
class FileHandler implements Readable, Writable {
  private _content: string = '';

  read(): string {
    return this._content;
  }

  write(data: string): void {
    this._content = data;
  }
}
```

### インターフェースの継承

```typescript
// 基本のインターフェース
interface Animal {
  name: string;
  makeSound(): void;
}

// 拡張したインターフェース
interface Pet extends Animal {
  owner: string;
  play(): void;
}

class Dog implements Pet {
  name: string;
  owner: string;

  constructor(name: string, owner: string) {
    this.name = name;
    this.owner = owner;
  }

  makeSound(): void {
    console.log('ワンワン');
  }

  play(): void {
    console.log(`${this.name}が遊んでいます`);
  }
}
```

## より複雑な責務の分離

### 例: 注文処理システム

複数の責務を持つシステムを、単一責任の原則に従って分離します。

#### ❌ 悪い例: すべての責務が1つのクラスに

```typescript
class OrderManager {
  private _orders: Order[] = [];

  // 責務1: 注文の作成
  createOrder(userId: string, items: Item[]): Order {
    const order = new Order(userId, items);
    this._orders.push(order);
    return order;
  }

  // 責務2: 在庫管理
  checkStock(itemId: string): boolean {
    // 在庫チェックロジック...
    return true;
  }

  // 責務3: 支払い処理
  processPayment(orderId: string, amount: number): void {
    // 支払い処理ロジック...
    console.log(`支払い処理: ${amount}円`);
  }

  // 責務4: 通知送信
  sendNotification(userId: string, message: string): void {
    // 通知送信ロジック...
    console.log(`通知: ${message}`);
  }

  // 責務5: データベース保存
  saveToDatabase(order: Order): void {
    // データベース保存ロジック...
    console.log('データベースに保存');
  }
}
```

#### ✅ 良い例: 責務を分離した設計

```typescript
// インターフェース定義
interface OrderRepository {
  save(order: Order): void;
  findById(orderId: string): Order | null;
}

interface StockRepository {
  checkStock(itemId: string): boolean;
  reduceStock(itemId: string, quantity: number): void;
}

interface PaymentProcessor {
  processPayment(orderId: string, amount: number): Promise<boolean>;
}

interface Notifier {
  send(userId: string, message: string): void;
}

// 各責務を分離したクラス

// 責務1: 注文の管理
class OrderService {
  private _orderRepository: OrderRepository;
  private _stockRepository: StockRepository;
  private _paymentProcessor: PaymentProcessor;
  private _notifier: Notifier;

  constructor(
    orderRepository: OrderRepository,
    stockRepository: StockRepository,
    paymentProcessor: PaymentProcessor,
    notifier: Notifier
  ) {
    this._orderRepository = orderRepository;
    this._stockRepository = stockRepository;
    this._paymentProcessor = paymentProcessor;
    this._notifier = notifier;
  }

  async createOrder(userId: string, items: Item[]): Promise<Order> {
    // 在庫チェック
    for (const item of items) {
      if (!this._stockRepository.checkStock(item.getId())) {
        throw new Error(`在庫が不足しています: ${item.getId()}`);
      }
    }

    // 注文作成
    const order = new Order(userId, items);
    this._orderRepository.save(order);

    // 在庫を減らす
    for (const item of items) {
      this._stockRepository.reduceStock(item.getId(), item.getQuantity());
    }

    // 支払い処理
    const success = await this._paymentProcessor.processPayment(
      order.getId(),
      order.getTotalAmount()
    );

    if (!success) {
      throw new Error('支払い処理に失敗しました');
    }

    // 通知送信
    this._notifier.send(userId, `注文 ${order.getId()} が完了しました`);

    return order;
  }
}

// 責務2: 在庫管理の実装
class StockRepositoryImpl implements StockRepository {
  private _stock: Map<string, number> = new Map();

  checkStock(itemId: string): boolean {
    const quantity = this._stock.get(itemId) || 0;
    return quantity > 0;
  }

  reduceStock(itemId: string, quantity: number): void {
    const current = this._stock.get(itemId) || 0;
    this._stock.set(itemId, current - quantity);
  }
}

// 責務3: 支払い処理の実装
class CreditCardPaymentProcessor implements PaymentProcessor {
  async processPayment(orderId: string, amount: number): Promise<boolean> {
    console.log(`クレジットカードで ${amount}円 を処理`);
    // 実際の支払い処理...
    return true;
  }
}

// 責務4: 通知送信の実装
class EmailNotifierImpl implements Notifier {
  send(userId: string, message: string): void {
    console.log(`ユーザー ${userId} にメール送信: ${message}`);
  }
}

// 責務5: データベース保存の実装
class OrderRepositoryImpl implements OrderRepository {
  private _orders: Order[] = [];

  save(order: Order): void {
    this._orders.push(order);
    console.log(`注文を保存: ${order.getId()}`);
  }

  findById(orderId: string): Order | null {
    return this._orders.find(o => o.getId() === orderId) || null;
  }
}

// 使用例
const orderRepo = new OrderRepositoryImpl();
const stockRepo = new StockRepositoryImpl();
const paymentProcessor = new CreditCardPaymentProcessor();
const notifier = new EmailNotifierImpl();

const orderService = new OrderService(
  orderRepo,
  stockRepo,
  paymentProcessor,
  notifier
);

// 注文を作成
orderService.createOrder('user-001', [/* items */]);
```

**メリット**:
- 各クラスが単一の責務を持つ
- テストが容易（各クラスを個別にテストできる）
- 変更の影響範囲が限定的
- 再利用性が高い（他のシステムでも使える）

## 依存性の注入（Dependency Injection）

依存性の注入とは、クラスが必要な依存関係を外部から受け取る設計パターンです。

### コンストラクタインジェクション

```typescript
class UserService {
  private _userRepository: UserRepository;
  private _emailService: EmailService;

  // 依存関係をコンストラクタで受け取る
  constructor(userRepository: UserRepository, emailService: EmailService) {
    this._userRepository = userRepository;
    this._emailService = emailService;
  }

  registerUser(name: string, email: string): void {
    const user = new User(name, email);
    this._userRepository.save(user);
    this._emailService.sendWelcomeEmail(email);
  }
}
```

### セッターインジェクション

```typescript
class UserService {
  private _userRepository?: UserRepository;
  private _emailService?: EmailService;

  setUserRepository(repository: UserRepository): void {
    this._userRepository = repository;
  }

  setEmailService(service: EmailService): void {
    this._emailService = service;
  }
}
```

**推奨**: コンストラクタインジェクションの方が、依存関係が明確で、必須であることが保証されます。

## 実践例: 書籍管理システム

```typescript
// インターフェース定義
interface BookRepository {
  save(book: Book): void;
  findById(id: string): Book | null;
  findAll(): Book[];
}

interface BookValidator {
  validate(book: Book): boolean;
}

interface BookFormatter {
  format(book: Book): string;
}

// 実装
class InMemoryBookRepository implements BookRepository {
  private _books: Book[] = [];

  save(book: Book): void {
    this._books.push(book);
  }

  findById(id: string): Book | null {
    return this._books.find(b => b.getId() === id) || null;
  }

  findAll(): Book[] {
    return [...this._books];
  }
}

class BookValidatorImpl implements BookValidator {
  validate(book: Book): boolean {
    return book.getTitle().trim().length > 0 &&
           book.getAuthor().trim().length > 0 &&
           book.getIsbn().trim().length > 0;
  }
}

class JSONBookFormatter implements BookFormatter {
  format(book: Book): string {
    return JSON.stringify({
      id: book.getId(),
      title: book.getTitle(),
      author: book.getAuthor(),
      isbn: book.getIsbn()
    });
  }
}

// サービス層
class BookService {
  private _repository: BookRepository;
  private _validator: BookValidator;
  private _formatter: BookFormatter;

  constructor(
    repository: BookRepository,
    validator: BookValidator,
    formatter: BookFormatter
  ) {
    this._repository = repository;
    this._validator = validator;
    this._formatter = formatter;
  }

  addBook(book: Book): void {
    if (!this._validator.validate(book)) {
      throw new Error('無効な書籍データです');
    }
    this._repository.save(book);
  }

  getBookAsJson(id: string): string {
    const book = this._repository.findById(id);
    if (!book) {
      throw new Error('書籍が見つかりません');
    }
    return this._formatter.format(book);
  }
}
```

## チェックリスト

クラス間の関係性を設計する際に確認すべきこと：

- [ ] クラスは具体的な実装ではなく、インターフェースに依存しているか？
- [ ] 依存関係は外部から注入されているか？（依存性の注入）
- [ ] 各クラスは単一の責務を持っているか？
- [ ] テスト時にモックやスタブを使いやすい設計か？
- [ ] 変更の影響範囲が限定的か？

## 次のステップ

Step3では、以下の内容を学びます：
- デザインパターンの活用
- リファクタリングのテクニック
- 実践的なクリーンコードの書き方

## 練習問題

以下の要件でシステムを設計してみましょう：

**要件**: ブログ投稿システム
- ブログ投稿の作成・取得・更新・削除ができる
- 投稿はバリデーションが必要
- 投稿作成時に通知を送る
- 投稿をJSON形式でエクスポートできる

**ヒント**: 
- インターフェースを使って各責務を分離する
- Repository、Validator、Notifier、Formatterなどのインターフェースを定義する
- 依存性の注入を使って疎結合な設計にする

