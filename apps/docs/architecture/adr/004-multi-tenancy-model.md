---
title: "ADR-004: Multi-Tenancy Model"
sidebar_label: "004 - Multi-Tenancy"
sidebar_position: 4
---

# ADR-004: Row-Level Multi-Tenancy

<span className="badge badge--accepted">Accepted</span>

**Date:** 2024-12-15

## Status

Accepted

## Context

DAYBOOKS serves multiple organizations (tenants) from a single deployment. We needed to choose between three multi-tenancy strategies:

1. **Database per tenant** — Complete isolation, high operational overhead
2. **Schema per tenant** — Good isolation, moderate complexity
3. **Row-level isolation** — Shared tables with `tenantId` column, low overhead

Our target customers range from 10-employee startups to 1,000-employee enterprises. We need a strategy that scales from 10 to 10,000 tenants without proportional infrastructure cost growth.

## Decision

Adopt **row-level tenant isolation** with a mandatory `tenantId` column on every data table.

### Implementation

1. **Prisma middleware** automatically injects `tenantId` into all queries
2. **Auth middleware** extracts `tenantId` from JWT and sets it on the request context
3. **Database indexes** on `tenantId` for every table ensure query performance
4. **Migration testing** validates that no table is missing `tenantId`

### Enforcement

```typescript
// Middleware automatically adds tenantId to all queries
prisma.$use(async (params, next) => {
  const tenantId = asyncLocalStorage.getStore()?.tenantId;
  if (tenantId && params.args?.where) {
    params.args.where.tenantId = tenantId;
  }
  return next(params);
});
```

### PostgreSQL Row-Level Security (future)

For defense-in-depth, we plan to add PostgreSQL RLS policies:

```sql
CREATE POLICY tenant_isolation ON accounts
  USING (tenant_id = current_setting('app.tenant_id'));
```

## Consequences

### Positive

- Simple to implement and maintain
- No per-tenant infrastructure provisioning
- Easy cross-tenant analytics for platform operators
- Lower operational cost (single database to manage)
- Works with standard Prisma tooling (migrations, studio)

### Negative

- Noisy-neighbor risk (one tenant's heavy queries affect others)
- Data breach risk if middleware fails (mitigated by defense-in-depth)
- Cannot offer per-tenant database customization
- Backup/restore is all-or-nothing (no per-tenant restore)

### Mitigations

- Connection pooling (PgBouncer) prevents resource exhaustion
- Query timeouts prevent long-running queries
- Rate limiting prevents API abuse
- Planned: PostgreSQL RLS as a second layer of defense
- Planned: Per-tenant connection pools for enterprise tier

### Neutral

- Works well up to ~10,000 tenants; beyond that, consider sharding
- Monitoring must track per-tenant query patterns

## References

- [Multi-Tenancy Concept Guide](/concepts/multi-tenancy)
- [Security Architecture](/architecture/security)
- Implementation: `backend/src/middleware/`
