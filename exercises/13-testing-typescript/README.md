# Exercise 13: Testing TypeScript

## Learning Objectives
- Test TypeScript code with Vitest
- Type-test with expect-type
- Mock dependencies type-safely

## Tasks

### Task 1: Vitest Setup
```bash
npm install -D vitest @vitest/coverage-v8
```

```typescript
// vitest.config.ts
import { defineConfig } from 'vitest/config';

export default defineConfig({
  test: {
    globals: true,
    coverage: {
      provider: 'v8',
      reporter: ['text', 'html'],
      exclude: ['**/*.d.ts', '**/*.test.ts'],
    },
  },
});
```

### Task 2: Unit Tests
```typescript
// src/utils.ts
export function formatGBP(pence: number): string {
  return `£${(pence / 100).toFixed(2)}`;
}

export function slugify(text: string): string {
  return text.toLowerCase().replace(/\s+/g, '-').replace(/[^a-z0-9-]/g, '');
}

export function chunk<T>(arr: T[], size: number): T[][] {
  const chunks: T[][] = [];
  for (let i = 0; i < arr.length; i += size) {
    chunks.push(arr.slice(i, i + size));
  }
  return chunks;
}

// src/utils.test.ts
import { describe, it, expect } from 'vitest';
import { formatGBP, slugify, chunk } from './utils.js';

describe('formatGBP', () => {
  it('formats pence to GBP string', () => {
    expect(formatGBP(1599)).toBe('£15.99');
    expect(formatGBP(0)).toBe('£0.00');
    expect(formatGBP(100)).toBe('£1.00');
  });
});

describe('slugify', () => {
  it('converts text to URL slug', () => {
    expect(slugify('Hello World')).toBe('hello-world');
    expect(slugify('UK Tech Jobs 2024!')).toBe('uk-tech-jobs-2024');
  });
});

describe('chunk', () => {
  it('splits array into chunks', () => {
    expect(chunk([1, 2, 3, 4, 5], 2)).toEqual([[1, 2], [3, 4], [5]]);
    expect(chunk([], 3)).toEqual([]);
  });
});
```

### Task 3: Type Testing with expect-type
```typescript
import { expectTypeOf } from 'vitest';

describe('type tests', () => {
  it('formatGBP returns string', () => {
    expectTypeOf(formatGBP).parameter(0).toBeNumber();
    expectTypeOf(formatGBP).returns.toBeString();
  });

  it('chunk preserves element types', () => {
    const result = chunk([1, 2, 3], 2);
    expectTypeOf(result).toEqualTypeOf<number[][]>();
  });

  it('generic Result type narrows correctly', () => {
    type Result<T> = { ok: true; value: T } | { ok: false; error: string };

    const success: Result<number> = { ok: true, value: 42 };
    if (success.ok) {
      expectTypeOf(success.value).toBeNumber();
    }
  });
});
```

### Task 4: Mocking
```typescript
import { vi, describe, it, expect, beforeEach } from 'vitest';

// Mock module
vi.mock('./database.js', () => ({
  getUser: vi.fn(),
  saveUser: vi.fn(),
}));

import { getUser, saveUser } from './database.js';
import { UserService } from './user-service.js';

const mockGetUser = vi.mocked(getUser);   // typed mock
const mockSaveUser = vi.mocked(saveUser);

describe('UserService', () => {
  beforeEach(() => {
    vi.clearAllMocks();
  });

  it('returns user by id', async () => {
    const mockUser = { id: '1', name: 'Alice', email: 'alice@example.com' };
    mockGetUser.mockResolvedValue(mockUser);

    const service = new UserService();
    const user = await service.findById('1');

    expect(user).toEqual(mockUser);
    expect(mockGetUser).toHaveBeenCalledWith('1');
  });

  it('throws when user not found', async () => {
    mockGetUser.mockResolvedValue(null);

    const service = new UserService();
    await expect(service.findById('999')).rejects.toThrow('User not found');
  });
});
```

### Task 5: Integration Test with Supertest
```typescript
import { describe, it, expect, beforeAll, afterAll } from 'vitest';
import request from 'supertest';
import { app } from './app.js';

describe('API Integration', () => {
  it('POST /users creates a user', async () => {
    const response = await request(app)
      .post('/users')
      .send({ name: 'Alice', email: 'alice@example.com' })
      .expect(201);

    expect(response.body).toMatchObject({
      name: 'Alice',
      email: 'alice@example.com',
    });
    expect(response.body.id).toBeDefined();
  });

  it('GET /users/:id returns 404 for missing user', async () => {
    await request(app)
      .get('/users/nonexistent')
      .expect(404);
  });
});
```

## Key Concepts
- Vitest is the standard test runner for TypeScript (fast, ESM-native)
- `expectTypeOf` tests types at compile time, not runtime
- `vi.mocked()` preserves full type information on mocks
- Test both runtime behaviour and type correctness

## Success Criteria
- [ ] Vitest configured with coverage
- [ ] Unit tests for 3+ utility functions
- [ ] Type tests with `expectTypeOf`
- [ ] Typed mocks with `vi.mocked()`
- [ ] Integration test with supertest
- [ ] 80%+ code coverage
