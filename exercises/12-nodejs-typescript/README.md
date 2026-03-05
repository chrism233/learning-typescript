# Exercise 12: Node.js with TypeScript

## Learning Objectives
- Build type-safe Express APIs
- Use Zod for runtime validation
- Integrate Prisma for type-safe database access

## Tasks

### Task 1: Express with TypeScript
```bash
npm init -y
npm install express
npm install -D typescript @types/node @types/express tsx
```

```typescript
// src/app.ts
import express, { Request, Response, NextFunction } from 'express';

const app = express();
app.use(express.json());

// Typed route params and body
interface CreateUserBody {
  name: string;
  email: string;
}

app.post('/users', (req: Request<{}, {}, CreateUserBody>, res: Response) => {
  const { name, email } = req.body;
  res.status(201).json({ id: crypto.randomUUID(), name, email });
});

// Typed params
app.get('/users/:id', (req: Request<{ id: string }>, res: Response) => {
  const { id } = req.params;
  res.json({ id, name: 'Alice' });
});

// Error handler
app.use((err: Error, _req: Request, res: Response, _next: NextFunction) => {
  console.error(err.stack);
  res.status(500).json({ error: 'Internal Server Error' });
});

app.listen(3000, () => console.log('Listening on :3000'));
```

### Task 2: Zod Validation
```typescript
import { z } from 'zod';

// Define schema
const CreateOrderSchema = z.object({
  customerId: z.string().uuid(),
  items: z.array(z.object({
    productId: z.string().uuid(),
    quantity: z.number().int().positive(),
  })).min(1),
  deliveryAddress: z.object({
    line1: z.string().min(1),
    line2: z.string().optional(),
    city: z.string().min(1),
    postcode: z.string().regex(/^[A-Z]{1,2}\d[A-Z\d]?\s?\d[A-Z]{2}$/i, 'Invalid UK postcode'),
  }),
});

// Infer TypeScript type from schema
type CreateOrderRequest = z.infer<typeof CreateOrderSchema>;

// Validation middleware
function validate<T>(schema: z.ZodSchema<T>) {
  return (req: Request, res: Response, next: NextFunction) => {
    const result = schema.safeParse(req.body);
    if (!result.success) {
      return res.status(400).json({ errors: result.error.flatten() });
    }
    req.body = result.data;
    next();
  };
}

app.post('/orders', validate(CreateOrderSchema), (req, res) => {
  const order: CreateOrderRequest = req.body; // fully typed
  res.status(201).json(order);
});
```

### Task 3: Prisma Type Safety
```prisma
// prisma/schema.prisma
model User {
  id        String   @id @default(uuid())
  name      String
  email     String   @unique
  orders    Order[]
  createdAt DateTime @default(now())
}

model Order {
  id        String      @id @default(uuid())
  user      User        @relation(fields: [userId], references: [id])
  userId    String
  items     OrderItem[]
  total     Decimal
  status    OrderStatus @default(PENDING)
  createdAt DateTime    @default(now())
}

enum OrderStatus {
  PENDING
  CONFIRMED
  SHIPPED
  DELIVERED
}
```

```typescript
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient();

// Fully typed queries
const user = await prisma.user.findUnique({
  where: { email: 'alice@example.com' },
  include: { orders: true },
});
// user is typed as (User & { orders: Order[] }) | null

// Type-safe create
await prisma.user.create({
  data: {
    name: 'Alice',
    email: 'alice@example.com',
    // missing required fields → compile error
  },
});
```

### Task 4: tRPC (Bonus)
```typescript
import { initTRPC } from '@trpc/server';

const t = initTRPC.create();

const appRouter = t.router({
  getUser: t.procedure
    .input(z.object({ id: z.string().uuid() }))
    .query(async ({ input }) => {
      return prisma.user.findUnique({ where: { id: input.id } });
    }),

  createOrder: t.procedure
    .input(CreateOrderSchema)
    .mutation(async ({ input }) => {
      return prisma.order.create({ data: input });
    }),
});

export type AppRouter = typeof appRouter;
// Client gets full type safety across the network boundary
```

### Task 5: Build a Complete API
Build a REST API with:
- Express + TypeScript setup
- Zod schemas for all endpoints
- Prisma for database access
- Error handling middleware
- Request logging middleware

## Key Concepts
- Use `Request<Params, ResBody, ReqBody, Query>` for typed Express handlers
- Zod schemas validate at runtime AND provide TypeScript types via `z.infer`
- Prisma generates types from your schema — queries are fully type-safe
- tRPC gives end-to-end type safety without REST/GraphQL schemas

## Success Criteria
- [ ] Express app with typed routes (params, body, response)
- [ ] Zod validation middleware with UK postcode validation
- [ ] Prisma schema and type-safe queries
- [ ] Error handling that preserves type safety
- [ ] At least 4 typed endpoints (CRUD)
