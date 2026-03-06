---
id: platform-sdk
title: Platform SDK
sidebar_position: 2
---

# Platform SDK

The Platform SDK provides unified clients for all DAYBOOKS core services.

## Installation

```bash
# TypeScript/JavaScript
pnpm add @daybooks/platform-sdk

# Python
pip install daybooks-shared
```

## Quick Start

### TypeScript

```typescript
import { PlatformClient } from '@daybooks/platform-sdk';

const platform = new PlatformClient({
  tenantId: 'your-tenant-id',
  serviceName: 'my-service',
  apiKey: 'your-api-key',
});

// Data Fabric (GraphQL)
const products = await platform.dataFabric.query(`
  query { products { id name price } }
`);

// UoM conversion
const pounds = await platform.uom.convert('KG', 'LB', 100);

// Telemetry
platform.telemetry.info('Processing order', { orderId: '123' });
```

### Python

```python
from daybooks_shared.platform_sdk import PlatformClient

platform = PlatformClient(
    tenant_id="your-tenant-id",
    service_name="my-service",
)

# Convert units
result = await platform.uom.convert("KG", "LB", 100)

# Log events
platform.telemetry.info("Processing order", order_id="123")
```

## Services

### Data Fabric Client

```typescript
// Query
const data = await platform.dataFabric.query(`
  query GetOrder($id: ID!) {
    order(id: $id) {
      id
      status
      items { productId quantity }
    }
  }
`, { id: 'order-123' });

// Mutation
const created = await platform.dataFabric.mutate(`
  mutation CreateProduct($data: ProductCreateInput!) {
    createProduct(data: $data) { id name }
  }
`, { data: { name: 'Widget', price: 9.99 } });

// Subscription
platform.dataFabric.subscribe(
  `subscription OnProductChanged($id: ID!) {
    productChanged(id: $id) { id inventory { quantityOnHand } }
  }`,
  { id: 'prod-123' },
  (data) => console.log('Updated:', data)
);
```

### UoM Client

```typescript
// Single conversion
const result = await platform.uom.convert('KG', 'LB', 100);
// → 220.462

// Batch conversions
const results = await platform.uom.convertBatch([
  { from_unit: 'KG', to_unit: 'LB', value: 100 },
  { from_unit: 'M',  to_unit: 'FT', value: 10 },
]);

// Get conversion factor
const factor = await platform.uom.getConversionFactor('KG', 'LB');
// → 2.20462

// List units by category
const units = await platform.uom.listUnits('weight');
```

### Telemetry Client

```typescript
platform.telemetry.info('User logged in', { userId: '123' });
platform.telemetry.error('Payment failed', error, { orderId: '456' });
platform.telemetry.metric('api_latency_ms', 245, { endpoint: '/orders' });
```

## Configuration

```typescript
const platform = new PlatformClient({
  tenantId: 'demo',
  serviceName: 'my-module',
  // Custom URLs (defaults shown)
  dataFabricUrl: 'http://localhost:4100/graphql',
  uomEngineUrl: 'http://localhost:8099',
  // Auth
  apiKey: 'your-api-key',
  // Environment
  environment: 'development',
});
```

### Environment Variables

```bash
TENANT_ID=your-tenant-id
SERVICE_NAME=your-service-name
DATA_FABRIC_URL=http://data-fabric:4100/graphql
UOM_ENGINE_URL=http://uom-engine:8099
API_KEY=your-api-key
```

## Health Check

```typescript
const health = await platform.healthCheck();
// { dataFabric: true, uom: true, auth: true, telemetry: true }
```

## Error Handling

```typescript
import { UomError } from '@daybooks/platform-sdk';

try {
  await platform.uom.convert('INVALID', 'LB', 100);
} catch (error) {
  if (error instanceof UomError) {
    console.error('UoM conversion failed:', error.message);
  }
}
```
