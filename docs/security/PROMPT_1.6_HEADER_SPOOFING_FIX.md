# Prompt 1.6: Authentication Header Spoofing Fix

**Status**: ✅ COMPLETED  
**Sprint**: Security Engineering (Sprint 1)  
**Priority**: CRITICAL  
**Vulnerability Class**: CWE-290: Authentication Bypass by Spoofing

## Overview

This security fix eliminates a critical authentication bypass vulnerability in the auth middleware where the application would fall back to trusting `x-user-*` HTTP headers when JWT validation failed, allowing attackers to spoof any user identity.

## Vulnerability Description

**Original Issue (Lines 109-121 in auth.ts)**:
```typescript
// VULNERABLE CODE - REMOVED
if (!authHeader || !authHeader.startsWith('Bearer ')) {
  // Fall back to headers (for internal services or legacy clients)
  const userId = req.headers['x-user-id'];
  const tenantId = req.headers['x-tenant-id'];
  if (userId && tenantId) {
    assignUser(req, userId, tenantId, roles);
    return next();
  }
}
```

**Attack Scenario**:
1. Attacker sends request without valid JWT
2. Attacker includes headers: `x-user-id: admin`, `x-tenant-id: target-company`
3. Application trusts these headers and authenticates as admin
4. Attacker gains full access to target tenant

## Solution Implementation

### 1. Complete Auth Middleware Rewrite

**File**: `backend/src/middleware/auth.ts` (~340 lines)

**Key Changes**:
- ✅ Removed all header-based authentication fallback
- ✅ JWT-only validation with strict issuer/audience checks
- ✅ Session validation (existence, revocation, expiry, user status)
- ✅ Header spoofing detection and logging
- ✅ Internal service authentication via separate JWT mechanism
- ✅ Permission and tenant access helper functions

**New Authentication Flow**:
```
1. Initialize all user context to undefined
2. Detect and log suspicious x-user-* headers
3. Extract Bearer token from Authorization header
4. Verify JWT signature (HS256), issuer='daybooks', audience='daybooks-api'
5. Validate session exists in database
6. Check session.revokedAt is null
7. Check session.expiresAt > now
8. Check user.status = 'active'
9. Set authenticated context from JWT payload ONLY
10. Update session.lastActivityAt
11. NO FALLBACK to headers on JWT failure
```

**Security Enhancements**:
- **Session Management**: Every request validates session is not revoked/expired
- **Header Spoofing Detection**: Logs all `x-user-*` headers as security events
- **Internal Services**: Separate authentication with `INTERNAL_SERVICE_SECRET`
- **Tenant Isolation**: `requireTenantAccess` middleware prevents cross-tenant access

### 2. SecurityEvent Model

**File**: `backend/prisma/schema.prisma`

**Model Definition**:
```prisma
model SecurityEvent {
  id         String   @id @default(cuid())
  type       String   // HEADER_SPOOFING_ATTEMPT, BRUTE_FORCE, RATE_LIMITED
  ipAddress  String?
  userId     String?
  user       User?    @relation(fields: [userId], references: [id], onDelete: SetNull)
  metadata   Json?    // Headers, path, additional context
  timestamp  DateTime @default(now())

  @@index([type, timestamp])
  @@index([ipAddress, timestamp])
  @@index([userId, timestamp])
}
```

**Purpose**: Track security incidents for:
- SOC/SIEM integration
- Threat detection and response
- Compliance auditing
- User behavior analysis

### 3. Rate Limiting Middleware

**File**: `backend/src/middleware/rateLimit.ts` (~140 lines)

**Rate Limits**:
- **Auth Endpoints** (`/api/auth`): 5 attempts per 15 minutes per IP+email
- **API Endpoints** (`/api`): 100 requests per minute per IP

**Features**:
- In-memory store with automatic cleanup (60s interval)
- Skips internal services (via `x-internal-service-token`)
- Skips health checks (`/health`, `/livez`)
- Returns 429 with `Retry-After` header
- Logs warnings on rate limit exceeded
- Redis configuration commented for production use

**Production Upgrade**:
```typescript
// Upgrade to Redis for multi-node deployments
import Redis from 'ioredis';
import RedisStore from 'rate-limit-redis';

const redis = new Redis(process.env.REDIS_URL);
export const authRateLimit = rateLimit({
  store: new RedisStore({ client: redis, prefix: 'auth:' }),
  // ... rest of config
});
```

### 4. Application Integration

**File**: `backend/src/app.ts`

**Middleware Chain**:
```typescript
// 1. Global JWT auth (optional on most routes)
app.use(authMiddleware({ required: false }));

// 2. Auth endpoint rate limiting (5 attempts/15min)
app.use('/api/auth', authRateLimit);

// 3. API rate limiting (100 requests/min)
app.use('/api', apiRateLimit);

// 4. Protected routes (JWT required + tenant isolation)
app.use('/api/crm', authMiddleware({ required: true }), requireTenantAccess, crmRouter);
app.use('/api/treasury', authMiddleware({ required: true }), requireTenantAccess, treasuryRouter);
// ... all business data routes
```

