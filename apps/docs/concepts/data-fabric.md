---
id: data-fabric
title: Data Fabric
sidebar_position: 2
---

# Data Fabric

The Data Fabric is a GraphQL Federation gateway built with Apollo Server v4 that provides a unified query interface for all operational data.

## Why Data Fabric?

Before the Data Fabric, each module directly accessed the Prisma ORM, leading to:
- Data inconsistency between modules
- No centralized schema governance
- Difficulty performing cross-module queries
- No real-time data synchronization

The Data Fabric solves this with a single GraphQL endpoint.

## Architecture

The gateway runs on port 4100 and federates subgraphs from the backend services:

```
Client → Data Fabric (:4100) → Prisma → PostgreSQL
```

## Usage

### Query

```graphql
query GetProducts($category: String!) {
  products(where: { category: { equals: $category } }) {
    id
    name
    price
    inventory {
      quantityOnHand
      warehouse
    }
  }
}
```

### Via Platform SDK

```typescript
const products = await platform.dataFabric.query(`
  query { products { id name price } }
`);
```

## Configuration

| Variable | Default | Description |
|----------|---------|-------------|
| `DATA_FABRIC_PORT` | `4100` | Gateway port |
| `DATABASE_URL` | — | PostgreSQL connection string |
| `REDIS_URL` | — | Redis for subscriptions |

See [ADR-001](/architecture/adr/001-data-fabric-graphql) for the design decision rationale.
