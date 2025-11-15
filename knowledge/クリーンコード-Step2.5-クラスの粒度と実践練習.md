# クリーンコード Step2.5: クラスの粒度と実践練習

## 目標
- クラスの適切な粒度を理解する
- クラス間の呼び出しにおける注意点を学ぶ
- 複数のクラスを扱う実践的な練習を行う

## クラスはどんな粒度で切り分けたらいいのか

### 粒度の判断基準

クラスを切り分ける際の判断基準を理解しましょう。

#### 1. 単一責任の原則に従う

**原則**: 1つのクラスは1つの理由でしか変更されてはいけない

```typescript
// ❌ 悪い例: 複数の責務が混在
class UserManager {
  private _users: User[] = [];

  // 責務1: ユーザー管理
  addUser(user: User): void {
    this._users.push(user);
  }

  // 責務2: データベース操作
  saveToDatabase(): void {
    // データベース保存...
  }

  // 責務3: メール送信
  sendWelcomeEmail(email: string): void {
    // メール送信...
  }

  // 責務4: ログ出力
  logUserActivity(userId: string): void {
    // ログ出力...
  }
}

// ✅ 良い例: 責務を分離
class UserRepository {
  private _users: User[] = [];

  addUser(user: User): void {
    this._users.push(user);
  }

  findById(id: string): User | null {
    return this._users.find(u => u.getId() === id) || null;
  }
}

class DatabaseService {
  save(data: any): void {
    // データベース保存...
  }
}

class EmailService {
  sendWelcomeEmail(email: string): void {
    // メール送信...
  }
}

class Logger {
  logActivity(userId: string): void {
    // ログ出力...
  }
}
```

#### 2. クラスが大きすぎる場合のサイン

以下のような場合は、クラスを分割することを検討しましょう：

- **メソッドが10個以上ある**: 複数の責務が混在している可能性
- **クラス名に「and」や「or」が含まれる**: 複数の責務を示唆
- **変更理由が複数ある**: 異なる理由で変更される部分を分離
  - **変更理由とは**: そのクラスが変更される「きっかけ」や「原因」のこと
  - 例：ビジネスルールの変更、技術的な変更、外部システムの変更、UI要件の変更など
  - 異なる理由で変更される部分が同じクラスにあると、そのクラスは複数の責務を持っている
  - 単一責任の原則では「1つのクラスは1つの理由でしか変更されてはいけない」

```typescript
// ❌ 悪い例: 複数の変更理由が混在
class OrderManager {
  // 変更理由1: ビジネスルールの変更（割引率の変更など）
  calculateDiscount(order: Order): number {
    if (order.getTotal() > 10000) {
      return order.getTotal() * 0.1; // 10%割引
    }
    return 0;
  }

  // 変更理由2: データベース技術の変更（MySQL → PostgreSQLなど）
  saveToDatabase(order: Order): void {
    // MySQL固有のコード
    mysql.query('INSERT INTO orders ...');
  }

  // 変更理由3: UI要件の変更（表示形式の変更など）
  formatOrderForDisplay(order: Order): string {
    return `注文番号: ${order.getId()}\n合計: ${order.getTotal()}円`;
  }
}

// 問題点:
// - ビジネスルールが変わると → calculateDiscountを変更
// - データベースが変わると → saveToDatabaseを変更
// - UI要件が変わると → formatOrderForDisplayを変更
// → 1つのクラスが複数の理由で変更される

// ✅ 良い例: 変更理由ごとに分離
// 変更理由1: ビジネスルールの変更のみ
class DiscountCalculator {
  calculate(order: Order): number {
    if (order.getTotal() > 10000) {
      return order.getTotal() * 0.1;
    }
    return 0;
  }
}

// 変更理由2: データベース技術の変更のみ
interface OrderRepository {
  save(order: Order): void;
}

class MySQLOrderRepository implements OrderRepository {
  save(order: Order): void {
    mysql.query('INSERT INTO orders ...');
  }
}

// 変更理由3: UI要件の変更のみ
class OrderFormatter {
  format(order: Order): string {
    return `注文番号: ${order.getId()}\n合計: ${order.getTotal()}円`;
  }
}
```

- **テストが難しい**: 依存関係が複雑すぎる可能性

