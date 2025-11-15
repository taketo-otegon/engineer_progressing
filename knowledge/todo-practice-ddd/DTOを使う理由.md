ドメイン駆動設計で使う DTO について、初心者の方にもわかりやすく説明しますね！

## DTO（Data Transfer Object）とは？

**DTO = データを運ぶための入れ物**

DTO は「Data Transfer Object」の略で、**レイヤー間やシステム間でデータを受け渡すための専用のオブジェクト**です。

## なぜ DTO が必要なのか？

### 問題：ドメインモデルをそのまま外部に返すと...

このコードで DTO を使わない場合を考えてみましょう：

```typescript
// ❌ DTOなしの場合
async execute(command: CreateTodoCommand): Promise<TodoItem> {
  const todo = TodoItem.create({ ... });
  await this.repo.save(todo);
  return todo; // ドメインモデルをそのまま返す
}
```

これには**3 つの大きな問題**があります：

### 問題 1: 内部構造が外部に漏れる 🔓

```11:17:todolist-practice-01/src/domain/todo.ts
export class TodoTitle {
  constructor(readonly value: string) {
    const normalized = value.trim();
    if (normalized.length === 0) throw new Error("Title must not be blank");
    if (normalized.length > 100) throw new Error("Title is too long");
  }
}
```

ドメインモデルには：

- プライベートフィールド（`_title`, `_status`）
- ビジネスロジック（`complete()`, `rename()`）
- バリデーション

これらを**外部（API、UI など）に公開したくない**のです。

### 問題 2: JSON 化できない 📦

```typescript
// ドメインモデルをJSONにすると...
const todo = TodoItem.create({ ... });
console.log(JSON.stringify(todo));
// 結果: {"_title": {...}, "_status": "todo", ...}
// ↑ 変な形になる！メソッドは消える！
```

### 問題 3: 外部の都合に左右される 🎭

API で `createdAt` を `"created_at"` という名前にしたい場合、ドメインモデルを変更しなければならなくなります。これは**ドメインの純粋性を損なう**ことになります。

## DTO の役割（具体例で理解）

```3:17:todolist-practice-01/src/application/usecases/TodoDTO.ts
export type TodoDTO = {
  id: string;
  title: string;
  status: TodoStatus;
  createdAt: string;
  finishedAt?: string;
};

export const toTodoDTO = (todo: TodoItem): TodoDTO => ({
  id: todo.id.value,
  title: todo.title,
  status: todo.status,
  createdAt: todo.createdAt.toISOString(),
  finishedAt: todo.finishedAt?.toISOString(),
});
```

### DTO がやっていること：

1. **値オブジェクトを展開**

   - `todo.id` (TodoId オブジェクト) → `todo.id.value` (文字列)
   - `todo._title` (TodoTitle オブジェクト) → `todo.title` (文字列)

2. **Date オブジェクトを文字列に変換**

   - `createdAt: Date` → `createdAt: string` (ISO 形式)
   - JSON 化できる形式に

3. **必要な情報だけを公開**
   - メソッド（`complete()`, `rename()`）は含まれない
   - プライベートフィールドは含まれない
   - **純粋なデータだけ**

## 図解：DTO の流れ

```
┌─────────────────────────────────────────────────────┐
│ 1. ユースケース層                                   │
│                                                     │
│  const todo = TodoItem.create({                    │
│    id: new TodoId("123"),                          │
│    title: new TodoTitle("買い物"),                  │
│    now: new Date()                                  │
│  });                                                │
│                                                     │
│  ↓ ドメインモデル（複雑）                            │
│  TodoItem {                                         │
│    id: TodoId { value: "123" },                    │
│    _title: TodoTitle { value: "買い物" },           │
│    _status: "todo",                                 │
│    createdAt: Date(2025-11-14),                    │
│    complete: [Function],                            │
│    rename: [Function]                               │
│  }                                                  │
│                                                     │
│  ↓ toTodoDTO() で変換                               │
│                                                     │
│  return toTodoDTO(todo);                           │
└─────────────────────────────────────────────────────┘
                    ↓
┌─────────────────────────────────────────────────────┐
│ 2. 外部（API、UI など）                              │
│                                                     │
│  {                                                  │
│    "id": "123",              ← シンプル！            │
│    "title": "買い物",         ← プレーンな文字列     │
│    "status": "todo",                                │
│    "createdAt": "2025-11-14T00:00:00.000Z"         │
│  }                                                  │
│                                                     │
│  ✅ JSON化できる                                     │
│  ✅ メソッドがない（安全）                            │
│  ✅ 必要な情報だけ                                    │
└─────────────────────────────────────────────────────┘
```

## 実践例：API レスポンスとして使う

```typescript
// Express.jsの例
app.post('/api/todos', async (req, res) => {
  const createTodo = new CreateTodoUseCase({ ... });

  // DTOが返ってくる
  const todoDTO = await createTodo.execute({
    title: req.body.title
  });

  // そのままJSONレスポンスにできる！
  res.json(todoDTO);
  // {
  //   "id": "abc-123",
  //   "title": "新しいタスク",
  //   "status": "todo",
  //   "createdAt": "2025-11-14T12:00:00.000Z"
  // }
});
```

## まとめ：DTO の 3 つの重要な役割

1. **🛡️ カプセル化の保護**

   - ドメインモデルの内部構造を隠す
   - ビジネスロジックを外部から守る

2. **📦 データ形式の変換**

   - オブジェクト → プリミティブ型
   - Date → 文字列
   - JSON 化可能な形式に

3. **🔌 レイヤー間の境界**
   - アプリケーション層と外部（UI/API）の間の契約
   - ドメインモデルの変更が外部に影響しない

**簡単に言うと**：DTO は「家の中の複雑な構造（ドメインモデル）」を「外の人が理解しやすい形（シンプルな JSON）」に変換する**翻訳者**のような役割です！
