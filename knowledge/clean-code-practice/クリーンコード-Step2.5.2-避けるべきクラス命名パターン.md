# クリーンコード Step2.5.2: 避けるべきクラス命名パターン

## 目標
- 曖昧な命名がもたらす問題を理解する
- 「何でも入れられる」名前を避ける
- 具体的で明確な命名を学ぶ

## なぜ命名が重要なのか

クラス名は、そのクラスの**責務**と**目的**を表現します。曖昧な名前は、責務の境界を曖昧にし、クリーンコードの原則を損ないます。

## 避けるべき命名パターン

### 1. `Settings` / `Config`

**問題点**: 何の設定なのか不明確で、あらゆる設定値を詰め込む「ゴミ箱クラス」になりがち

```typescript
// ❌ 悪い例: 何でも入れられる
class AppSettings {
  private _apiUrl: string;           // API関連
  private _apiTimeout: number;
  private _maxRetryCount: number;
  
  private _theme: string;            // UI関連
  private _fontSize: number;
  private _language: string;
  
  private _userId: string;           // ユーザー関連
  private _userName: string;
  
  private _debugMode: boolean;       // アプリケーション関連
  private _logLevel: string;
  
  // 問題点:
  // - 責務が多すぎる（API、UI、ユーザー、アプリケーション）
  // - どれか1つが変わると、このクラス全体が影響を受ける
  // - テストが難しい（すべての設定をモックする必要がある）
}

// ✅ 良い例: 責務ごとに分離
class ApiConfiguration {
  private _baseUrl: string;
  private _timeout: number;
  private _maxRetryCount: number;

  constructor(baseUrl: string, timeout: number, maxRetryCount: number) {
    this._baseUrl = baseUrl;
    this._timeout = timeout;
    this._maxRetryCount = maxRetryCount;
  }

  getBaseUrl(): string {
    return this._baseUrl;
  }

  getTimeout(): number {
    return this._timeout;
  }

  getMaxRetryCount(): number {
    return this._maxRetryCount;
  }
}

class UserPreferences {
  private _theme: string;
  private _fontSize: number;
  private _language: string;

  constructor(theme: string, fontSize: number, language: string) {
    this._theme = theme;
    this._fontSize = fontSize;
    this._language = language;
  }

  getTheme(): string {
    return this._theme;
  }

  getFontSize(): number {
    return this._fontSize;
  }

  getLanguage(): string {
    return this._language;
  }
}

class ApplicationMode {
  private _isDebugMode: boolean;
  private _logLevel: string;

  constructor(isDebugMode: boolean, logLevel: string) {
    this._isDebugMode = isDebugMode;
    this._logLevel = logLevel;
  }

  isDebugMode(): boolean {
    return this._isDebugMode;
  }

  getLogLevel(): string {
    return this._logLevel;
  }
}
```

### 2. `Manager` / `Handler` / `Controller`

**問題点**: 何を管理/処理/制御しているのか不明確で、複数の責務が混在しがち

```typescript
// ❌ 悪い例: 何でもやる「マネージャー」
class UserManager {
  // 責務1: ユーザーデータの保存
  saveUser(user: User): void {
    this._database.save(user);
  }

  // 責務2: バリデーション
  validateUser(user: User): boolean {
    return user.getName().length > 0;
  }

  // 責務3: メール送信
  sendWelcomeEmail(email: string): void {
    this._emailService.send(email, 'Welcome!');
  }

  // 責務4: 認証
  authenticateUser(email: string, password: string): boolean {
    // 認証ロジック...
    return true;
  }

  // 責務5: パスワードハッシュ化
  hashPassword(password: string): string {
    // ハッシュ化ロジック...
    return '';
  }

  // 問題点:
  // - 「管理」という曖昧な名前に、あらゆる機能を詰め込んでいる
  // - 単一責任の原則に反する
  // - 変更理由が複数ある
}

// ✅ 良い例: 責務ごとに分離
class UserRepository {
  saveUser(user: User): void {
    this._database.save(user);
  }

  findById(id: string): User | null {
    return this._database.findById(id);
  }
}

class UserValidator {
  validate(user: User): boolean {
    return user.getName().length > 0 && 
           user.getEmail().includes('@');
  }
}

class UserNotificationService {
  sendWelcomeEmail(email: string): void {
    this._emailService.send(email, 'Welcome!');
  }
}

class UserAuthenticationService {
  authenticate(email: string, password: string): boolean {
    // 認証ロジック...
    return true;
  }
}

class PasswordHasher {
  hash(password: string): string {
    // ハッシュ化ロジック...
    return '';
  }
}
```