```typescript
// ❌ 悪い例: メソッドが多すぎる
class OrderProcessor {
  // 注文関連
  createOrder(): void {}
  updateOrder(): void {}
  cancelOrder(): void {}
  getOrder(): void {}
  
  // 在庫関連
  checkStock(): void {}
  reduceStock(): void {}
  increaseStock(): void {}
  
  // 支払い関連
  processPayment(): void {}
  refundPayment(): void {}
  
  // 通知関連
  sendEmail(): void {}
  sendSMS(): void {}
  
  // レポート関連
  generateReport(): void {}
  exportReport(): void {}
}

// ✅ 良い例: 責務ごとに分離
class OrderService {
  createOrder(): void {}
  updateOrder(): void {}
  cancelOrder(): void {}
  getOrder(): void {}
}

class StockService {
  checkStock(): void {}
  reduceStock(): void {}
  increaseStock(): void {}
}

class PaymentService {
  processPayment(): void {}
  refundPayment(): void {}
}

class NotificationService {
  sendEmail(): void {}
  sendSMS(): void {}
}

class ReportService {
  generateReport(): void {}
  exportReport(): void {}
}
```

#### 3. クラスが小さすぎる場合のサイン

逆に、クラスが小さすぎる場合もあります：

- **データだけを保持するクラス**: 値オブジェクト（Value Object）として扱う
- **1つのメソッドしかない**: ユーティリティ関数として扱うか、他のクラスに統合

```typescript
// ❌ 悪い例: 小さすぎるクラス
class NameValidator {
  validate(name: string): boolean {
    return name.trim().length > 0;
  }
}

class EmailValidator {
  validate(email: string): boolean {
    return email.includes('@');
  }
}

// ✅ 良い例: 関連する機能をまとめる
class UserValidator {
  validateName(name: string): boolean {
    return name.trim().length > 0;
  }

  validateEmail(email: string): boolean {
    return email.includes('@');
  }

  validateUser(user: User): boolean {
    return this.validateName(user.getName()) && 
           this.validateEmail(user.getEmail());
  }
}
```

#### 4. 粒度の判断フローチャート

```
クラスを設計する際の判断フロー：

1. このクラスは何を「知っている」か？（データ）
2. このクラスは何を「できる」か？（振る舞い）
3. 変更理由は1つか？
   ├─ Yes → 適切な粒度
   └─ No → 分割を検討
4. メソッド数は10個以下か？
   ├─ Yes → 適切な粒度
   └─ No → 分割を検討
5. テストは書きやすいか？
   ├─ Yes → 適切な粒度
   └─ No → 依存関係を見直す
```

## クラスを別のクラスが呼ぶときの注意点

### 1. 循環依存を避ける

クラスAがクラスBに依存し、クラスBがクラスAに依存する状態は避けましょう。

#### 循環依存がなぜダメなのか？

循環依存には以下のような問題があります：

1. **コンパイル/ビルドの問題**
   - クラスAとクラスBが互いに参照しているため、どちらを先にコンパイルすべきか判断できない
   - モジュールシステムによっては、循環参照が解決できずエラーになる場合がある

2. **テストの困難さ**
   - クラスAをテストするにはクラスBが必要で、クラスBをテストするにはクラスAが必要
   - モックやスタブを作りにくく、単体テストが書きづらい

3. **変更の影響範囲が大きい**
   - クラスAを変更するとクラスBに影響し、クラスBを変更するとクラスAに影響する
   - 変更の影響が予測しにくく、バグが発生しやすい

4. **理解しにくいコード**
   - 依存関係が複雑で、コードの流れを追いにくい
   - どちらが「親」でどちらが「子」なのか不明確

5. **メモリリークの可能性**
   - 相互参照により、ガベージコレクションが正しく機能しない場合がある
   - オブジェクトが適切に解放されず、メモリリークが発生する可能性

```typescript
// ❌ 悪い例: 循環依存
class User {
  private _orders: Order[] = [];

  addOrder(order: Order): void {
    this._orders.push(order);
    order.setUser(this); // 循環参照
  }
}

class Order {
  private _user?: User;

  setUser(user: User): void {
    this._user = user;
  }
}

// 問題点の具体例:
// 1. UserをテストするにはOrderが必要、OrderをテストするにはUserが必要
// 2. Userを変更するとOrderに影響、Orderを変更するとUserに影響
// 3. 依存関係が複雑で理解しにくい
```

// ✅ 良い例: 一方向の依存関係
class User {
  private _orders: Order[] = [];

  addOrder(order: Order): void {
    this._orders.push(order);
  }

  getOrders(): Order[] {
    return [...this._orders];
  }
}

class Order {
  private _userId: string; // UserオブジェクトではなくIDを保持

  constructor(userId: string) {
    this._userId = userId;
  }

  getUserId(): string {
    return this._userId;
  }
}

