# Prisma ORM + PostgreSQL Setup (`pnpm`)

## 1. Install & Initialize
```powershell
pnpm add @prisma/client
pnpm add -D prisma
pnpm exec prisma init --datasource-provider postgresql
```

## 2. Configure `prisma/schema.prisma`
```prisma
generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id        String   @id @default(cuid())
  email     String   @unique
  name      String?
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt
}
```

## 3. Singleton Client (`src/lib/prisma.ts`)
Prevents connection exhaustion during Next.js hot-reloading:
```ts
import { PrismaClient } from "@prisma/client";

const globalForPrisma = globalThis as unknown as { prisma?: PrismaClient };

export const prisma = globalForPrisma.prisma ?? new PrismaClient();

if (process.env.NODE_ENV !== "production") globalForPrisma.prisma = prisma;
```

## 4. Migration & Studio Commands
```powershell
# Create and apply a migration
pnpm exec prisma migrate dev --name init

# Regenerate client after schema edits
pnpm exec prisma generate

# Open visual database browser
pnpm exec prisma studio
```
