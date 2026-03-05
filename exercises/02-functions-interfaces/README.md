# Exercise 02: Functions & Interfaces

## Learning Objectives
- Type function parameters, return types, and overloads
- Understand interface vs type alias trade-offs
- Use optional, readonly, and index signatures

## Tasks

### Task 1: Function Types
```typescript
// Basic function typing
function add(a: number, b: number): number {
  return a + b;
}

// Arrow function with type
const multiply: (a: number, b: number) => number = (a, b) => a * b;

// Optional and default parameters
function greet(name: string, greeting: string = 'Hello'): string {
  return `${greeting}, ${name}!`;
}

// Rest parameters
function sum(...numbers: number[]): number {
  return numbers.reduce((total, n) => total + n, 0);
}
```

### Task 2: Function Overloads
```typescript
// Overloads for different return types based on input
function parse(input: string): string[];
function parse(input: string, asNumber: true): number[];
function parse(input: string, asNumber?: boolean): string[] | number[] {
  const parts = input.split(',');
  return asNumber ? parts.map(Number) : parts;
}

const strings = parse('a,b,c');       // string[]
const numbers = parse('1,2,3', true); // number[]
```

### Task 3: Interfaces
```typescript
interface Product {
  readonly id: string;
  name: string;
  price: number;
  description?: string;          // optional
  readonly createdAt: Date;
}

// Extending interfaces
interface DigitalProduct extends Product {
  downloadUrl: string;
  fileSizeBytes: number;
}

// Index signatures
interface Dictionary {
  [key: string]: string;
}

// Callable interface
interface Formatter {
  (value: number): string;
  locale: string;
}
```

### Task 4: Interface vs Type
```typescript
// Interfaces — extendable, declaration merging
interface Animal {
  name: string;
}
interface Animal {
  age: number;  // merges with above
}

// Types — unions, intersections, mapped types
type Result = Success | Failure;
type Nullable<T> = T | null;
```

### Task 5: Build a Typed API Client
Create a type-safe HTTP client wrapper:
```typescript
interface ApiResponse<T> {
  data: T;
  status: number;
  message: string;
}

interface ApiClient {
  get<T>(url: string): Promise<ApiResponse<T>>;
  post<T>(url: string, body: unknown): Promise<ApiResponse<T>>;
  put<T>(url: string, body: unknown): Promise<ApiResponse<T>>;
  delete(url: string): Promise<ApiResponse<void>>;
}
```

## Key Concepts
- Function overloads give callers precise return types
- `interface` supports declaration merging; `type` does not
- Use `readonly` for immutable properties, `?` for optional
- Prefer `interface` for object shapes, `type` for unions/intersections

## Success Criteria
- [ ] 5+ functions with explicit parameter and return types
- [ ] At least 1 function overload with distinct return types
- [ ] Interfaces with optional, readonly, and index signatures
- [ ] A typed API client interface with generics
- [ ] No `any` types anywhere