// 良い点:
// 1. User → Order の一方向の依存関係のみ（循環なし）
// 2. OrderはUserオブジェクトではなくIDを保持するため、Userクラスに依存しない
// 3. Orderを単独でテストできる（Userクラスがなくてもテスト可能）
// 4. Userを変更してもOrderに影響しない（OrderはIDしか知らない）
// 5. 必要に応じて、UserServiceなどでOrderからUserを取得できる
```

### 2. インターフェースを通じて呼び出す

具体的な実装ではなく、インターフェースに依存しましょう。

```typescript
// ❌ 悪い例: 具体的な実装に依存
class OrderService {
  private _emailService: EmailService; // 具体的なクラスに依存

  sendOrderConfirmation(orderId: string): void {
    this._emailService.send(`注文 ${orderId} が完了しました`);
  }
}

// ✅ 良い例: インターフェースに依存
interface NotificationService {
  send(message: string): void;
}

class OrderService {
  private _notificationService: NotificationService; // インターフェースに依存

  constructor(notificationService: NotificationService) {
    this._notificationService = notificationService;
  }

  sendOrderConfirmation(orderId: string): void {
    this._notificationService.send(`注文 ${orderId} が完了しました`);
  }
}
```

### 3. 呼び出し側に不要な詳細を知らせない（情報隠蔽）

クラスを呼び出す際、呼び出し側が自分の責務に関係ない詳細を知る必要がある設計は避けましょう。

#### 不要な詳細を知らせることの問題点

1. **責務の混在**: 呼び出し側が、自分の責務に関係ない他のクラスの構造を知る必要がある
2. **変更の影響範囲が大きい**: 途中のクラスの構造が変わると、呼び出し側も影響を受ける
3. **テストが難しい**: すべての依存関係をモックする必要がある
4. **可読性の低下**: 深いネストで、何をしているのか理解しにくい
5. **単一責任の原則に反する**: 複数のクラスの詳細を知る必要がある

#### 解決方法（情報隠蔽・カプセル化）

- **中間オブジェクトを作る**: 複数の情報をまとめたオブジェクトを返す
- **専用のサービスクラス**: 複雑な取得ロジックを責務として持つクラスを作る
- **値オブジェクト**: 関連するデータを1つのオブジェクトにまとめる

```typescript
// ❌ 悪い例: OrderServiceが配送情報取得の詳細を知っている
class OrderService {
  processOrder(orderId: string): void {
    const order = this._orderRepository.findById(orderId);
    const user = this._userRepository.findById(order.getUserId());
    const address = user.getAddress();
    const country = address.getCountry();
    const shippingCost = this._shippingCalculator.calculate(country.getCode());
    // 問題点:
    // - OrderService（注文処理が責務）が、User → Address → Countryの構造を知る必要がある
    // - OrderServiceの責務は「注文処理」であり、「ユーザーの住所構造を知る」ことではない
    // - User、Address、Countryの構造が変わると、OrderServiceも変更が必要
  }
}

// ✅ 良い例: ShippingServiceが配送情報取得の責務を持つ
class OrderService {
  processOrder(orderId: string): void {
    const order = this._orderRepository.findById(orderId);
    const shippingInfo = this._shippingService.getShippingInfo(order);
    const shippingCost = shippingInfo.getCost();
    // 良い点:
    // - OrderServiceは「注文処理」だけに集中できる
    // - 配送情報の取得方法はShippingServiceが知っている（情報隠蔽）
    // - User、Address、Countryの構造が変わっても、OrderServiceは影響を受けない
  }
}

// 値オブジェクト: 配送情報をまとめる
class ShippingInfo {
  private _country: string;
  private _cost: number;

  constructor(country: string, cost: number) {
    this._country = country;
    this._cost = cost;
  }

  getCountry(): string {
    return this._country;
  }

  getCost(): number {
    return this._cost;
  }
}

