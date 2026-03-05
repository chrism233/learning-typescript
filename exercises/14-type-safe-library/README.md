# Exercise 14: Type-Safe Library

## Learning Objectives
- Publish a properly typed npm package
- Design a strict public API surface
- Write JSDoc documentation for TypeScript

## Tasks

### Task 1: Project Setup
```bash
mkdir ts-result-lib && cd ts-result-lib
npm init -y
npm install -D typescript vitest @vitest/coverage-v8 tsup
```

```json
// package.json
{
  "name": "@yourscope/result",
  "version": "1.0.0",
  "type": "module",
  "main": "./dist/index.cjs",
  "module": "./dist/index.js",
  "types": "./dist/index.d.ts",
  "exports": {
    ".": {
      "import": { "types": "./dist/index.d.ts", "default": "./dist/index.js" },
      "require": { "types": "./dist/index.d.cts", "default": "./dist/index.cjs" }
    }
  },
  "files": ["dist"],
  "scripts": {
    "build": "tsup src/index.ts --format cjs,esm --dts",
    "test": "vitest run",
    "prepublishOnly": "npm run build"
  }
}
```

### Task 2: Core Library Code
```typescript
// src/result.ts

/** Represents a successful computation */
export interface Ok<T> {
  readonly ok: true;
  readonly value: T;
}

/** Represents a failed computation */
export interface Err<E> {
  readonly ok: false;
  readonly error: E;
}

/** A discriminated union representing success or failure */
export type Result<T, E = Error> = Ok<T> | Err<E>;

/** Create a success result */
export function ok<T>(value: T): Ok<T> {
  return { ok: true, value };
}

/** Create a failure result */
export function err<E>(error: E): Err<E> {
  return { ok: false, error };
}

/** Check if result is Ok */
export function isOk<T, E>(result: Result<T, E>): result is Ok<T> {
  return result.ok;
}

/** Check if result is Err */
export function isErr<T, E>(result: Result<T, E>): result is Err<E> {
  return !result.ok;
}

/** Map the success value */
export function map<T, U, E>(result: Result<T, E>, fn: (value: T) => U): Result<U, E> {
  return result.ok ? ok(fn(result.value)) : result;
}

/** Map the error value */
export function mapErr<T, E, F>(result: Result<T, E>, fn: (error: E) => F): Result<T, F> {
  return result.ok ? result : err(fn(result.error));
}

/** Chain results (flatMap) */
export function flatMap<T, U, E>(
  result: Result<T, E>,
  fn: (value: T) => Result<U, E>,
): Result<U, E> {
  return result.ok ? fn(result.value) : result;
}

/** Unwrap or throw */
export function unwrap<T, E>(result: Result<T, E>): T {
  if (result.ok) return result.value;
  throw result.error instanceof Error
    ? result.error
    : new Error(String(result.error));
}

/** Unwrap with default */
export function unwrapOr<T, E>(result: Result<T, E>, defaultValue: T): T {
  return result.ok ? result.value : defaultValue;
}
```

### Task 3: Barrel Exports
```typescript
// src/index.ts — strict public API
export type { Result, Ok, Err } from './result.js';
export { ok, err, isOk, isErr, map, mapErr, flatMap, unwrap, unwrapOr } from './result.js';
```

### Task 4: Comprehensive Tests
```typescript
// src/result.test.ts
import { describe, it, expect, expectTypeOf } from 'vitest';
import { ok, err, map, flatMap, unwrap, unwrapOr, isOk, isErr } from './result.js';
import type { Result } from './result.js';

describe('Result', () => {
  describe('ok', () => {
    it('creates success result', () => {
      const result = ok(42);
      expect(result).toEqual({ ok: true, value: 42 });
    });

    it('type narrows with isOk', () => {
      const result: Result<number, string> = ok(42);
      if (isOk(result)) {
        expectTypeOf(result.value).toBeNumber();
      }
    });
  });

  describe('map', () => {
    it('transforms Ok value', () => {
      expect(map(ok(2), x => x * 3)).toEqual(ok(6));
    });

    it('passes through Err', () => {
      expect(map(err('fail'), x => x)).toEqual(err('fail'));
    });
  });

  describe('flatMap', () => {
    it('chains successful results', () => {
      const divide = (a: number, b: number): Result<number, string> =>
        b === 0 ? err('Division by zero') : ok(a / b);

      const result = flatMap(ok(10), x => divide(x, 2));
      expect(result).toEqual(ok(5));
    });
  });

  describe('unwrap', () => {
    it('returns value for Ok', () => {
      expect(unwrap(ok(42))).toBe(42);
    });

    it('throws for Err', () => {
      expect(() => unwrap(err('fail'))).toThrow();
    });
  });

  describe('unwrapOr', () => {
    it('returns value for Ok', () => {
      expect(unwrapOr(ok(42), 0)).toBe(42);
    });

    it('returns default for Err', () => {
      expect(unwrapOr(err('fail'), 0)).toBe(0);
    });
  });
});
```

### Task 5: Documentation
```typescript
// Use JSDoc for hover documentation
/**
 * Wraps a function that may throw into one that returns a Result.
 *
 * @example
 * ```ts
 * const safeParseJSON = tryCatch((s: string) => JSON.parse(s));
 * const result = safeParseJSON('{"key": "value"}');
 * // Result<unknown, Error>
 * ```
 */
export function tryCatch<T, A extends unknown[]>(
  fn: (...args: A) => T,
): (...args: A) => Result<T, Error> {
  return (...args) => {
    try {
      return ok(fn(...args));
    } catch (e) {
      return err(e instanceof Error ? e : new Error(String(e)));
    }
  };
}
```

## Key Concepts
- `exports` field in package.json supports both ESM and CJS consumers
- `tsup` builds DTS, ESM, and CJS in one command
- Barrel exports (`index.ts`) control the public API surface
- Type tests ensure your library types work as expected
- JSDoc enriches IDE hover documentation for consumers

## Success Criteria
- [ ] Package builds to ESM + CJS with `.d.ts` files
- [ ] Barrel exports exposing clean public API
- [ ] 100% test coverage on core functions
- [ ] Type tests verifying inference and narrowing
- [ ] JSDoc on all exported functions
- [ ] README with usage examples
