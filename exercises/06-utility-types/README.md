# Exercise 06: Utility Types

## Learning Objectives
- Master TypeScript's built-in utility types
- Compose utility types for real-world patterns
- Build custom utility types

## Tasks

### Task 1: Object Utility Types
```typescript
interface User {
  id: string;
  name: string;
  email: string;
  role: 'admin' | 'user';
  createdAt: Date;
}

// Partial — all properties optional
type UpdateUserDto = Partial<User>;

// Required — all properties required
type RequiredUser = Required<User>;

// Pick — select specific properties
type UserPreview = Pick<User, 'id' | 'name'>;

// Omit — exclude specific properties
type CreateUserDto = Omit<User, 'id' | 'createdAt'>;

// Record — typed key-value map
type RolePermissions = Record<User['role'], string[]>;

const permissions: RolePermissions = {
  admin: ['read', 'write', 'delete'],
  user: ['read'],
};
```

### Task 2: Function Utility Types
```typescript
function createUser(name: string, email: string, role: 'admin' | 'user'): User {
  return { id: crypto.randomUUID(), name, email, role, createdAt: new Date() };
}

// ReturnType — extract return type from function
type CreatedUser = ReturnType<typeof createUser>;  // User

// Parameters — extract parameter types as tuple
type CreateUserParams = Parameters<typeof createUser>;
// [name: string, email: string, role: 'admin' | 'user']

// Awaited — unwrap Promise type
async function fetchUser(id: string): Promise<User> { /* ... */ }
type FetchedUser = Awaited<ReturnType<typeof fetchUser>>;  // User
```

### Task 3: String Utility Types
```typescript
type EventName = 'userCreated' | 'orderPlaced' | 'paymentFailed';

type UpperEvents = Uppercase<EventName>;
// 'USERCREATED' | 'ORDERPLACED' | 'PAYMENTFAILED'

type KebabCase = 'user-created' | 'order-placed';
type PrefixedEvents = `on:${KebabCase}`;
// 'on:user-created' | 'on:order-placed'
```

### Task 4: Composing Utility Types
```typescript
// Real-world patterns
type Immutable<T> = {
  readonly [K in keyof T]: T[K] extends object ? Immutable<T[K]> : T[K];
};

// API response wrapper
type ApiResponse<T> = {
  data: T;
  meta: {
    timestamp: string;
    requestId: string;
  };
};

// Paginated list
type Paginated<T> = {
  items: T[];
  total: number;
  page: number;
  pageSize: number;
  hasNext: boolean;
};

// Combine them
type UserListResponse = ApiResponse<Paginated<UserPreview>>;
```

### Task 5: Build a Form Types System
```typescript
// Derive form field types from a domain model
type FormField<T> = {
  value: T;
  error: string | null;
  touched: boolean;
  dirty: boolean;
};

type FormState<T> = {
  [K in keyof T]: FormField<T[K]>;
};

type FormValues<T> = {
  [K in keyof T]: T[K] extends FormField<infer V> ? V : never;
};

// Usage
interface RegistrationForm {
  name: string;
  email: string;
  age: number;
  acceptTerms: boolean;
}

type RegFormState = FormState<RegistrationForm>;
// { name: FormField<string>; email: FormField<string>; ... }
```

## Key Concepts
- Utility types transform existing types without duplication
- `Partial`, `Pick`, `Omit`, `Record` are the most commonly used
- `ReturnType` and `Parameters` extract types from functions
- Compose utility types for real-world API/form patterns

## Success Criteria
- [ ] All 10+ built-in utility types demonstrated with examples
- [ ] Composed utility types for API response and pagination
- [ ] Custom `Immutable<T>` recursive utility type
- [ ] Form types system derived from domain model
- [ ] Practical usage in at least 3 real-world patterns