// ShippingServiceが「配送情報の取得」という責務を持つ
class ShippingService {
  getShippingInfo(order: Order): ShippingInfo {
    // ここでUser → Address → Countryのネストを扱うのはShippingServiceの責務
    const user = this._userRepository.findById(order.getUserId());
    if (!user) {
      throw new Error('ユーザーが見つかりません');
    }

    const address = user.getAddress();
    if (!address) {
      throw new Error('住所が見つかりません');
    }

    const country = address.getCountry();
    const cost = this._shippingCalculator.calculate(country.getCode());
    return new ShippingInfo(country, cost);
  }
  // 重要: ネストがShippingService内にあるのは問題ない
  // なぜなら「配送情報の取得」はShippingServiceの責務だから
}
```

#### もう一つの例: レポート生成

```typescript
// ❌ 悪い例: ReportServiceがユーザー情報取得の詳細を知っている
class ReportService {
  generateUserReport(userId: string): string {
    const user = this._userRepository.findById(userId);
    const profile = user.getProfile();
    const company = profile.getCompany();
    const department = company.getDepartment();
    const manager = department.getManager();
    const managerName = manager.getName();
    
    return `ユーザー: ${user.getName()}, 部署: ${department.getName()}, 上司: ${managerName}`;
    // 問題点:
    // - ReportService（レポート生成が責務）が、User → Profile → Company → Departmentの構造を知る必要がある
    // - ReportServiceの責務は「レポート生成」であり、「ユーザー情報の取得方法を知る」ことではない
    // - User、Profile、Company、Departmentの構造が変わると、ReportServiceも変更が必要
  }
}

// ✅ 良い例: UserInfoServiceがユーザー情報取得の責務を持つ
class ReportService {
  generateUserReport(userId: string): string {
    const userInfo = this._userInfoService.getUserInfo(userId);
    return `ユーザー: ${userInfo.getUserName()}, 部署: ${userInfo.getDepartmentName()}, 上司: ${userInfo.getManagerName()}`;
    // 良い点:
    // - ReportServiceは「レポート生成」だけに集中できる
    // - ユーザー情報の取得方法はUserInfoServiceが知っている（情報隠蔽）
    // - User、Profile、Company、Departmentの構造が変わっても、ReportServiceは影響を受けない
    // - ReportServiceはUserInfoの構造だけを知れば良い
  }
}

// 値オブジェクト: レポートに必要なユーザー情報をまとめる
class UserInfo {
  private _userName: string;
  private _departmentName: string;
  private _managerName: string;

  constructor(userName: string, departmentName: string, managerName: string) {
    this._userName = userName;
    this._departmentName = departmentName;
    this._managerName = managerName;
  }

  getUserName(): string {
    return this._userName;
  }

  getDepartmentName(): string {
    return this._departmentName;
  }

  getManagerName(): string {
    return this._managerName;
  }
}

// UserInfoServiceが「ユーザー情報の取得」という責務を持つ
class UserInfoService {
  getUserInfo(userId: string): UserInfo {
    // ここでUser → Profile → Company → Departmentのネストを扱うのはUserInfoServiceの責務
    const user = this._userRepository.findById(userId);
    if (!user) {
      throw new Error(`ユーザーが見つかりません: ${userId}`);
    }

    const profile = user.getProfile();
    if (!profile) {
      throw new Error('プロフィールが見つかりません');
    }

    const company = profile.getCompany();
    if (!company) {
      throw new Error('会社情報が見つかりません');
    }

    const department = company.getDepartment();
    if (!department) {
      throw new Error('部署情報が見つかりません');
    }

    const manager = department.getManager();
    const managerName = manager ? manager.getName() : 'なし';

    return new UserInfo(
      user.getName(),
      department.getName(),
      managerName
    );
  }
  // 重要: UserInfoService内にネストがあるのは問題ない
  // なぜなら「ユーザー情報の取得」はUserInfoServiceの責務だから
  // ReportServiceはこの詳細を知る必要がない（情報隠蔽）
}
```

#### まとめ: 何が改善されたのか？

**ネストを別のクラスに移動しただけでは？**
→ いいえ、**責務の分離**と**情報隠蔽**を実現しています。

- **悪い例**: `ReportService`が「レポート生成」と「ユーザー情報取得」の両方の詳細を知っている
- **良い例**: `ReportService`は「レポート生成」に集中し、「ユーザー情報取得」の詳細は`UserInfoService`が隠蔽

**ネストは悪ではない**
- `UserInfoService`内にネストがあることは問題ない
- 重要なのは、**適切な責務を持つクラスがネストを扱う**こと
- 呼び出し側は、自分の責務に関係ない詳細を知らなくて済む
```

### 4. nullチェックとエラーハンドリング

他のクラスを呼び出す際は、適切なエラーハンドリングを行いましょう。

```typescript
// ❌ 悪い例: nullチェックがない
class OrderService {
  getOrderTotal(orderId: string): number {
    const order = this._orderRepository.findById(orderId);
    return order.getTotal(); // orderがnullの場合エラー
  }
}

// ✅ 良い例: 適切なエラーハンドリング
class OrderService {
  getOrderTotal(orderId: string): number {
    const order = this._orderRepository.findById(orderId);
    if (!order) {
      throw new Error(`注文が見つかりません: ${orderId}`);
    }
    return order.getTotal();
  }

  // または、オプショナルな戻り値
  getOrderTotalSafe(orderId: string): number | null {
    const order = this._orderRepository.findById(orderId);
    return order ? order.getTotal() : null;
  }
}
```

