# Exercise 01: JavaScript to TypeScript

## Learning Objectives
- Set up a TypeScript project with strict configuration
- Understand type inference and explicit annotations
- Migrate a JavaScript file to TypeScript

## Tasks

### Task 1: Project Setup
```bash
mkdir ts-fundamentals && cd ts-fundamentals
npm init -y
npm install -D typescript @types/node tsx
npx tsc --init
```

### Task 2: Configure tsconfig.json
```json
{
  "compilerOptions": {
    "target": "ES2022",
    "module": "NodeNext",
    "moduleResolution": "NodeNext",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "outDir": "./dist",
    "rootDir": "./src",
    "declaration": true,
    "sourceMap": true
  },
  "include": ["src/**/*"]
}
```

### Task 3: Basic Types
```typescript
// src/basics.ts
const name: string = 'TypeScript';
const version: number = 5.4;
const isStrict: boolean = true;

// Arrays
const scores: number[] = [95, 87, 92];
const names: Array<string> = ['Alice', 'Bob'];

// Objects
interface User {
  id: number;
  name: string;
  email: string;
  active: boolean;
}

const user: User = {
  id: 1,
  name: 'Alice',
  email: 'alice@example.com',
  active: true,
};

// Type inference — no annotation needed
const inferred = 42;          // TypeScript infers: number
const greeting = 'hello';     // TypeScript infers: string
const items = [1, 2, 3];      // TypeScript infers: number[]
```

### Task 4: Migrate a JS File
Take this JavaScript and make it type-safe:
```javascript
// before: utils.js
function formatPrice(amount, currency) {
  return new Intl.NumberFormat('en-GB', { style: 'currency', currency }).format(amount);
}

function parseCSV(text) {
  return text.split('\n').map(line => line.split(','));
}

function groupBy(items, key) {
  return items.reduce((groups, item) => {
    const value = item[key];
    (groups[value] = groups[value] || []).push(item);
    return groups;
  }, {});
}
```

## Key Concepts
- `strict: true` enables all strict checks (recommended always)
- `noUncheckedIndexedAccess` catches undefined array/object access
- Type inference reduces annotation noise — let TypeScript work for you
- `interface` for object shapes, `type` for unions and intersections

## Success Criteria
- [ ] tsconfig.json with all strict options enabled
- [ ] 5+ basic types demonstrated (string, number, boolean, array, object)
- [ ] JS file migrated with zero `any` types
- [ ] Code compiles with `npx tsc --noEmit` and zero errors
