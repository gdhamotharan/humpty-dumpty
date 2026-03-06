---
id: authentication
title: Authentication
sidebar_position: 2
---

# Authentication

DAYBOOKS uses JWT-based authentication with tenant-scoped access control.

## Login

```bash
POST /api/auth/login
Content-Type: application/json

{
  "email": "admin@example.com",
  "password": "your-password"
}
```

Response:

```json
{
  "token": "eyJhbGciOiJIUzI1NiIs...",
  "refreshToken": "eyJhbGciOiJIUzI1NiIs...",
  "user": {
    "id": "user-123",
    "email": "admin@example.com",
    "role": "admin",
    "tenantId": "tenant-abc"
  }
}
```

## Using Tokens

Include the JWT in the `Authorization` header:

```bash
curl -H "Authorization: Bearer eyJhbGciOiJIUzI1NiIs..." \
  http://localhost:3001/api/crm/accounts
```

## Token Refresh

```bash
POST /api/auth/refresh
Content-Type: application/json

{
  "refreshToken": "eyJhbGciOiJIUzI1NiIs..."
}
```

## MFA

Multi-factor authentication is supported:

```bash
POST /api/auth/mfa/verify
Content-Type: application/json

{
  "token": "partial-jwt...",
  "code": "123456"
}
```

## API Keys

For service-to-service communication:

```bash
POST /api/auth/api-keys
Authorization: Bearer <admin-token>

{
  "name": "inventory-agent",
  "scopes": ["read:inventory", "write:inventory"]
}
```

Use API keys in the `X-API-Key` header:

```bash
curl -H "X-API-Key: daybooks_key_abc123..." \
  http://localhost:3001/api/inventory/levels
```

## Tenant Isolation

All requests are scoped to the authenticated user's tenant. Cross-tenant access is prevented at the middleware level.