### 5. メソッドチェーンの注意点

メソッドチェーンを使う場合は、null安全にしましょう。

```typescript
// ❌ 悪い例: null安全でないチェーン
class OrderService {
  getShippingAddress(orderId: string): string {
    return this._orderRepository
      .findById(orderId)
      .getUser()
      .getAddress()
      .toString(); // 途中でnullの可能性
  }
}

// ✅ 良い例: オプショナルチェーンやガード句を使う
class OrderService {
  getShippingAddress(orderId: string): string | null {
    const order = this._orderRepository.findById(orderId);
    if (!order) return null;

    const user = order.getUser();
    if (!user) return null;

    const address = user.getAddress();
    return address ? address.toString() : null;
  }

  // または、オプショナルチェーン（TypeScript 3.7+）
  getShippingAddressModern(orderId: string): string | null {
    const order = this._orderRepository.findById(orderId);
    return order?.getUser()?.getAddress()?.toString() ?? null;
  }
}
```

## 実践練習問題

### 練習問題1: ショッピングカートシステム

**要件**:
- 商品をカートに追加・削除できる
- カートの合計金額を計算できる
- 割引を適用できる
- カートの内容を表示できる

**ヒント**:
- `Cart`クラス: カートの状態を管理
- `CartItem`クラス: カート内の商品を表現
- `DiscountCalculator`クラス: 割引計算
- `CartDisplay`クラス: 表示ロジック

**解答例**:

```typescript
// 商品クラス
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

// カートアイテムクラス
class CartItem {
  private _product: Product;
  private _quantity: number;

  constructor(product: Product, quantity: number) {
    this._product = product;
    this._quantity = quantity;
  }

  getProduct(): Product {
    return this._product;
  }

  getQuantity(): number {
    return this._quantity;
  }

  getSubtotal(): number {
    return this._product.getPrice() * this._quantity;
  }

  updateQuantity(quantity: number): void {
    if (quantity <= 0) {
      throw new Error('数量は1以上である必要があります');
    }
    this._quantity = quantity;
  }
}

// 割引計算インターフェース
interface DiscountCalculator {
  calculate(cart: Cart): number;
}

// パーセンテージ割引
class PercentageDiscount implements DiscountCalculator {
  private _percentage: number;

  constructor(percentage: number) {
    this._percentage = percentage;
  }

  calculate(cart: Cart): number {
    const total = cart.getTotal();
    return total * (this._percentage / 100);
  }
}

// 固定額割引
class FixedDiscount implements DiscountCalculator {
  private _amount: number;

  constructor(amount: number) {
    this._amount = amount;
  }

  calculate(cart: Cart): number {
    return this._amount;
  }
}

// カートクラス
class Cart {
  private _items: CartItem[] = [];
  private _discountCalculator?: DiscountCalculator;

  addItem(product: Product, quantity: number): void {
    const existingItem = this._items.find(
      item => item.getProduct().getId() === product.getId()
    );

    if (existingItem) {
      existingItem.updateQuantity(existingItem.getQuantity() + quantity);
    } else {
      this._items.push(new CartItem(product, quantity));
    }
  }

  removeItem(productId: string): void {
    this._items = this._items.filter(
      item => item.getProduct().getId() !== productId
    );
  }

  getItems(): CartItem[] {
    return [...this._items];
  }

  getSubtotal(): number {
    return this._items.reduce((sum, item) => sum + item.getSubtotal(), 0);
  }

  setDiscountCalculator(calculator: DiscountCalculator): void {
    this._discountCalculator = calculator;
  }

  getTotal(): number {
    const subtotal = this.getSubtotal();
    const discount = this._discountCalculator
      ? this._discountCalculator.calculate(this)
      : 0;
    return subtotal - discount;
  }
}

// カート表示クラス
class CartDisplay {
  display(cart: Cart): string {
    const items = cart.getItems();
    if (items.length === 0) {
      return 'カートは空です';
    }

    let output = 'カートの内容:\n';
    items.forEach(item => {
      const product = item.getProduct();
      output += `- ${product.getName()} x${item.getQuantity()}: ${item.getSubtotal()}円\n`;
    });
    output += `小計: ${cart.getSubtotal()}円\n`;
    output += `合計: ${cart.getTotal()}円`;

    return output;
  }
}

// 使用例
const product1 = new Product('P001', 'ノートPC', 100000);
const product2 = new Product('P002', 'マウス', 3000);

const cart = new Cart();
cart.addItem(product1, 1);
cart.addItem(product2, 2);

const discount = new PercentageDiscount(10); // 10%割引
cart.setDiscountCalculator(discount);

const display = new CartDisplay();
console.log(display.display(cart));
```

