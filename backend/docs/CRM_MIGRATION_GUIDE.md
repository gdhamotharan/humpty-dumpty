# CRM Module Migration & Deployment Guide

## 🎯 Overview

This guide walks you through deploying the CRM module with Prisma database integration, Socket.IO real-time events, and Redis caching.

## ✅ Completed Implementation

- ✅ **Prisma Schema**: 9 CRM models (Lead, Account, Contact, Opportunity, Activity, Pipeline, Quote, Campaign, Email)
- ✅ **Zod Validation**: 30+ schemas for type-safe request/response handling
- ✅ **Service Layer**: 1,050+ lines of business logic in `crmService.ts`
- ✅ **REST API**: 50+ endpoints in `crm-prisma.routes.ts`
- ✅ **Socket.IO Integration**: Real-time events for lead/opportunity updates
- ✅ **Seed Data**: Sample CRM data in `prisma/seed.ts`
- ✅ **Testing**: Integration tests in `__tests__/crm.test.ts`
- ✅ **Documentation**: Comprehensive API docs in `docs/api/crm.md`

## 🚀 Deployment Steps

### 1. Install Node Packages

```bash
# From backend directory
cd backend
pnpm install
```

### 2. Configure Environment Variables

Ensure your `.env` file includes:

```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/daybooks_pro?schema=public"

# Redis (optional, for caching)
REDIS_HOST="localhost"
REDIS_PORT=6379
REDIS_PASSWORD=""

# JWT
JWT_SECRET="your-secret-key-here"
JWT_EXPIRES_IN="7d"

# Server
PORT=3001
NODE_ENV="development"
```

### 3. Generate Prisma Client

```bash
pnpm prisma:generate
```

This generates the Prisma client from your schema.

### 4. Create and Apply Migration

```bash
# Create migration for CRM models
pnpm prisma:migrate

# Or use the full name
pnpm prisma migrate dev --name add_crm_models
```

This will:
- Create migration SQL files in `prisma/migrations/`
- Apply the migration to your database
- Create all CRM tables with proper indexes

### 5. Seed Database with Sample Data

```bash
pnpm prisma:seed
```

This will populate:
- Test organization and admin user
- 3 CRM accounts (Acme Corp, TechStart Inc, Global Solutions)
- Multiple contacts, opportunities, leads
- Sample activities and pipeline stages

### 6. Verify Database Setup

```bash
# Check migration status
pnpm prisma migrate status

# Open Prisma Studio to view data
pnpm prisma studio
```

### 7. Start Development Server

```bash
# Start with auto-reload
pnpm dev

# Or with Prisma client regeneration
pnpm dev:generate
```

Server runs on `http://localhost:3001` by default.

## 🧪 Testing

### Run All Tests

```bash
pnpm test
```

### Run Specific Test Suites

```bash
# Unit tests only
pnpm test:unit

# E2E tests
pnpm test:e2e

# Performance benchmarks
pnpm test:performance

# With coverage report
pnpm test:coverage
```

### Manual API Testing

Use the examples in [docs/api/crm.md](./api/crm.md):

```bash
# Health check
curl http://localhost:3001/health

# CRM health check
curl http://localhost:3001/api/crm/health

# Create a lead
curl -X POST http://localhost:3001/api/crm/leads \
  -H "Content-Type: application/json" \
  -d '{
    "firstName": "John",
    "lastName": "Doe",
    "email": "john@example.com",
    "company": "Example Corp",
    "status": "new",
    "source": "website"
  }'
```

## 🔌 Socket.IO Real-Time Events

The CRM module emits these events:

### Lead Events
- `crm:lead:created` - When a new lead is created
- `crm:lead:converted` - When a lead is converted to account/contact
- `crm:lead:updated` - When a lead is updated
- `crm:lead:deleted` - When a lead is deleted

### Opportunity Events
- `crm:opportunity:created` - When a new opportunity is created
- `crm:opportunity:stage_changed` - When opportunity moves between stages
- `crm:opportunity:won` - When opportunity is marked as won
- `crm:opportunity:lost` - When opportunity is marked as lost

### Activity Events
- `crm:activity:created` - When a new activity is logged

### Frontend Integration

```typescript
// Connect to Socket.IO
import { io } from 'socket.io-client';

const socket = io('http://localhost:3001');

// Listen for lead updates
socket.on('crm:lead:created', (data) => {
  console.log('New lead:', data);
  // Update UI, refresh list, show notification
});

// Listen for opportunity updates
socket.on('crm:opportunity:stage_changed', (data) => {
  console.log('Opportunity moved:', data);
  // Update pipeline view, refresh metrics
});
```

## 💾 Redis Caching (Optional)

### Enable Redis Caching

1. Install Redis locally or use Docker:

```bash
# Using Docker
docker run -d -p 6379:6379 redis:7-alpine

# Or install Redis natively on Windows
# Download from: https://github.com/microsoftarchive/redis/releases
```

2. Update `backend/src/lib/redis.ts`:

```typescript
import { createClient } from 'redis';

export const redis = createClient({
  url: `redis://${process.env.REDIS_HOST}:${process.env.REDIS_PORT}`,
  password: process.env.REDIS_PASSWORD,
});

redis.on('error', (err) => console.error('Redis error:', err));
redis.on('connect', () => console.log('✅ Redis connected'));

await redis.connect();
```

3. Update `crmService.ts` to use Redis:

```typescript
import { redis } from '../lib/redis';

// In CRMService constructor
constructor(private prisma: PrismaClient, private redis?: typeof redis) {}