### 3. `Util` / `Helper` / `Common`

**問題点**: 関連性のない関数の寄せ集めになりがち

```typescript
// ❌ 悪い例: 何でも入れられる「ユーティリティ」
class Util {
  static formatDate(date: Date): string {
    // 日付フォーマット
    return '';
  }

  static validateEmail(email: string): boolean {
    // メールバリデーション
    return true;
  }

  static calculateTax(amount: number): number {
    // 税計算
    return amount * 1.1;
  }

  static sendNotification(message: string): void {
    // 通知送信
  }

  // 問題点:
  // - 関連性のない機能が混在
  // - どこに何があるか分からない
  // - 「困ったらUtilに入れる」という悪習慣につながる
}

// ✅ 良い例: 目的ごとに分離
class DateFormatter {
  static format(date: Date, format: string = 'YYYY-MM-DD'): string {
    // 日付フォーマット
    return '';
  }
}

class EmailValidator {
  static validate(email: string): boolean {
    return email.includes('@') && email.includes('.');
  }
}

class TaxCalculator {
  private static readonly TAX_RATE = 0.1;

  static calculate(amount: number): number {
    return amount * (1 + this.TAX_RATE);
  }
}

class NotificationSender {
  static send(message: string): void {
    // 通知送信
  }
}
```

### 4. `Data` / `Info` / `Object`

**問題点**: 何のデータ/情報なのか不明確

```typescript
// ❌ 悪い例: 何のデータか不明確
class UserData {
  private _name: string;
  private _email: string;
  // これは何のためのデータ？表示用？保存用？
}

class OrderInfo {
  private _orderId: string;
  private _items: Item[];
  private _totalAmount: number;
  private _shippingAddress: string;
  // どんな情報を表現している？
}

// ⚠️ 許容される場合
// DTOや値オブジェクトとして、明確な目的がある場合は許容される
class UserInfo {
  private _userName: string;
  private _departmentName: string;
  private _managerName: string;
  // レポート生成のための情報だと文脈から明確な場合はOK
}

// ✅ より良い例: 目的や概念を表す
class UserProfile {
  private _name: string;
  private _email: string;
  // ユーザーの「プロフィール」という概念
}

class UserCredentials {
  private _email: string;
  private _password: string;
  // 認証情報という概念
}

class OrderSummary {
  private _orderId: string;
  private _totalAmount: number;
  // 注文の「要約」という概念
}

class OrderDetails {
  private _orderId: string;
  private _items: Item[];
  private _totalAmount: number;
  private _shippingAddress: string;
  // 注文の「詳細」という概念
}
```

### 5. `Service` の乱用

**問題点**: 何でも`Service`にすると、責務が曖昧になる

```typescript
// ❌ 悪い例: 曖昧な「サービス」
class UserService {
  // データアクセス
  findUser(id: string): User { return null!; }
  saveUser(user: User): void {}
  
  // ビジネスロジック
  registerUser(name: string, email: string): User { return null!; }
  deactivateUser(id: string): void {}
  
  // メール送信
  sendWelcomeEmail(email: string): void {}
  
  // 問題点:
  // - 「サービス」という名前が抽象的すぎる
  // - 複数の責務が混在
}

// ✅ 良い例: 責務を明確にする
class UserRepository {
  findUser(id: string): User { return null!; }
  saveUser(user: User): void {}
}

class UserRegistrationService {
  register(name: string, email: string): User {
    // 登録処理
    return null!;
  }
}

class UserDeactivationService {
  deactivate(id: string): void {
    // 無効化処理
  }
}

class UserNotificationService {
  sendWelcomeEmail(email: string): void {
    // メール送信
  }
}
```

## 良い命名の原則

### 1. 具体的な名詞を使う

