# Exercise 04: Generics

## Learning Objectives
- Write generic functions, interfaces, and classes
- Apply constraints and default type parameters
- Build reusable data structures with generics

## Tasks

### Task 1: Generic Functions
```typescript
function identity<T>(value: T): T {
  return value;
}

function first<T>(arr: T[]): T | undefined {
  return arr[0];
}

function pair<A, B>(a: A, b: B): [A, B] {
  return [a, b];
}

// Generic with constraint
function getProperty<T, K extends keyof T>(obj: T, key: K): T[K] {
  return obj[key];
}

const user = { name: 'Alice', age: 30 };
const name = getProperty(user, 'name');  // string
const age = getProperty(user, 'age');    // number
// getProperty(user, 'email');           // ❌ compile error
```

### Task 2: Generic Interfaces
```typescript
interface Repository<T> {
  findById(id: string): Promise<T | null>;
  findAll(filter?: Partial<T>): Promise<T[]>;
  create(entity: Omit<T, 'id'>): Promise<T>;
  update(id: string, changes: Partial<T>): Promise<T>;
  delete(id: string): Promise<boolean>;
}

interface User {
  id: string;
  name: string;
  email: string;
}

// Concrete implementation
class InMemoryRepository<T extends { id: string }> implements Repository<T> {
  private items: Map<string, T> = new Map();

  async findById(id: string): Promise<T | null> {
    return this.items.get(id) ?? null;
  }

  async findAll(filter?: Partial<T>): Promise<T[]> {
    const all = [...this.items.values()];
    if (!filter) return all;
    return all.filter(item =>
      Object.entries(filter).every(([k, v]) => item[k as keyof T] === v)
    );
  }

  async create(entity: Omit<T, 'id'>): Promise<T> {
    const id = crypto.randomUUID();
    const item = { ...entity, id } as T;
    this.items.set(id, item);
    return item;
  }

  async update(id: string, changes: Partial<T>): Promise<T> {
    const existing = this.items.get(id);
    if (!existing) throw new Error(`Not found: ${id}`);
    const updated = { ...existing, ...changes };
    this.items.set(id, updated);
    return updated;
  }

  async delete(id: string): Promise<boolean> {
    return this.items.delete(id);
  }
}
```

### Task 3: Generic Constraints
```typescript
// Constraint: T must have a length property
function longest<T extends { length: number }>(a: T, b: T): T {
  return a.length >= b.length ? a : b;
}

longest('hello', 'hi');       // works: string has length
longest([1, 2], [1, 2, 3]);  // works: array has length

// Constraint with keyof
function pick<T, K extends keyof T>(obj: T, keys: K[]): Pick<T, K> {
  const result = {} as Pick<T, K>;
  for (const key of keys) {
    result[key] = obj[key];
  }
  return result;
}
```

### Task 4: Default Type Parameters
```typescript
interface PaginatedResponse<T, M = Record<string, never>> {
  data: T[];
  total: number;
  page: number;
  pageSize: number;
  meta: M;
}

// Without metadata
type UserPage = PaginatedResponse<User>;

// With metadata
type SearchResults = PaginatedResponse<User, { query: string; took: number }>;
```

### Task 5: Build a Type-Safe Event Emitter
```typescript
type EventMap = Record<string, unknown>;

class TypedEmitter<Events extends EventMap> {
  private listeners = new Map<keyof Events, Set<Function>>();

  on<K extends keyof Events>(event: K, handler: (data: Events[K]) => void): void {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set());
    }
    this.listeners.get(event)!.add(handler);
  }

  emit<K extends keyof Events>(event: K, data: Events[K]): void {
    this.listeners.get(event)?.forEach(fn => fn(data));
  }
}

// Usage
interface AppEvents {
  'user:login': { userId: string; timestamp: Date };
  'user:logout': { userId: string };
  'order:created': { orderId: string; total: number };
}

const emitter = new TypedEmitter<AppEvents>();
emitter.on('user:login', (data) => {
  console.log(data.userId);   // ✅ typed
});
```

## Key Concepts
- Generics make code reusable without sacrificing type safety
- `extends` constrains what types are accepted
- `keyof T` gets union of T's property names
- Default type parameters reduce boilerplate for common cases

## Success Criteria
- [ ] Generic functions with 1 and 2+ type parameters
- [ ] Generic interface with CRUD operations
- [ ] Constraint using `extends` and `keyof`
- [ ] Default type parameters
- [ ] Type-safe event emitter with full IntelliSense
