# Exercise 07: Mapped & Conditional Types

## Learning Objectives
- Build custom mapped types
- Use conditional types with `infer`
- Create template literal types

## Tasks

### Task 1: Mapped Types
```typescript
// Make all properties optional
type MyPartial<T> = {
  [K in keyof T]?: T[K];
};

// Make all properties readonly
type MyReadonly<T> = {
  readonly [K in keyof T]: T[K];
};

// Remove readonly
type Mutable<T> = {
  -readonly [K in keyof T]: T[K];
};

// Make all properties required
type MyRequired<T> = {
  [K in keyof T]-?: T[K];
};

// Remap keys with `as`
type Getters<T> = {
  [K in keyof T as `get${Capitalize<string & K>}`]: () => T[K];
};

interface Config {
  host: string;
  port: number;
}

type ConfigGetters = Getters<Config>;
// { getHost: () => string; getPort: () => number }
```

### Task 2: Conditional Types
```typescript
// Basic conditional
type IsString<T> = T extends string ? true : false;

type A = IsString<'hello'>;  // true
type B = IsString<42>;       // false

// Extract array element type
type ElementOf<T> = T extends (infer E)[] ? E : never;

type NumElement = ElementOf<number[]>;  // number
type StrElement = ElementOf<string[]>;  // string

// Extract Promise value
type Unwrap<T> = T extends Promise<infer U> ? Unwrap<U> : T;

type Deep = Unwrap<Promise<Promise<string>>>;  // string

// Distributive conditional types
type ToArray<T> = T extends unknown ? T[] : never;

type Result = ToArray<string | number>;  // string[] | number[]
```

### Task 3: Template Literal Types
```typescript
type HTTPMethod = 'GET' | 'POST' | 'PUT' | 'DELETE';
type APIVersion = 'v1' | 'v2';
type Resource = 'users' | 'orders' | 'products';

// Generate all possible endpoints
type Endpoint = `/${APIVersion}/${Resource}`;
// '/v1/users' | '/v1/orders' | '/v1/products' | '/v2/users' | ...

// Event handler pattern
type DOMEvent = 'click' | 'focus' | 'blur' | 'submit';
type EventHandler = `on${Capitalize<DOMEvent>}`;
// 'onClick' | 'onFocus' | 'onBlur' | 'onSubmit'
```

### Task 4: Advanced infer Patterns
```typescript
// Extract function return type
type MyReturnType<T> = T extends (...args: unknown[]) => infer R ? R : never;

// Extract first argument
type FirstArg<T> = T extends (first: infer F, ...rest: unknown[]) => unknown ? F : never;

// Extract object value types
type ValueOf<T> = T[keyof T];

// Deep partial
type DeepPartial<T> = T extends object
  ? { [K in keyof T]?: DeepPartial<T[K]> }
  : T;

// Path types for nested objects
type Path<T, K extends keyof T = keyof T> = K extends string
  ? T[K] extends object
    ? K | `${K}.${Path<T[K]>}`
    : K
  : never;

interface Settings {
  theme: { mode: 'light' | 'dark'; fontSize: number };
  notifications: { email: boolean; push: boolean };
}

type SettingsPath = Path<Settings>;
// 'theme' | 'theme.mode' | 'theme.fontSize' | 'notifications' | ...
```

### Task 5: Build a Type-Safe Query Builder
```typescript
interface Schema {
  users: { id: string; name: string; age: number; active: boolean };
  orders: { id: string; userId: string; total: number; status: string };
}

type WhereClause<T> = {
  [K in keyof T]?: T[K] | { $gt?: T[K]; $lt?: T[K]; $in?: T[K][] };
};

type SelectFields<T> = (keyof T)[];

type QueryResult<T, S extends (keyof T)[]> =
  S extends [] ? T : Pick<T, S[number]>;

// Usage
type UserWhere = WhereClause<Schema['users']>;
// { id?: string | { $in: string[] }; age?: number | { $gt: number; $lt: number }; ... }
```

## Key Concepts
- Mapped types iterate over keys: `[K in keyof T]`
- Key remapping with `as` transforms property names
- Conditional types branch on type relationships: `T extends U ? X : Y`
- `infer` extracts types within conditional type branches
- Template literal types generate string literal union combinations

## Success Criteria
- [ ] Custom mapped types (Partial, Readonly, Mutable, key remapping)
- [ ] Conditional types with `infer` for extraction
- [ ] Template literal types for API endpoints
- [ ] DeepPartial recursive mapped type
- [ ] Type-safe query builder with schema-driven types