### 練習問題2: タスク管理システム

**要件**:
- タスクの作成・更新・削除ができる
- タスクに優先度を設定できる
- タスクを完了状態にできる
- タスクを優先度順にソートできる
- タスクの統計情報を取得できる

**ヒント**:
- `Task`クラス: タスクの状態を管理
- `TaskRepository`インターフェース: タスクの永続化
- `TaskSorter`クラス: ソートロジック
- `TaskStatistics`クラス: 統計情報の計算

**解答例**:

```typescript
// 優先度の列挙型
enum Priority {
  LOW = 1,
  MEDIUM = 2,
  HIGH = 3,
  URGENT = 4
}

// タスククラス
class Task {
  private _id: string;
  private _title: string;
  private _description: string;
  private _priority: Priority;
  private _isCompleted: boolean;
  private _createdAt: Date;

  constructor(id: string, title: string, description: string, priority: Priority) {
    this._id = id;
    this._title = title;
    this._description = description;
    this._priority = priority;
    this._isCompleted = false;
    this._createdAt = new Date();
  }

  getId(): string {
    return this._id;
  }

  getTitle(): string {
    return this._title;
  }

  getDescription(): string {
    return this._description;
  }

  getPriority(): Priority {
    return this._priority;
  }

  isCompleted(): boolean {
    return this._isCompleted;
  }

  complete(): void {
    this._isCompleted = true;
  }

  updateTitle(title: string): void {
    if (title.trim().length === 0) {
      throw new Error('タイトルは空にできません');
    }
    this._title = title;
  }

  updatePriority(priority: Priority): void {
    this._priority = priority;
  }
}

// タスクリポジトリインターフェース
interface TaskRepository {
  save(task: Task): void;
  findById(id: string): Task | null;
  findAll(): Task[];
  delete(id: string): void;
}

// メモリ実装
class InMemoryTaskRepository implements TaskRepository {
  private _tasks: Task[] = [];

  save(task: Task): void {
    const existing = this._tasks.find(t => t.getId() === task.getId());
    if (existing) {
      const index = this._tasks.indexOf(existing);
      this._tasks[index] = task;
    } else {
      this._tasks.push(task);
    }
  }

  findById(id: string): Task | null {
    return this._tasks.find(t => t.getId() === id) || null;
  }

  findAll(): Task[] {
    return [...this._tasks];
  }

  delete(id: string): void {
    this._tasks = this._tasks.filter(t => t.getId() !== id);
  }
}

// タスクソーター
class TaskSorter {
  sortByPriority(tasks: Task[]): Task[] {
    return [...tasks].sort((a, b) => b.getPriority() - a.getPriority());
  }

  sortByCreatedAt(tasks: Task[]): Task[] {
    return [...tasks].sort((a, b) => 
      a['_createdAt'].getTime() - b['_createdAt'].getTime()
    );
  }
}

// タスク統計
class TaskStatistics {
  calculateTotal(tasks: Task[]): number {
    return tasks.length;
  }

  calculateCompleted(tasks: Task[]): number {
    return tasks.filter(t => t.isCompleted()).length;
  }

  calculatePending(tasks: Task[]): number {
    return tasks.filter(t => !t.isCompleted()).length;
  }

  calculateCompletionRate(tasks: Task[]): number {
    if (tasks.length === 0) return 0;
    return (this.calculateCompleted(tasks) / tasks.length) * 100;
  }

  getStatistics(tasks: Task[]): {
    total: number;
    completed: number;
    pending: number;
    completionRate: number;
  } {
    return {
      total: this.calculateTotal(tasks),
      completed: this.calculateCompleted(tasks),
      pending: this.calculatePending(tasks),
      completionRate: this.calculateCompletionRate(tasks)
    };
  }
}

// タスクサービス
class TaskService {
  private _repository: TaskRepository;
  private _sorter: TaskSorter;
  private _statistics: TaskStatistics;

  constructor(repository: TaskRepository) {
    this._repository = repository;
    this._sorter = new TaskSorter();
    this._statistics = new TaskStatistics();
  }

  createTask(title: string, description: string, priority: Priority): Task {
    const id = `task-${Date.now()}`;
    const task = new Task(id, title, description, priority);
    this._repository.save(task);
    return task;
  }

  completeTask(taskId: string): void {
    const task = this._repository.findById(taskId);
    if (!task) {
      throw new Error(`タスクが見つかりません: ${taskId}`);
    }
    task.complete();
    this._repository.save(task);
  }

  getTasksSortedByPriority(): Task[] {
    const tasks = this._repository.findAll();
    return this._sorter.sortByPriority(tasks);
  }

  getStatistics() {
    const tasks = this._repository.findAll();
    return this._statistics.getStatistics(tasks);
  }
}

// 使用例
const repository = new InMemoryTaskRepository();
const taskService = new TaskService(repository);

taskService.createTask('買い物', '食料品を買う', Priority.MEDIUM);
taskService.createTask('レポート', '月次レポートを作成', Priority.HIGH);
taskService.createTask('運動', 'ジョギングする', Priority.LOW);

const sortedTasks = taskService.getTasksSortedByPriority();
console.log('優先度順:', sortedTasks.map(t => t.getTitle()));

const stats = taskService.getStatistics();
console.log('統計:', stats);
```

