---
id: overview
title: API Overview
sidebar_position: 1
---

# API Reference

DAYBOOKS exposes a comprehensive REST API and a GraphQL data-fabric gateway.

## Base URLs

| Service | URL | Protocol |
|---------|-----|----------|
| Backend API | `http://localhost:3001/api` | REST |
| Data Fabric | `http://localhost:4100/graphql` | GraphQL |
| UoM Engine | `http://localhost:8099` | REST |
| AI Agents | `http://localhost:808x` | REST |

## Authentication

All API requests require a JWT bearer token:

```bash
curl -H "Authorization: Bearer <token>" \
  http://localhost:3001/api/crm/accounts
```

See [Authentication](./authentication) for details on obtaining tokens.

## Response Format

All REST endpoints return JSON with consistent structure:

```json
// Success (single)
{
  "id": "abc-123",
  "name": "Acme Corp",
  "createdAt": "2024-01-15T10:30:00Z"
}

// Success (list)
[
  { "id": "abc-123", "name": "Acme Corp" },
  { "id": "def-456", "name": "Globex" }
]

// Error
{
  "error": "Validation failed",
  "details": [{ "field": "name", "message": "Required" }]
}
```

## Status Codes

| Code | Meaning |
|------|---------|
| 200 | Success |
| 201 | Created |
| 400 | Bad request / Validation error |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not found |
| 500 | Internal server error |

## Rate Limiting

- Default: 100 requests/minute per tenant
- AI agent endpoints: 30 requests/minute
- Authentication: 10 requests/minute

## Module APIs

- [CRM](./modules/crm) — Accounts, contacts, opportunities, leads
- [Commerce](./modules/commerce) — Catalog, orders, payments, B2B
- [PLM](./modules/plm) — Products, BOMs, change orders
- [SCM](./modules/scm) — Demand planning, supply planning, inventory
- [Treasury](./modules/treasury) — Cash management, forecasting

## AI Agent APIs

- [Agent Orchestrator](./agents/orchestrator) — Multi-agent coordination
- [Inventory Agent](./agents/inventory) — Stock optimization
- [Production Agent](./agents/production) — Manufacturing optimization
- [QA Agent](./agents/qa) — Quality assurance copilot
