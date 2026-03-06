---
id: data-model
title: Data Model
sidebar_position: 3
---

# Data Model

DAYBOOKS uses Prisma ORM with PostgreSQL 16. The schema resides in `backend/prisma/schema.prisma`.

## Entity-Relationship Overview

```
Organization ──┬── User ──── Role
               │
               ├── Account ── Contact ── Opportunity
               │
               ├── CommerceProduct ── CommerceOrder ── CommercePayment
               │
               ├── PlmProduct ── PlmBom ── PlmChangeOrder
               │
               ├── ScmDemandPlan ── ScmSupplyPlan ── ScmInventoryPolicy
               │
               └── Employee ── Department ── Position
```

## Common Patterns

### Tenant Isolation

Every model includes:

```prisma
model MyEntity {
  id        String   @id @default(uuid())
  tenantId  String
  tenant    Organization @relation(fields: [tenantId], references: [id])
  createdAt DateTime @default(now())
  updatedAt DateTime @updatedAt

  @@index([tenantId])
}
```

### Soft Deletes

Some models use a `deletedAt` field instead of hard deletes:

```prisma
deletedAt DateTime?
```

### Audit Fields

All models include `createdAt` and `updatedAt`. Security-sensitive models add:

```prisma
createdBy String?
updatedBy String?
```

### JSON Fields

Flexible metadata stored as JSON:

```prisma
metadata Json? @default("{}")
```

## Migrations

```bash
# Create migration
pnpm prisma migrate dev --name describe_change

# Deploy to production
pnpm prisma migrate deploy

# Reset (destructive)
pnpm prisma migrate reset
```

## Seeding

```bash
pnpm prisma db seed
```

Seeds all modules with realistic test data: organizations, users, CRM accounts, products, orders, etc.
