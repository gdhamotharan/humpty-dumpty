---
id: security
title: Security Architecture
sidebar_position: 4
---

# Security Architecture

DAYBOOKS implements defense-in-depth security across all layers.

## Authentication

- JWT + Refresh Token (short-lived access, long-lived refresh)
- MFA support (TOTP-based)
- API key authentication for service-to-service
- Session tracking in Redis

## Authorization

- Role-Based Access Control (RBAC)
- Roles: `super_admin`, `admin`, `manager`, `user`, `viewer`
- Custom permissions per module

## Data Security

### Tenant Isolation

Row-level tenant isolation on every database table. Prisma middleware enforces tenant filtering on all queries — cross-tenant data access is impossible.

### Encryption

- **In transit**: TLS 1.3 for all connections
- **At rest**: PostgreSQL encryption, encrypted backups
- **Secrets**: Environment variables, never in code

### Input Validation

All API inputs are validated with Zod (TypeScript) or Pydantic (Python):

```typescript
const schema = z.object({
  name: z.string().min(1).max(255),
  email: z.string().email(),
  amount: z.number().positive(),
});
```

## HTTP Security Headers

Configured via Helmet middleware:

| Header | Value |
|--------|-------|
| Content-Security-Policy | Strict CSP directives |
| X-Frame-Options | DENY |
| X-Content-Type-Options | nosniff |
| Strict-Transport-Security | max-age=31536000 |
| Referrer-Policy | strict-origin-when-cross-origin |
| Permissions-Policy | Restrictive feature policy |

## Audit Logging

All security-sensitive operations are logged:

- Authentication events (login, logout, MFA)
- Data modifications (create, update, delete)
- Administrative actions (role changes, tenant management)
- Tamper-evident hash chain for compliance (SOX, GDPR)

## CI/CD Security

- Daily vulnerability scans (Trivy, Semgrep, Gitleaks)
- Dependency auditing (`pnpm audit`, `pip-audit`)
- CodeQL static analysis
- License compliance checks
