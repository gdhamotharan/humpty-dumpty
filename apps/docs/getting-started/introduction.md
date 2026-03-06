---
id: introduction
title: Introduction
sidebar_position: 1
slug: /getting-started/introduction
---

# DAYBOOKS Platform Documentation

Welcome to the DAYBOOKS Platform developer documentation. This guide covers everything you need to understand, build, and deploy modules on the DAYBOOKS enterprise operations platform.

## What is DAYBOOKS?

DAYBOOKS is a modern, cloud-native enterprise operations platform that provides:

- **Unified Data Fabric** — Single GraphQL gateway for all operational data
- **AI-Powered Agents** — 27+ specialized Python FastAPI microservices
- **Low-Code Development** — Build custom apps with DAYBOOKS Forge workflow builder
- **Multi-Tenancy** — Secure, isolated tenant environments with row-level security
- **Real-Time Analytics** — Embedded dashboards across 50+ modules

## Platform Architecture

```
┌───────────────────────────────────────────────────────────┐
│                    DAYBOOKS Platform                         │
├────────────────────────┬──────────────────────────────────┤
│  Frontend (Next.js)    │  50+ Dashboard Modules           │
├────────────────────────┼──────────────────────────────────┤
│  Backend (Express)     │  800+ REST API Endpoints         │
├────────────────────────┼──────────────────────────────────┤
│  Data Fabric (GraphQL) │  Apollo Federation Gateway       │
├────────────────────────┼──────────────────────────────────┤
│  AI Agents (Python)    │  27 FastAPI Microservices        │
├────────────────────────┼──────────────────────────────────┤
│  Databases             │  PostgreSQL · Redis · Qdrant     │
└────────────────────────┴──────────────────────────────────┘
```

## Quick Links

| Resource | Description |
|----------|-------------|
| [Quick Start](./quick-start) | Get up and running in 5 minutes |
| [Platform SDK](../development/platform-sdk) | Unified TypeScript + Python client |
| [API Reference](../api/overview) | Complete REST & GraphQL docs |
| [Architecture](../architecture/overview) | System design and patterns |
| [ADRs](/adr) | Architectural decision records |

## Core Services

### Data Fabric

GraphQL Federation gateway providing unified access to all data:

```graphql
query {
  products(where: { category: { equals: "ELECTRONICS" } }) {
    id
    name
    inventory { quantityOnHand }
  }
}
```

### UoM Engine

Centralized unit conversion service (FastAPI on port 8099):

```bash
curl -X POST http://localhost:8099/api/v1/convert \
  -H "Content-Type: application/json" \
  -d '{"from_unit": "KG", "to_unit": "LB", "value": 100}'
```

### Platform SDK

Unified client for all services:

```typescript
import { PlatformClient } from '@daybooks/platform-sdk';

const platform = new PlatformClient({
  tenantId: 'demo',
  serviceName: 'my-module',
});

const result = await platform.uom.convert('KG', 'LB', 100);
// → 220.462
```

## Development Workflow

1. **Setup** — Install dependencies and start the platform locally
2. **Develop** — Build your module using the Platform SDK
3. **Test** — Run unit and integration tests via the CI template
4. **Deploy** — Push to Git; the golden-path CI/CD handles the rest

## Support

- **Slack**: `#platform-dev`
- **GitHub Issues**: [daybooks/platform/issues](https://github.com/daybooks/platform/issues)
- **Email**: dev-support@daybooks.com
