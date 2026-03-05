# Exercise 10: Modules & Declaration Files

## Learning Objectives
- Understand ESM vs CJS module resolution
- Write `.d.ts` declaration files
- Use module augmentation and ambient declarations

## Tasks

### Task 1: Module Systems
```typescript
// tsconfig.json for ESM
{
  "compilerOptions": {
    "module": "NodeNext",
    "moduleResolution": "NodeNext"
  }
}

// Named exports
export function formatDate(date: Date): string {
  return date.toISOString().split('T')[0];
}

export const VERSION = '1.0.0';

// Default export
export default class Logger {
  log(message: string): void {
    console.log(`[${new Date().toISOString()}] ${message}`);
  }
}

// Barrel exports (index.ts)
export { formatDate, VERSION } from './utils.js';
export { Logger } from './logger.js';
export type { Config } from './config.js';
```

### Task 2: Declaration Files
```typescript
// types/analytics.d.ts — declare types for an untyped JS library
declare module 'analytics-lib' {
  interface AnalyticsConfig {
    apiKey: string;
    endpoint: string;
    debug?: boolean;
  }

  interface Event {
    name: string;
    properties?: Record<string, string | number | boolean>;
    timestamp?: Date;
  }

  export function init(config: AnalyticsConfig): void;
  export function track(event: Event): Promise<void>;
  export function identify(userId: string, traits: Record<string, unknown>): void;
  export function flush(): Promise<void>;
}

// Declare global variable (e.g., injected by CDN script)
declare global {
  interface Window {
    __APP_CONFIG__: {
      apiUrl: string;
      version: string;
      environment: 'dev' | 'staging' | 'prod';
    };
  }
}
```

### Task 3: Module Augmentation
```typescript
// Extend Express Request type
import 'express';

declare module 'express' {
  interface Request {
    userId?: string;
    tenantId?: string;
  }
}

// Extend environment variables
declare global {
  namespace NodeJS {
    interface ProcessEnv {
      NODE_ENV: 'development' | 'production' | 'test';
      DATABASE_URL: string;
      API_KEY: string;
      PORT?: string;
    }
  }
}
```

### Task 4: Triple-Slash Directives
```typescript
// Reference types from DefinitelyTyped
/// <reference types="node" />
/// <reference types="vitest/globals" />

// Reference local declaration file
/// <reference path="./types/custom.d.ts" />
```

### Task 5: Build a Typed Config Loader
```typescript
// config.d.ts
interface AppConfig {
  server: {
    port: number;
    host: string;
    cors: { origins: string[] };
  };
  database: {
    url: string;
    pool: { min: number; max: number };
  };
  features: Record<string, boolean>;
}

// config.ts
import { readFileSync } from 'node:fs';

function loadConfig(path: string): AppConfig {
  const raw = readFileSync(path, 'utf-8');
  const parsed: unknown = JSON.parse(raw);
  // Validate at runtime
  assertConfig(parsed);
  return parsed;
}

function assertConfig(value: unknown): asserts value is AppConfig {
  if (typeof value !== 'object' || value === null) {
    throw new Error('Config must be an object');
  }
  const obj = value as Record<string, unknown>;
  if (!obj.server || !obj.database) {
    throw new Error('Config missing required sections');
  }
}

// Type-safe config access
const config = loadConfig('./config.json');
const port: number = config.server.port;  // ✅ typed
```

## Key Concepts
- `module: "NodeNext"` uses ESM with `.js` extensions in imports
- `.d.ts` files provide types without runtime code
- `declare module` types untyped libraries or augments existing ones
- `declare global` extends Window, ProcessEnv, etc.
- Barrel exports (`index.ts`) organize public API surface

## Success Criteria
- [ ] ESM project with proper module resolution
- [ ] Declaration file for an untyped library
- [ ] Module augmentation for Express and ProcessEnv
- [ ] Barrel exports organising a module's public API
- [ ] Type-safe config loader with runtime validation
