# Exercise 08: Type Guards & Assertions

## Learning Objectives
- Write user-defined type guards
- Use assertion functions for validation
- Implement branded/nominal types

## Tasks

### Task 1: User-Defined Type Guards
```typescript
interface Cat { meow(): void; whiskers: number }
interface Dog { bark(): void; breed: string }

function isCat(animal: Cat | Dog): animal is Cat {
  return 'meow' in animal;
}

function isDog(animal: Cat | Dog): animal is Dog {
  return 'bark' in animal;
}

// Generic type guard
function isNotNull<T>(value: T | null | undefined): value is T {
  return value != null;
}

const filtered = [1, null, 2, undefined, 3].filter(isNotNull);
// number[] — not (number | null | undefined)[]
```

### Task 2: Assertion Functions
```typescript
// Assert — throws if condition is false
function assert(condition: unknown, message: string): asserts condition {
  if (!condition) throw new Error(message);
}

function assertDefined<T>(value: T | null | undefined, name: string): asserts value is T {
  if (value == null) throw new Error(`${name} must be defined`);
}

// Usage
function processOrder(orderId: string | undefined) {
  assertDefined(orderId, 'orderId');
  // orderId is now string (not string | undefined)
  console.log(orderId.toUpperCase());
}
```

### Task 3: Branded / Nominal Types
```typescript
// Branded types prevent mixing up primitives
type USD = number & { readonly __brand: 'USD' };
type GBP = number & { readonly __brand: 'GBP' };
type EUR = number & { readonly __brand: 'EUR' };

function usd(amount: number): USD { return amount as USD; }
function gbp(amount: number): GBP { return amount as GBP; }

function addUSD(a: USD, b: USD): USD {
  return (a + b) as USD;
}

const price = usd(10);
const tax = usd(2);
const total = addUSD(price, tax);   // ✅
// const mixed = addUSD(price, gbp(5)); // ❌ compile error

// Branded string IDs
type UserId = string & { readonly __brand: 'UserId' };
type OrderId = string & { readonly __brand: 'OrderId' };

function userId(id: string): UserId { return id as UserId; }
function orderId(id: string): OrderId { return id as OrderId; }

function getUser(id: UserId): void { /* ... */ }

// getUser(orderId('abc')); // ❌ compile error — prevents ID mix-ups
```

### Task 4: Runtime Validation with Type Guards
```typescript
// Schema-driven validation
interface CreateOrderRequest {
  userId: string;
  items: Array<{ productId: string; quantity: number }>;
  deliveryAddress: {
    line1: string;
    city: string;
    postcode: string;
  };
}

function isCreateOrderRequest(input: unknown): input is CreateOrderRequest {
  if (typeof input !== 'object' || input === null) return false;
  const obj = input as Record<string, unknown>;

  if (typeof obj.userId !== 'string') return false;
  if (!Array.isArray(obj.items)) return false;
  if (typeof obj.deliveryAddress !== 'object' || obj.deliveryAddress === null) return false;

  for (const item of obj.items) {
    if (typeof item !== 'object' || item === null) return false;
    if (typeof (item as Record<string, unknown>).productId !== 'string') return false;
    if (typeof (item as Record<string, unknown>).quantity !== 'number') return false;
  }

  const addr = obj.deliveryAddress as Record<string, unknown>;
  return typeof addr.line1 === 'string'
    && typeof addr.city === 'string'
    && typeof addr.postcode === 'string';
}
```

### Task 5: Build a Validation Library
```typescript
type Validator<T> = (input: unknown) => input is T;

const isString: Validator<string> = (input): input is string =>
  typeof input === 'string';

const isNumber: Validator<number> = (input): input is number =>
  typeof input === 'number' && !Number.isNaN(input);

function isObject<T extends Record<string, Validator<unknown>>>(
  schema: T,
): Validator<{ [K in keyof T]: T[K] extends Validator<infer V> ? V : never }> {
  return (input): input is any => {
    if (typeof input !== 'object' || input === null) return false;
    return Object.entries(schema).every(([key, validator]) =>
      validator((input as Record<string, unknown>)[key])
    );
  };
}

// Usage
const validateUser = isObject({
  name: isString,
  age: isNumber,
});

const data: unknown = JSON.parse('{"name":"Alice","age":30}');
if (validateUser(data)) {
  console.log(data.name);  // ✅ typed as string
  console.log(data.age);   // ✅ typed as number
}
```

## Key Concepts
- `value is Type` narrows the type in the caller's scope
- `asserts value is Type` narrows via assertion (throws on failure)
- Branded types add phantom properties for nominal typing
- Use type guards at system boundaries (API input, JSON parsing)

## Success Criteria
- [ ] User-defined type guards with `is` syntax
- [ ] Assertion functions with `asserts` syntax
- [ ] Branded types for currencies and IDs
- [ ] Runtime validation for nested API request
- [ ] Composable validation library with type inference