// Use caching in methods
async getAccount(id: string, tenantId: string) {
  const cacheKey = `crm:account:${id}`;
  
  // Try cache first
  if (this.redis) {
    const cached = await this.redis.get(cacheKey);
    if (cached) return JSON.parse(cached);
  }
  
  // Fetch from database
  const account = await this.prisma.crmAccount.findFirst({
    where: { id, tenantId, deletedAt: null },
  });
  
  // Cache for 5 minutes
  if (account && this.redis) {
    await this.redis.setEx(cacheKey, 300, JSON.stringify(account));
  }
  
  return account;
}
```

### Cache Invalidation Strategy

The service includes cache invalidation on:
- `updateAccount()` - Invalidates account and customer360 caches
- `deleteAccount()` - Invalidates account cache
- `updateOpportunity()` - Invalidates opportunity and pipeline caches
- `closeOpportunity()` - Invalidates opportunity and pipeline caches

## 📊 Database Optimization

### Indexes Created

All CRM tables include optimized indexes:

```sql
-- Lead indexes
CREATE INDEX idx_crm_lead_tenant_status ON CrmLead(tenantId, status);
CREATE INDEX idx_crm_lead_email ON CrmLead(email);
CREATE INDEX idx_crm_lead_owner ON CrmLead(ownerId);

-- Account indexes
CREATE INDEX idx_crm_account_tenant_status ON CrmAccount(tenantId, status);
CREATE INDEX idx_crm_account_name ON CrmAccount(name);
CREATE INDEX idx_crm_account_owner ON CrmAccount(ownerId);

-- Opportunity indexes
CREATE INDEX idx_crm_opportunity_tenant_stage ON CrmOpportunity(tenantId, stage);
CREATE INDEX idx_crm_opportunity_account ON CrmOpportunity(accountId);
CREATE INDEX idx_crm_opportunity_close_date ON CrmOpportunity(expectedCloseDate);
```

### Performance Tuning

- **Pagination**: All list endpoints support `page` and `limit` parameters
- **Soft Deletes**: `deletedAt` filter prevents deleted records in queries
- **Tenant Isolation**: All queries scoped by `tenantId` for security
- **Aggregations**: Pipeline metrics use efficient COUNT and SUM queries

## 🔒 Security Features

- **Tenant Isolation**: All queries require `tenantId` from JWT
- **Soft Deletes**: Data marked as deleted but retained for audit
- **Input Validation**: Zod schemas validate all requests
- **Rate Limiting**: Apply rate limits to public endpoints
- **Audit Trail**: CreatedAt/updatedAt timestamps on all records

## 🐛 Troubleshooting

### Issue: "Prisma Client not generated"

```bash
pnpm prisma:generate
```

### Issue: "Migration failed"

```bash
# Reset database (WARNING: deletes all data)
pnpm prisma:reset

# Or manually fix migration
pnpm prisma migrate resolve --rolled-back "migration-name"
```

### Issue: "Old routes still active"

The old in-memory routes have been renamed to `crm.routes.old.ts`. If you see conflicts:

```bash
# Verify the correct routes are loaded
grep "crm-prisma.routes" backend/src/app.ts
```

### Issue: "Socket.IO events not received"

Verify Socket.IO is initialized in `app.ts`:

```typescript
import { Server as SocketServer } from 'socket.io';

const io = new SocketServer(httpServer, {
  cors: { origin: process.env.FRONTEND_URL || 'http://localhost:3000' },
});

app.set('io', io);
```

## 📈 Monitoring & Observability

### Health Checks

```bash
# Backend health
curl http://localhost:3001/health

# CRM module health
curl http://localhost:3001/api/crm/health
```

### Logging

Logs are written to:
- Console (development)
- Files in `logs/` directory (production)
- OpenTelemetry traces (if configured)

### Metrics

Monitor these endpoints:
- `/api/crm/pipelines/:id/metrics` - Pipeline conversion rates
- `/api/crm/dashboard/stats` - Overall CRM statistics

## 🚢 Production Deployment

### 1. Build the Application

```bash
pnpm build
```

### 2. Run Migrations

```bash
NODE_ENV=production pnpm prisma migrate deploy
```

### 3. Start Production Server

```bash
NODE_ENV=production pnpm start
```

### 4. Docker Deployment

```bash
# Build image
docker build -t daybooks-backend:latest .

# Run container
docker run -d \
  -p 3001:3001 \
  -e DATABASE_URL="postgresql://..." \
  -e REDIS_HOST="redis" \
  --name daybooks-backend \
  daybooks-backend:latest
```

## 📚 Additional Resources

- [API Documentation](./api/crm.md) - Complete endpoint reference
- [Implementation Summary](./CRM_IMPLEMENTATION_SUMMARY.md) - Code statistics and architecture
- [Prisma Documentation](https://www.prisma.io/docs) - Prisma ORM reference
- [Socket.IO Documentation](https://socket.io/docs/v4/) - Real-time events guide

## 🎉 Next Steps

With the CRM module deployed, you can:

1. **Frontend Integration**: Connect Next.js frontend to these APIs
2. **Email Integration**: Implement CrmEmail sending via SendGrid/AWS SES
3. **Webhooks**: Add webhook support for external integrations
4. **Reporting**: Build custom reports and dashboards
5. **Mobile App**: Integrate with React Native mobile app
6. **AI Features**: Add lead scoring, email templates, conversation summaries

## 💬 Support

For issues or questions:
- Check [docs/BACKEND_QA_GAP_ANALYSIS.md](../docs/BACKEND_QA_GAP_ANALYSIS.md)
- Review test files in `src/__tests__/`
- Consult Prisma schema comments

---

**Status**: ✅ Ready for deployment  
**Last Updated**: 2024  
**Version**: 1.0.0
