---
id: platform-sdk
title: Platform SDK API
sidebar_position: 5
---

# Platform SDK API

The `@daybooks/platform-sdk` package provides typed clients for all platform services.

## Installation

```bash
pnpm add @daybooks/platform-sdk
```

## Client Initialization

```typescript
import { PlatformClient } from '@daybooks/platform-sdk';

const client = new PlatformClient({
  tenantId: process.env.TENANT_ID!,
  serviceName: 'my-service',
  dataFabricUrl: process.env.DATA_FABRIC_URL,
  uomEngineUrl: process.env.UOM_ENGINE_URL,
});
```

## Methods

### `dataFabric.query(query, variables?)`

Execute a GraphQL query against the Data Fabric gateway.

### `dataFabric.mutate(mutation, variables?)`

Execute a GraphQL mutation.

### `dataFabric.subscribe(subscription, variables?, callback)`

Subscribe to real-time GraphQL events.

### `uom.convert(fromUnit, toUnit, value)`

Convert a single value between units.

### `uom.convertBatch(conversions[])`

Batch-convert multiple values.

### `uom.listUnits(category?)`

List available units, optionally filtered by category.

### `telemetry.info(message, context?)`

Log an informational message with optional context.

### `telemetry.error(message, error, context?)`

Log an error with stack trace and context.

### `telemetry.metric(name, value, tags?)`

Emit a metric for monitoring.

### `healthCheck()`

Check connectivity to all platform services.

## Full Reference

See the [Platform SDK development guide](/development/platform-sdk) for detailed usage and examples.
