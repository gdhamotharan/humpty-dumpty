---
title: "ADR-003: Platform SDK Design"
sidebar_label: "003 - Platform SDK"
sidebar_position: 3
---

# ADR-003: Unified Platform SDK

<span className="badge badge--accepted">Accepted</span>

**Date:** 2024-12-01

## Status

Accepted

## Context

Every new module needs to integrate with core platform services: Data Fabric (GraphQL), UoM Engine (REST), telemetry, and authentication. Without a shared SDK, each module:

1. Re-implements HTTP clients for each service
2. Handles authentication tokens differently
3. Has inconsistent error handling and retry logic
4. Lacks standardized telemetry integration

Developers spend days wiring up boilerplate instead of building business logic.

## Decision

Create a **Platform SDK** (`@daybooks/platform-sdk` for TypeScript, `daybooks-shared` for Python) that provides unified clients for all core services.

### SDK Surface

```typescript
const platform = new PlatformClient({
  tenantId: 'demo',
  serviceName: 'my-module',
});

// Data Fabric
await platform.dataFabric.query(gql, vars);
await platform.dataFabric.mutate(gql, vars);
platform.dataFabric.subscribe(gql, vars, callback);

// UoM
await platform.uom.convert('KG', 'LB', 100);
await platform.uom.convertBatch(items);

// Telemetry
platform.telemetry.info('message', context);
platform.telemetry.metric('name', value, tags);

// Health
await platform.healthCheck();
```

### Design Principles

- **Zero config** with sensible defaults and environment variable support
- **Tree-shakeable** — only import what you use
- **Retry with backoff** on transient failures
- **Circuit breaker** to prevent cascade failures
- **TypeScript-first** with full type inference

## Consequences

### Positive

- New modules integrate with platform in minutes, not days
- Consistent error handling and retry logic across all modules
- Built-in telemetry correlation (trace IDs propagated automatically)
- Single place to update when service URLs or auth mechanisms change
- TypeScript types provide compile-time safety

### Negative

- SDK becomes a shared dependency — breaking changes affect all modules
- Overhead of maintaining SDK for two languages (TypeScript + Python)
- Modules become coupled to SDK version (mitigated by semver)

### Neutral

- Python SDK is a thinner wrapper (fewer features than TypeScript version)
- SDK doesn't replace direct HTTP calls for advanced use cases

## References

- [Platform SDK Development Guide](/development/platform-sdk)
- [Platform SDK API Reference](/api/platform-sdk)
- Implementation: `packages/platform-sdk/`
