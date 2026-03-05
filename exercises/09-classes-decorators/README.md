# Exercise 09: Classes & Decorators

## Learning Objectives
- Use TypeScript class features (abstract, accessor, implements)
- Understand TC39 Stage 3 decorators
- Build mixins and the decorator pattern

## Tasks

### Task 1: Class Fundamentals
```typescript
abstract class BaseEntity {
  readonly id: string = crypto.randomUUID();
  readonly createdAt: Date = new Date();
  updatedAt: Date = new Date();

  abstract validate(): boolean;

  touch(): void {
    this.updatedAt = new Date();
  }
}

class User extends BaseEntity {
  constructor(
    public name: string,
    private _email: string,
    public role: 'admin' | 'user' = 'user',
  ) {
    super();
  }

  // Accessor keyword (TS 4.9+)
  accessor email = this._email;

  get displayName(): string {
    return `${this.name} (${this.role})`;
  }

  validate(): boolean {
    return this.name.length > 0 && this._email.includes('@');
  }
}
```

### Task 2: Implements Interface
```typescript
interface Serializable {
  toJSON(): Record<string, unknown>;
  fromJSON(data: Record<string, unknown>): void;
}

interface Cacheable {
  cacheKey(): string;
  cacheTTL(): number;
}

class Product extends BaseEntity implements Serializable, Cacheable {
  constructor(
    public name: string,
    public price: number,
  ) {
    super();
  }

  validate(): boolean {
    return this.name.length > 0 && this.price > 0;
  }

  toJSON(): Record<string, unknown> {
    return { id: this.id, name: this.name, price: this.price };
  }

  fromJSON(data: Record<string, unknown>): void {
    if (typeof data.name === 'string') this.name = data.name;
    if (typeof data.price === 'number') this.price = data.price;
  }

  cacheKey(): string {
    return `product:${this.id}`;
  }

  cacheTTL(): number {
    return 300; // 5 minutes
  }
}
```

### Task 3: TC39 Stage 3 Decorators
```typescript
// Class decorator
function Sealed(target: Function) {
  Object.seal(target);
  Object.seal(target.prototype);
}

// Method decorator — logging
function Log(
  target: unknown,
  context: ClassMethodDecoratorContext,
) {
  const methodName = String(context.name);
  return function (this: unknown, ...args: unknown[]) {
    console.log(`→ ${methodName}(${args.join(', ')})`);
    const result = (target as Function).apply(this, args);
    console.log(`← ${methodName} = ${result}`);
    return result;
  };
}

// Field decorator — validation
function MinLength(min: number) {
  return function (
    _target: undefined,
    context: ClassFieldDecoratorContext,
  ) {
    return function (initialValue: string): string {
      if (initialValue.length < min) {
        throw new Error(`${String(context.name)} must be >= ${min} characters`);
      }
      return initialValue;
    };
  };
}

@Sealed
class Order {
  @MinLength(3)
  accessor customerName: string;

  constructor(customerName: string) {
    this.customerName = customerName;
  }

  @Log
  calculateTotal(items: number[]): number {
    return items.reduce((sum, n) => sum + n, 0);
  }
}
```

### Task 4: Mixins
```typescript
type Constructor<T = {}> = new (...args: any[]) => T;

function Timestamped<Base extends Constructor>(BaseClass: Base) {
  return class extends BaseClass {
    createdAt = new Date();
    updatedAt = new Date();

    touch() {
      this.updatedAt = new Date();
    }
  };
}

function SoftDeletable<Base extends Constructor>(BaseClass: Base) {
  return class extends BaseClass {
    deletedAt: Date | null = null;

    softDelete() {
      this.deletedAt = new Date();
    }

    restore() {
      this.deletedAt = null;
    }

    get isDeleted() {
      return this.deletedAt !== null;
    }
  };
}

// Compose mixins
class BaseModel {
  id = crypto.randomUUID();
}

const EnhancedModel = SoftDeletable(Timestamped(BaseModel));

const item = new EnhancedModel();
item.touch();
item.softDelete();
```

### Task 5: Build a Dependency Injection Container
```typescript
const registry = new Map<string, Constructor>();

function Injectable(name: string) {
  return function (target: Constructor, _context: ClassDecoratorContext) {
    registry.set(name, target);
  };
}

class Container {
  private instances = new Map<string, unknown>();

  resolve<T>(name: string): T {
    if (this.instances.has(name)) return this.instances.get(name) as T;
    const Ctor = registry.get(name);
    if (!Ctor) throw new Error(`Not registered: ${name}`);
    const instance = new Ctor();
    this.instances.set(name, instance);
    return instance as T;
  }
}
```

## Key Concepts
- `abstract` classes can't be instantiated, only extended
- `implements` enforces interface contracts at compile time
- TC39 Stage 3 decorators require `"experimentalDecorators": false` in TS 5+
- Mixins compose behaviour without deep inheritance hierarchies

## Success Criteria
- [ ] Abstract class with concrete subclass
- [ ] Class implementing 2+ interfaces
- [ ] Decorators for logging, validation, and sealing
- [ ] Mixin composition pattern
- [ ] Simple DI container with decorator registration
