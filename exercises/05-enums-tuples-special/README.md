# Exercise 05: Enums, Tuples & Special Types

## Learning Objectives
- Use enums, const enums, and their alternatives
- Type tuples and variadic tuple types
- Master `never`, `unknown`, and type assertions

## Tasks

### Task 1: Enums
```typescript
// Numeric enum
enum Direction {
  Up,      // 0
  Down,    // 1
  Left,    // 2
  Right,   // 3
}

// String enum (preferred in most cases)
enum HttpStatus {
  OK = 200,
  Created = 201,
  BadRequest = 400,
  Unauthorized = 401,
  NotFound = 404,
  InternalServerError = 500,
}

// Const enum — inlined at compile time, no runtime object
const enum Colour {
  Red = 'RED',
  Green = 'GREEN',
  Blue = 'BLUE',
}

// Alternative: union of literals (often preferred over enums)
type LogLevel = 'debug' | 'info' | 'warn' | 'error';

// Use satisfies for exhaustive objects
const LOG_LEVELS = {
  debug: 0,
  info: 1,
  warn: 2,
  error: 3,
} as const satisfies Record<LogLevel, number>;
```

### Task 2: Tuples
```typescript
// Basic tuple
const point: [number, number] = [10, 20];

// Named tuple elements (TS 4.0+)
type Range = [start: number, end: number];

// Optional tuple elements
type HttpResponse = [status: number, body: string, headers?: Record<string, string>];

// Rest elements in tuples
type StringThenNumbers = [string, ...number[]];
const data: StringThenNumbers = ['scores', 95, 87, 92];

// Readonly tuples
const config: readonly [string, number] = ['localhost', 8080];
// config[0] = 'other'; // ❌ compile error
```

### Task 3: Never Type
```typescript
// Function that never returns
function throwError(message: string): never {
  throw new Error(message);
}

// Infinite loop
function forever(): never {
  while (true) {}
}

// Exhaustive checking utility
function assertNever(value: never): never {
  throw new Error(`Unexpected value: ${value}`);
}

type Action =
  | { type: 'INCREMENT' }
  | { type: 'DECREMENT' }
  | { type: 'RESET' };

function reducer(state: number, action: Action): number {
  switch (action.type) {
    case 'INCREMENT': return state + 1;
    case 'DECREMENT': return state - 1;
    case 'RESET':     return 0;
    default:          return assertNever(action);
  }
}
```

### Task 4: Unknown vs Any
```typescript
// unknown — type-safe alternative to any
function processInput(input: unknown): string {
  // Must narrow before use
  if (typeof input === 'string') return input.toUpperCase();
  if (typeof input === 'number') return input.toFixed(2);
  if (input instanceof Date) return input.toISOString();
  return String(input);
}

// Parsing external data safely
function parseJSON(text: string): unknown {
  return JSON.parse(text);
}

// Type assertion (use sparingly)
const data = parseJSON('{"name":"Alice"}') as { name: string };

// Better: validate at runtime
function isUser(value: unknown): value is User {
  return (
    typeof value === 'object' &&
    value !== null &&
    'name' in value &&
    typeof (value as { name: unknown }).name === 'string'
  );
}
```

### Task 5: Build a Type-Safe Command Dispatcher
```typescript
type Commands = {
  'user:create': [name: string, email: string];
  'user:delete': [id: string];
  'order:place':  [items: string[], total: number];
  'system:ping':  [];
};

class Dispatcher {
  private handlers = new Map<string, Function>();

  register<K extends keyof Commands>(
    command: K,
    handler: (...args: Commands[K]) => void,
  ): void {
    this.handlers.set(command, handler);
  }

  dispatch<K extends keyof Commands>(command: K, ...args: Commands[K]): void {
    const handler = this.handlers.get(command);
    if (!handler) throw new Error(`No handler for ${String(command)}`);
    handler(...args);
  }
}
```

## Key Concepts
- Prefer string union types over numeric enums
- `const enum` inlines values at compile time (no runtime overhead)
- `unknown` is the safe alternative to `any` — forces narrowing
- `never` represents impossible values — use for exhaustive checks
- Tuples are fixed-length, ordered arrays with typed positions

## Success Criteria
- [ ] String enum and const enum with usage examples
- [ ] Union literal type as enum alternative
- [ ] Named tuples and rest element tuples
- [ ] `never` used for exhaustive switch/assertNever
- [ ] `unknown` with proper narrowing (no `any` usage)
- [ ] Type-safe command dispatcher with tuple args
