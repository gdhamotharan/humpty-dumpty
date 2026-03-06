---
id: data-fabric
title: Data Fabric API
sidebar_position: 3
---

# Data Fabric API

The Data Fabric provides a unified GraphQL gateway across all DAYBOOKS modules via Apollo Federation.

## Endpoint

```
POST http://localhost:4100/graphql
```

## Example Queries

### Products

```graphql
query GetProducts($limit: Int, $offset: Int) {
  products(limit: $limit, offset: $offset) {
    id
    name
    sku
    price
    inventory {
      quantityOnHand
      warehouseId
    }
  }
}
```

### Orders with Items

```graphql
query GetOrder($id: ID!) {
  order(id: $id) {
    id
    status
    customer { name email }
    items {
      product { name sku }
      quantity
      unitPrice
    }
    total
  }
}
```

### Mutations

```graphql
mutation CreateProduct($data: ProductCreateInput!) {
  createProduct(data: $data) {
    id
    name
    sku
  }
}
```

## Subscriptions

Real-time updates via WebSocket:

```graphql
subscription OnInventoryChanged($warehouseId: ID) {
  inventoryChanged(warehouseId: $warehouseId) {
    productId
    quantityOnHand
    quantityReserved
    updatedAt
  }
}
```

## Federation

The gateway composes schemas from multiple subgraphs:

| Subgraph | Port | Types |
|----------|------|-------|
| Core | 4101 | Product, Order, Customer |
| Inventory | 4102 | InventoryLevel, Warehouse |
| Finance | 4103 | Invoice, Payment, GLEntry |
| Manufacturing | 4104 | WorkOrder, BOM, Routing |

Each subgraph contributes its types and extends shared entities using Apollo Federation directives.
