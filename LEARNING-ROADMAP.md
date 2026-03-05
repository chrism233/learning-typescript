# TypeScript Learning Roadmap

## Overview
TypeScript is the standard for modern web development in the UK — required for Angular roles and increasingly expected for React, Node.js, and full-stack positions. This roadmap covers the type system from fundamentals through advanced patterns used in enterprise codebases.

**Timeline**: 6-8 weeks  
**Exercises**: 14 hands-on projects  
**Estimated Hours**: 55-70 hours  

## Phase 1: Type System Foundations (Weeks 1-2)

### Core Concepts
| # | Exercise | Key Concepts | Est. Hours |
|---|----------|-------------|------------|
| 01 | JavaScript to TypeScript | tsconfig, basic types, type inference, strict mode | 3-4 |
| 02 | Functions & Interfaces | Function types, overloads, interfaces vs types, optional/readonly | 3-4 |
| 03 | Union & Intersection Types | Discriminated unions, literal types, type narrowing, exhaustive checks | 3-4 |
| 04 | Generics | Generic functions, constraints, default types, generic interfaces/classes | 4-5 |
| 05 | Enums, Tuples & Special Types | const enums, tuple types, never, unknown, type assertions | 3-4 |

### Phase 1 Outcomes
- [ ] Configure strict TypeScript projects
- [ ] Use type narrowing and discriminated unions
- [ ] Write generic, reusable functions and types
- [ ] Understand `unknown` vs `any` vs `never`

## Phase 2: Advanced Type System (Weeks 3-5)

### Advanced Patterns
| # | Exercise | Key Concepts | Est. Hours |
|---|----------|-------------|------------|
| 06 | Utility Types | Partial, Required, Pick, Omit, Record, ReturnType, Parameters | 4-5 |
| 07 | Mapped & Conditional Types | Template literal types, mapped types, conditional types, infer keyword | 5-6 |
| 08 | Type Guards & Assertions | User-defined type guards, assertion functions, branded types | 4-5 |
| 09 | Classes & Decorators | Abstract classes, decorators (stage 3), mixins, accessor keyword | 4-5 |
| 10 | Modules & Declaration Files | Ambient declarations, .d.ts files, module augmentation, triple-slash directives | 4-5 |

### Phase 2 Outcomes
- [ ] Build complex types with mapped and conditional types
- [ ] Create type-safe APIs with branded types
- [ ] Write declaration files for untyped libraries
- [ ] Use decorators for cross-cutting concerns

## Phase 3: Real-World TypeScript (Weeks 6-8)

### Production Patterns
| # | Exercise | Key Concepts | Est. Hours |
|---|----------|-------------|------------|
| 11 | React with TypeScript | Component props, hooks typing, generic components, context typing | 4-5 |
| 12 | Node.js with TypeScript | Express types, Zod validation, tRPC, Prisma type safety | 4-5 |
| 13 | Testing TypeScript | Vitest, type testing with expect-type, mocking patterns | 4-5 |
| 14 | Type-Safe Library | Publish an npm package, barrel exports, strict API surface, JSDoc | 5-6 |

### Phase 3 Outcomes
- [ ] Type React components and hooks correctly
- [ ] Build type-safe Node.js APIs
- [ ] Test both runtime behaviour and types
- [ ] Publish a properly typed npm package

## Connections to Other Learning Paths

| Path | Connection |
|------|-----------|
| Angular | Angular is 100% TypeScript — decorators, generics, DI typing |
| React | Typed props, hooks, context, generic components |
| Next.js | Server/client component types, API route typing |
| Node.js | Express middleware types, Zod schemas, Prisma |
| System Design | Type-safe API contracts, shared types across services |

## Resources

### Documentation
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/)
- [TypeScript Playground](https://www.typescriptlang.org/play)
- [Type Challenges](https://github.com/type-challenges/type-challenges)

### Books
- *Effective TypeScript* — Dan Vanderkam
- *Programming TypeScript* — Boris Cherny
- *TypeScript in 50 Lessons* — Stefan Baumgartner

### UK Market Relevance
- Required for all Angular positions (UK banking, gov, NHS)
- Expected for senior React/Node.js roles
- Increasingly required for backend Node.js (NatWest, Monzo, Starling)
- Used in infrastructure tooling (Pulumi, CDK)
