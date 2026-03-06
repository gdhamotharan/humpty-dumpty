---
id: architecture
title: Platform Architecture
sidebar_position: 1
---

# Platform Architecture

DAYBOOKS is built as a modular monorepo with a microservices architecture for AI agents and a monolithic Express backend for core business logic.

## High-Level Architecture

```
                         ┌─────────────┐
                         │   Clients   │
                         │ (Browser /  │
                         │  Mobile)    │
                         └──────┬──────┘
                                │
               ┌────────────────┼────────────────┐
               │                │                │
        ┌──────▼──────┐  ┌─────▼──────┐  ┌──────▼──────┐
        │  Next.js    │  │  Express   │  │ Data Fabric │
        │  Frontend   │  │  Backend   │  │  (GraphQL)  │
        │  :3000      │  │  :3001     │  │  :4100      │
        └─────────────┘  └─────┬──────┘  └──────┬──────┘
                               │                │
                        ┌──────▼────────────────▼──────┐
                        │         Prisma ORM           │
                        │      (569+ Models)           │
                        └──────────────┬───────────────┘
                                       │
                        ┌──────────────▼───────────────┐
                        │   PostgreSQL + Redis + Qdrant│
                        └──────────────────────────────┘
               ┌───────────────────────────────────────┐
               │       AI Agent Cluster (Python)       │
               │  27 FastAPI services on ports 8080+   │
               └───────────────────────────────────────┘
```

## Monorepo Structure

```
daybooks-pro/
├── apps/
│   ├── web/            # Next.js 14 frontend
│   ├── docs/           # Docusaurus documentation
│   ├── data-fabric/    # GraphQL Federation gateway
│   └── mobile-scanner/ # Flutter mobile app
├── backend/            # Express + Prisma API
│   ├── prisma/         # Schema + migrations
│   └── src/
│       ├── routes/     # 80+ route files
│       ├── services/   # Business logic
│       └── middleware/  # Auth, tracing, security
├── packages/           # Shared libraries
│   ├── ui/             # React component library
│   ├── platform-sdk/   # Unified client SDK
│   └── plm/, hcm-advanced/, supply-chain/, ...
├── services/           # Python AI agents
│   ├── inventory-agent/
│   ├── production-agent/
│   └── ... (27 total)
└── deploy/             # Infrastructure configs
    ├── hetzner/
    └── k8s/
```

## Key Design Principles

1. **API-First** — All functionality exposed via REST or GraphQL
2. **Multi-Tenant by Default** — Every request scoped to a tenant via `X-Tenant-ID`
3. **AI-Native** — AI agents built as first-class citizens, not add-ons
4. **Type-Safe** — TypeScript + Zod on backend, Pydantic on Python services
5. **Observable** — OpenTelemetry tracing, structured logging, Prometheus metrics