### 練習問題3: 図書館管理システム

**要件**:
- 本の登録・検索ができる
- 本の貸出・返却ができる
- 貸出期限を管理できる
- 延滞料を計算できる
- 貸出履歴を取得できる

**ヒント**:
- `Book`クラス: 本の情報
- `Member`クラス: 会員情報
- `Loan`クラス: 貸出情報
- `LoanRepository`インターフェース: 貸出の永続化
- `FineCalculator`クラス: 延滞料計算

**解答例**:

```typescript
// 本クラス
class Book {
  private _isbn: string;
  private _title: string;
  private _author: string;
  private _isAvailable: boolean;

  constructor(isbn: string, title: string, author: string) {
    this._isbn = isbn;
    this._title = title;
    this._author = author;
    this._isAvailable = true;
  }

  getIsbn(): string {
    return this._isbn;
  }

  getTitle(): string {
    return this._title;
  }

  getAuthor(): string {
    return this._author;
  }

  isAvailable(): boolean {
    return this._isAvailable;
  }

  borrow(): void {
    if (!this._isAvailable) {
      throw new Error('この本は既に貸出中です');
    }
    this._isAvailable = false;
  }

  return(): void {
    this._isAvailable = true;
  }
}

// 会員クラス
class Member {
  private _id: string;
  private _name: string;
  private _email: string;

  constructor(id: string, name: string, email: string) {
    this._id = id;
    this._name = name;
    this._email = email;
  }

  getId(): string {
    return this._id;
  }

  getName(): string {
    return this._name;
  }

  getEmail(): string {
    return this._email;
  }
}

// 貸出クラス
class Loan {
  private _id: string;
  private _book: Book;
  private _member: Member;
  private _borrowedDate: Date;
  private _dueDate: Date;
  private _returnedDate?: Date;

  constructor(id: string, book: Book, member: Member, loanDays: number) {
    this._id = id;
    this._book = book;
    this._member = member;
    this._borrowedDate = new Date();
    this._dueDate = new Date();
    this._dueDate.setDate(this._dueDate.getDate() + loanDays);
  }

  getId(): string {
    return this._id;
  }

  getBook(): Book {
    return this._book;
  }

  getMember(): Member {
    return this._member;
  }

  getBorrowedDate(): Date {
    return this._borrowedDate;
  }

  getDueDate(): Date {
    return this._dueDate;
  }

  isReturned(): boolean {
    return this._returnedDate !== undefined;
  }

  return(): void {
    this._returnedDate = new Date();
    this._book.return();
  }

  isOverdue(): boolean {
    if (this.isReturned()) return false;
    return new Date() > this._dueDate;
  }

  getDaysOverdue(): number {
    if (!this.isOverdue()) return 0;
    const now = new Date();
    const diff = now.getTime() - this._dueDate.getTime();
    return Math.ceil(diff / (1000 * 60 * 60 * 24));
  }
}

// 貸出リポジトリインターフェース
interface LoanRepository {
  save(loan: Loan): void;
  findById(id: string): Loan | null;
  findByMemberId(memberId: string): Loan[];
  findByBookIsbn(isbn: string): Loan[];
  findAll(): Loan[];
}

// メモリ実装
class InMemoryLoanRepository implements LoanRepository {
  private _loans: Loan[] = [];

  save(loan: Loan): void {
    const existing = this._loans.find(l => l.getId() === loan.getId());
    if (existing) {
      const index = this._loans.indexOf(existing);
      this._loans[index] = loan;
    } else {
      this._loans.push(loan);
    }
  }

  findById(id: string): Loan | null {
    return this._loans.find(l => l.getId() === id) || null;
  }

  findByMemberId(memberId: string): Loan[] {
    return this._loans.filter(l => l.getMember().getId() === memberId);
  }

  findByBookIsbn(isbn: string): Loan[] {
    return this._loans.filter(l => l.getBook().getIsbn() === isbn);
  }

  findAll(): Loan[] {
    return [...this._loans];
  }
}

// 延滞料計算クラス
class FineCalculator {
  private _dailyFine: number;

  constructor(dailyFine: number) {
    this._dailyFine = dailyFine;
  }

  calculate(loan: Loan): number {
    if (!loan.isOverdue()) return 0;
    return loan.getDaysOverdue() * this._dailyFine;
  }
}

// 図書館サービス
class LibraryService {
  private _books: Book[] = [];
  private _members: Member[] = [];
  private _loanRepository: LoanRepository;
  private _fineCalculator: FineCalculator;

  constructor(loanRepository: LoanRepository, fineCalculator: FineCalculator) {
    this._loanRepository = loanRepository;
    this._fineCalculator = fineCalculator;
  }

  registerBook(isbn: string, title: string, author: string): Book {
    const book = new Book(isbn, title, author);
    this._books.push(book);
    return book;
  }

  registerMember(id: string, name: string, email: string): Member {
    const member = new Member(id, name, email);
    this._members.push(member);
    return member;
  }

  borrowBook(bookIsbn: string, memberId: string, loanDays: number = 14): Loan {
    const book = this._books.find(b => b.getIsbn() === bookIsbn);
    if (!book) {
      throw new Error(`本が見つかりません: ${bookIsbn}`);
    }

    const member = this._members.find(m => m.getId() === memberId);
    if (!member) {
      throw new Error(`会員が見つかりません: ${memberId}`);
    }

    if (!book.isAvailable()) {
      throw new Error('この本は既に貸出中です');
    }

    const loanId = `loan-${Date.now()}`;
    const loan = new Loan(loanId, book, member, loanDays);
    book.borrow();
    this._loanRepository.save(loan);

    return loan;
  }

  returnBook(loanId: string): void {
    const loan = this._loanRepository.findById(loanId);
    if (!loan) {
      throw new Error(`貸出記録が見つかりません: ${loanId}`);
    }

    if (loan.isReturned()) {
      throw new Error('この本は既に返却されています');
    }

    loan.return();
    this._loanRepository.save(loan);
  }

  getMemberLoans(memberId: string): Loan[] {
    return this._loanRepository.findByMemberId(memberId);
  }

  calculateFine(loanId: string): number {
    const loan = this._loanRepository.findById(loanId);
    if (!loan) {
      throw new Error(`貸出記録が見つかりません: ${loanId}`);
    }
    return this._fineCalculator.calculate(loan);
  }
}

// 使用例
const loanRepo = new InMemoryLoanRepository();
const fineCalculator = new FineCalculator(100); // 1日100円
const library = new LibraryService(loanRepo, fineCalculator);

const book = library.registerBook('978-1234567890', 'クリーンコード', 'Robert C. Martin');
const member = library.registerMember('M001', '山田太郎', 'yamada@example.com');

const loan = library.borrowBook(book.getIsbn(), member.getId(), 14);
console.log('貸出完了:', loan.getId());

const memberLoans = library.getMemberLoans(member.getId());
console.log('会員の貸出:', memberLoans.length);
```

## まとめ

### クラスの粒度の判断基準

1. **単一責任の原則**: 1つのクラスは1つの理由でしか変更されない
2. **適切なサイズ**: メソッド数は10個以下を目安に
3. **テスト容易性**: テストが書きやすい設計か
4. **変更の影響範囲**: 変更の影響が限定的か

### クラス間の呼び出しの注意点

1. **循環依存を避ける**: 一方向の依存関係を保つ
2. **インターフェースに依存**: 具体的な実装ではなく抽象に依存
3. **過度なネストを避ける**: 中間オブジェクトやファサードを活用
4. **エラーハンドリング**: nullチェックと適切な例外処理
5. **null安全**: オプショナルチェーンやガード句を活用

### 実践のポイント

- 小さく始めて、必要に応じて分割する
- インターフェースを積極的に使う
- テストを書きながら設計を改善する
- コードレビューで粒度を確認する