```typescript
// ❌ 抽象的
class DataManager { }
class InfoHandler { }

// ✅ 具体的
class ProductCatalog { }
class OrderProcessor { }
class PaymentGateway { }
```

### 2. 責務を表す名前にする

```typescript
// ❌ 責務が不明確
class Helper { }
class Processor { }

// ✅ 責務が明確
class PasswordHasher { }
class OrderValidator { }
class EmailFormatter { }
```

### 3. ドメインの言葉を使う

```typescript
// ❌ 技術的な名前
class DataStorage { }
class DataRetriever { }

// ✅ ドメインの言葉
class ShoppingCart { }
class Inventory { }
class Invoice { }
```

### 4. 長くても明確な名前を選ぶ

```typescript
// ❌ 短いが曖昧
class Handler { }
class Mgr { }

// ✅ 長いが明確
class OrderPaymentProcessor { }
class UserAuthenticationValidator { }
```

## 命名チェックリスト

クラス名を付ける際に確認すべきこと：

- [ ] クラス名だけで、何をするクラスか理解できるか？
- [ ] `Manager`, `Handler`, `Util`, `Helper`などの曖昧な名前を使っていないか？
- [ ] `Settings`, `Config`, `Data`, `Info`を使う場合、本当に適切か？
- [ ] 責務が明確か？（1つの理由でしか変更されないか）
- [ ] ドメインの言葉を使っているか？
- [ ] 他の開発者が見ても、誤解なく理解できるか？

## 実践例: リファクタリング

### Before: 曖昧な命名

```typescript
class OrderManager {
  private _orderRepository: OrderRepository;
  private _emailService: EmailService;
  private _paymentGateway: PaymentGateway;

  createOrder(items: Item[]): Order {
    // 注文作成
    const order = new Order(items);
    this._orderRepository.save(order);
    this._emailService.send('Order created');
    return order;
  }

  processPayment(orderId: string, amount: number): void {
    // 支払い処理
    this._paymentGateway.charge(amount);
  }

  cancelOrder(orderId: string): void {
    // 注文キャンセル
    const order = this._orderRepository.findById(orderId);
    order.cancel();
    this._orderRepository.save(order);
  }
}
```

### After: 明確な命名

```typescript
class OrderCreationService {
  private _orderRepository: OrderRepository;
  private _notificationService: OrderNotificationService;

  create(items: Item[]): Order {
    const order = new Order(items);
    this._orderRepository.save(order);
    this._notificationService.notifyOrderCreated(order);
    return order;
  }
}

class OrderPaymentProcessor {
  private _paymentGateway: PaymentGateway;

  processPayment(orderId: string, amount: number): void {
    this._paymentGateway.charge(amount);
  }
}

class OrderCancellationService {
  private _orderRepository: OrderRepository;

  cancel(orderId: string): void {
    const order = this._orderRepository.findById(orderId);
    if (!order) {
      throw new Error('Order not found');
    }
    order.cancel();
    this._orderRepository.save(order);
  }
}
```

## まとめ

### 避けるべき命名パターン

| パターン | 問題点 | 代替案 |
|---------|-------|--------|
| `Settings` / `Config` | 何でも入れられる | 責務ごとに分離（`ApiConfiguration`, `UserPreferences`） |
| `Manager` / `Handler` | 曖昧で責務が多い | 具体的な動詞（`OrderProcessor`, `PaymentValidator`） |
| `Util` / `Helper` | 関連性のない寄せ集め | 目的ごとに分離（`DateFormatter`, `EmailValidator`） |
| `Data` / `Info` | 何のデータか不明確 | 概念を表す名前（`UserProfile`, `OrderSummary`） |
| `Service`の乱用 | 責務が曖昧 | 具体的な責務（`OrderCreationService`, `PaymentProcessor`） |

### 良い命名の原則

1. **具体的な名詞を使う**: 何をするクラスか明確に
2. **責務を表す**: 1つの責務が名前から分かる
3. **ドメインの言葉**: 技術用語より業務用語
4. **明確さ優先**: 短さより分かりやすさ

クラス名は、コードの意図を伝える最初の手がかりです。曖昧な名前を避け、明確で具体的な名前を選びましょう。

