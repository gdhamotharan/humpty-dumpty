---
id: multi-tenancy
title: Multi-Tenancy
sidebar_position: 5
---

# Multi-Tenancy

DAYBOOKS uses a shared-database, row-level isolation model for multi-tenancy. Every record in the platform is scoped to a tenant.

## Architecture

```
Request → Auth Middleware → Extract Tenant ID → Prisma Client (filtered)
```

### How It Works

1. Every HTTP request must include a tenant identifier (via JWT or `X-Tenant-ID` header)
2. The `authMiddleware` extracts `tenantId` from the JWT token
3. `requireTenantAccess` middleware validates the user belongs to the tenant
4. All Prisma queries are automatically scoped to the tenant via `where: { tenantId }`

### Tenant Model

```prisma
model Tenant {
  id          String   @id @default(uuid())
  name        String
  slug        String   @unique
  domain      String?
  settings    Json?
  createdAt   DateTime @default(now())
  // ... relations to all tenant-scoped models
}
```

## Data Isolation

Every business entity includes a `tenantId` field:

```prisma
model Product {
  id       String @id @default(uuid())
  tenantId String
  name     String
  tenant   Tenant @relation(fields: [tenantId], references: [id])
  @@index([tenantId])
}
```

## Security Considerations

- **Row-Level Security**: All queries filtered by `tenantId`
- **API Key Scoping**: API keys are bound to a specific tenant
- **Cross-Tenant Prevention**: Middleware rejects requests missing tenant context
- **Audit Logging**: All data access logged with tenant + user context
