---
title: "ADR-001: GraphQL Data Fabric"
sidebar_label: "001 - Data Fabric"
sidebar_position: 1
---

# ADR-001: GraphQL Data Fabric via Apollo Federation

<span className="badge badge--accepted">Accepted</span>

**Date:** 2024-11-01

## Status

Accepted

## Context

DAYBOOKS modules (CRM, Commerce, PLM, SCM, etc.) each manage their own data models. Frontend teams need a unified way to query data across modules without knowing which backend service owns which entity. Direct REST calls to individual services create tight coupling and N+1 query problems.

We needed a unified data layer that:

1. Provides a single endpoint for cross-module queries
2. Allows modules to extend each other's types (e.g., Commerce extending PLM Product with pricing)
3. Supports real-time subscriptions for dashboards
4. Maintains module autonomy (each team owns their subgraph)

## Decision

Adopt **Apollo Federation v2** as the GraphQL gateway pattern. Each module exposes a subgraph schema that the gateway composes into a supergraph.

### Architecture

```
Client → Apollo Gateway (port 4100) → Subgraph Router
                                     ├── Core Subgraph (4101)
                                     ├── Inventory Subgraph (4102)
                                     ├── Finance Subgraph (4103)
                                     └── Manufacturing Subgraph (4104)
```

### Key Design Choices

- **Federation v2** over v1 for `@shareable`, `@override`, and progressive migration
- **Managed Federation** for schema registry and safe composition checks
- **Subscriptions via WebSocket** (graphql-ws protocol) for real-time updates
- **DataLoader** pattern in every subgraph to avoid N+1 queries

## Consequences

### Positive

- Single GraphQL endpoint for all frontend queries
- Modules can independently deploy their subgraphs
- Type-safe cross-module references (e.g., `Product.inventory`)
- Real-time subscriptions enable live dashboards
- Schema-first approach enforces API contracts

### Negative

- Additional infrastructure complexity (gateway + subgraphs)
- Learning curve for teams unfamiliar with Federation directives
- Debugging distributed queries requires tracing tools
- Gateway becomes a potential single point of failure

### Neutral

- REST endpoints remain available for simple CRUD and external integrations
- Gateway adds ~5-15ms latency per request (acceptable for our SLAs)

## References

- [Apollo Federation v2 Docs](https://www.apollographql.com/docs/federation/)
- [Data Fabric Concept Guide](/concepts/data-fabric)
- Implementation: `apps/data-fabric/`
