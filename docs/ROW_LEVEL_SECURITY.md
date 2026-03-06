# Row-Level Security (RLS) Implementation

## Overview

This document describes the Row-Level Security implementation for the Daybooks Platform backend, ensuring tenant isolation across all API routes to prevent data leakage between tenants.

## Architecture

### Tenant-Scoped Prisma Extension

**File**: `backend/src/lib/prisma-tenant.ts`

The core of RLS is a Prisma client extension that automatically injects `tenantId` into all queries for tenant-scoped models.

```typescript
import { createTenantPrisma } from '../lib/prisma-tenant';

// Create tenant-scoped client
const tenantPrisma = createTenantPrisma(tenantId, userId);

// All queries automatically filter by tenantId
const orders = await tenantPrisma.purchaseOrder.findMany(); // Automatically adds WHERE tenantId = ?
```

### Key Features

1. **Automatic Query Injection**: tenantId is injected into all read operations (findMany, findFirst, count, etc.)
2. **Create Operation Support**: tenantId is added to all create operations
3. **Update/Delete Protection**: Update and delete operations are scoped to the tenant's data only
4. **Validation**: TenantId is validated to prevent injection attacks
5. **Audit Logging**: Tenant access events can be logged for compliance

### Auth Middleware Integration

**File**: `backend/src/middleware/auth.ts`

The auth middleware now:
1. Validates tenantId from `x-tenant-id` header
2. Creates a tenant-scoped Prisma client
3. Attaches it to `req.prisma` for use in route handlers

```typescript
export const authMiddleware = (req: Request, res: Response, next: NextFunction) => {
  const rawTenantId = (req.header('x-tenant-id') || process.env.DEFAULT_TENANT || 'demo').trim();
  
  // Validate tenantId to prevent injection attacks
  if (!validateTenantId(rawTenantId)) {
    res.status(400).json({ 
      error: 'Invalid tenant ID format',
      code: 'INVALID_TENANT_ID'
    });
    return;
  }
  
  // Create tenant-scoped Prisma client
  req.prisma = createTenantPrisma(tenantId, userId);
  req.tenantId = tenantId;
  
  // ... rest of auth logic
};
```

## Usage in Routes

### Before (Vulnerable)
```typescript
// Manual tenantId handling - prone to errors
router.get('/orders', async (req, res) => {
  const tenantId = req.headers['x-tenant-id'] as string;
  const orders = await prisma.order.findMany({
    where: { tenantId } // Easy to forget!
  });
});
```

### After (Secure)
```typescript
// Automatic tenant scoping via req.prisma
router.get('/orders', async (req, res) => {
  // tenantId is automatically injected by req.prisma
  const orders = await req.prisma.order.findMany();
});
```

### For Create Operations
```typescript
router.post('/orders', async (req, res) => {
  const tenantId = req.tenantId!; // From auth middleware
  
  const order = await req.prisma.order.create({
    data: {
      tenantId, // Still required for Prisma type safety
      ...orderData
    }
  });
});
```

## Tenant-Scoped Models

The following models have tenant isolation enforced:

- **Core**: organization, user, role, permission
- **Inventory**: inventory, warehouse, stockMovement
- **Commerce**: commerceProduct, commerceOrder, commerceCustomer
- **Finance**: bankAccount, bankTransaction, glEntry
- **HCM**: employee, department, payroll
- **PLM**: plmProduct, plmBom, plmChangeOrder
- **And many more...**

See `TENANT_SCOPED_MODELS` in `prisma-tenant.ts` for the complete list.

## Security Validations

### TenantId Validation
- Alphanumeric characters only (a-z, A-Z, 0-9, -, _)
- Maximum 100 characters
- Rejects SQL injection patterns
- Rejects XSS attempts

### Request Rejection
Invalid tenant IDs result in HTTP 400 response:
```json
{
  "error": "Invalid tenant ID format",
  "code": "INVALID_TENANT_ID"
}
```

## Testing

Integration tests are in `backend/src/__tests__/integration/tenant-isolation.test.ts`:

```bash
# Run tenant isolation tests
cd backend
pnpm test -- tenant-isolation
```

### Test Coverage
- TenantId validation
- TenantId extraction priority
- Tenant-scoped client creation
- Cross-tenant data access prevention
- Auth middleware integration
- Update/delete protection

## Migration Guide

To migrate existing routes:

1. **Replace prisma import with req.prisma**:
   ```typescript
   // Before
   import { prisma } from '../lib/prisma';
   const data = await prisma.model.findMany({ where: { tenantId } });
   
   // After
   const data = await req.prisma.model.findMany();
   ```

2. **For create operations, use req.tenantId**:
   ```typescript
   const tenantId = req.tenantId!;
   await req.prisma.model.create({
     data: { tenantId, ...data }
   });
   ```

3. **Remove manual tenantId extraction**:
   ```typescript
   // Remove this line - handled by middleware
   // const tenantId = req.headers['x-tenant-id'] as string;
   ```

## Type Safety

Express Request interface is extended with:

```typescript
declare global {
  namespace Express {
    interface Request {
      prisma: TenantPrismaClient; // Tenant-scoped client
      tenantId?: string;          // Current tenant ID
      auth?: AuthContext;         // Auth context
    }
  }
}
```

## Files Changed

| File | Change |
|------|--------|
| `backend/src/lib/prisma-tenant.ts` | New - Tenant-scoped Prisma extension |
| `backend/src/middleware/auth.ts` | Updated - Injects req.prisma |
| `backend/src/types/express.d.ts` | Updated - Added prisma property |
| `backend/src/routes/commerce-b2b.routes.ts` | Updated - Reference implementation |
| `backend/src/__tests__/integration/tenant-isolation.test.ts` | New - Integration tests |

## Future Improvements

1. **Database-level RLS**: Consider PostgreSQL RLS policies for additional defense-in-depth
2. **Caching**: Cache tenant-scoped clients per request to avoid recreation overhead
3. **Metrics**: Add observability for tenant access patterns
4. **Batch Operations**: Optimize bulk operations for tenant-scoped queries
