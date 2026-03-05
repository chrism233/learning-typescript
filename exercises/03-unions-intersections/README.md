# Exercise 03: Union & Intersection Types

## Learning Objectives
- Build discriminated unions for type-safe state handling
- Use literal types and type narrowing
- Apply exhaustive checks with `never`

## Tasks

### Task 1: Discriminated Unions
```typescript
// Shape calculator with discriminated union
type Shape =
  | { kind: 'circle'; radius: number }
  | { kind: 'rectangle'; width: number; height: number }
  | { kind: 'triangle'; base: number; height: number };

function area(shape: Shape): number {
  switch (shape.kind) {
    case 'circle':
      return Math.PI * shape.radius ** 2;
    case 'rectangle':
      return shape.width * shape.height;
    case 'triangle':
      return (shape.base * shape.height) / 2;
    default:
      // Exhaustive check — compile error if a case is missing
      const _exhaustive: never = shape;
      return _exhaustive;
  }
}
```

### Task 2: Type Narrowing
```typescript
function process(value: string | number | boolean): string {
  if (typeof value === 'string') {
    return value.toUpperCase();    // narrowed to string
  }
  if (typeof value === 'number') {
    return value.toFixed(2);       // narrowed to number
  }
  return value ? 'true' : 'false'; // narrowed to boolean
}

// Narrowing with `in`
type Fish = { swim: () => void };
type Bird = { fly: () => void };

function move(animal: Fish | Bird) {
  if ('swim' in animal) {
    animal.swim();
  } else {
    animal.fly();
  }
}
```

### Task 3: Intersection Types
```typescript
type Timestamped = {
  createdAt: Date;
  updatedAt: Date;
};

type SoftDeletable = {
  deletedAt: Date | null;
  isDeleted: boolean;
};

type Auditable = Timestamped & SoftDeletable;

// Combine with domain types
type AuditableUser = User & Auditable;
```

### Task 4: Build a Result Type
```typescript
// Rust-inspired Result type for error handling
type Result<T, E = Error> =
  | { ok: true; value: T }
  | { ok: false; error: E };

function ok<T>(value: T): Result<T, never> {
  return { ok: true, value };
}

function err<E>(error: E): Result<never, E> {
  return { ok: false, error };
}

function divide(a: number, b: number): Result<number, string> {
  if (b === 0) return err('Division by zero');
  return ok(a / b);
}

// Usage with narrowing
const result = divide(10, 3);
if (result.ok) {
  console.log(result.value);  // number
} else {
  console.error(result.error); // string
}
```

### Task 5: API State Machine
Build a type-safe request state:
```typescript
type RequestState<T> =
  | { status: 'idle' }
  | { status: 'loading' }
  | { status: 'success'; data: T }
  | { status: 'error'; error: string; retryCount: number };

function renderState<T>(state: RequestState<T>): string {
  switch (state.status) {
    case 'idle':    return 'Ready';
    case 'loading': return 'Loading...';
    case 'success': return `Data: ${JSON.stringify(state.data)}`;
    case 'error':   return `Error: ${state.error} (retries: ${state.retryCount})`;
  }
}
```

## Key Concepts
- Discriminated unions use a common `kind`/`type`/`status` field as discriminant
- `never` in default case catches missing switch branches at compile time
- `typeof`, `in`, and `instanceof` trigger type narrowing
- Intersection types (`&`) combine shapes; union types (`|`) allow alternatives

## Success Criteria
- [ ] 2+ discriminated unions with exhaustive switch handling
- [ ] Type narrowing with typeof, in, and instanceof
- [ ] Intersection types combining 3+ shapes
- [ ] Result type with ok/err usage pattern
- [ ] RequestState type with 4 states and exhaustive rendering