**Route Protection Strategy**:
- **Public Routes**: `/health`, `/livez`, `/api/auth/login`
- **Optional Auth**: `/api/operations`, `/api/inventory` (for demo mode)
- **Required Auth + Tenant Isolation**: All CRM, Finance, HCM, SCM, PLM routes

## Security Testing

### 1. Header Spoofing Test
```bash
# Should return 401 Unauthorized
curl -H "x-user-id: admin" \
     -H "x-tenant-id: target" \
     http://localhost:4000/api/crm/accounts

# Should log SecurityEvent with type=HEADER_SPOOFING_ATTEMPT
```

### 2. JWT Validation Test
```bash
# Invalid JWT - should return 401
curl -H "Authorization: Bearer invalid-token" \
     http://localhost:4000/api/crm/accounts

# Valid JWT - should return 200
curl -H "Authorization: Bearer $VALID_JWT" \
     http://localhost:4000/api/crm/accounts
```

### 3. Rate Limiting Test
```bash
# 6th auth attempt within 15min should return 429
for i in {1..6}; do
  curl -X POST http://localhost:4000/api/auth/login \
       -H "Content-Type: application/json" \
       -d '{"email":"test@example.com","password":"wrong"}'
done
```

### 4. Session Revocation Test
```bash
# 1. Login and get JWT
TOKEN=$(curl -X POST http://localhost:4000/api/auth/login ...)

# 2. Revoke session in database
psql -c "UPDATE sessions SET revoked_at = NOW() WHERE ..."

# 3. Try to use revoked token - should return 401
curl -H "Authorization: Bearer $TOKEN" \
     http://localhost:4000/api/crm/accounts
```

## Compliance Impact

### Standards Addressed
- **OWASP Top 10**: A07:2021 – Identification and Authentication Failures
- **CWE-290**: Authentication Bypass by Spoofing
- **SOC 2**: CC6.1 - Logical and Physical Access Controls
- **ISO 27001**: A.9.4.2 - Secure log-on procedures

### Audit Trail
All security events are logged to the `SecurityEvent` table with:
- Event type (HEADER_SPOOFING_ATTEMPT, etc.)
- IP address
- User ID (if authenticated)
- Request metadata (headers, path)
- Timestamp

Query recent security events:
```sql
SELECT type, COUNT(*) as count, MAX(timestamp) as last_seen
FROM "SecurityEvent"
WHERE timestamp > NOW() - INTERVAL '7 days'
GROUP BY type
ORDER BY count DESC;
```

## Performance Considerations

### In-Memory Rate Limiting
- **Memory Usage**: ~1KB per unique IP (100 req/min × 10 bytes/entry)
- **Scalability**: Suitable for single-node deployments up to 10K users
- **Cleanup**: Automatic every 60 seconds (no memory leak)

### JWT Validation Overhead
- **Database Queries**: 1 session lookup + 1 user lookup per request
- **Optimization**: Add Redis cache for session/user data
- **Estimated Latency**: +5-10ms per request

### Production Optimization
```typescript
// Redis cache for session validation
const sessionCache = new Redis(process.env.REDIS_URL);

async function getSession(sessionId: string) {
  const cached = await sessionCache.get(`session:${sessionId}`);
  if (cached) return JSON.parse(cached);
  
  const session = await prisma.session.findUnique({ ... });
  if (session) {
    await sessionCache.setex(`session:${sessionId}`, 300, JSON.stringify(session));
  }
  return session;
}
```

## Rollback Plan

If issues arise, revert these files:
1. `backend/src/middleware/auth.ts` (git revert)
2. `backend/src/middleware/rateLimit.ts` (delete)
3. `backend/src/app.ts` (restore old middleware chain)
4. `backend/prisma/schema.prisma` (remove SecurityEvent model)
5. Run: `pnpm prisma migrate dev --name remove_security_event`

## Future Enhancements

1. **Multi-Factor Authentication**: Add TOTP/SMS verification
2. **IP Whitelisting**: Restrict API access to known IP ranges
3. **JWT Refresh Tokens**: Implement short-lived access tokens + long-lived refresh tokens
4. **Anomaly Detection**: ML-based detection of unusual access patterns
5. **SIEM Integration**: Forward SecurityEvents to Splunk/ELK/Datadog
6. **WebAuthn**: Add passwordless authentication with FIDO2

## Related Documentation

- [Authentication Architecture](../guides/authentication.md)
- [Rate Limiting Strategy](../guides/rate-limiting.md)
- [Security Testing Guide](../testing/security-tests.md)
- [OWASP Testing Guide](https://owasp.org/www-project-web-security-testing-guide/)

## Sign-Off

- [x] Vulnerability eliminated (header spoofing removed)
- [x] SecurityEvent model created and generated
- [x] Rate limiting implemented (auth + API)
- [x] Application middleware updated
- [x] All TypeScript errors resolved
- [x] Documentation complete

**Implemented By**: GitHub Copilot (Claude Sonnet 4.5)  
**Completion Date**: 2024-12-24  
**Verified By**: Pending QA review
