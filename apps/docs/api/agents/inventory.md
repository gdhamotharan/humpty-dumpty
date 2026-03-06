---
id: inventory
title: Inventory Agent API
sidebar_position: 2
---

# Inventory Agent API

AI-powered inventory optimization agent.

## Endpoint

```
http://localhost:8081
```

## Optimize Stock Levels

```bash
POST /optimize
Content-Type: application/json

{
  "warehouse_id": "WH-001",
  "horizon_days": 30,
  "service_level": 0.95
}
```

## Demand Forecast

```bash
POST /forecast
Content-Type: application/json

{
  "sku": "SKU-001",
  "periods": 12,
  "method": "ensemble"
}
```

## Reorder Recommendations

```bash
POST /reorder
Content-Type: application/json

{
  "warehouse_id": "WH-001",
  "include_safety_stock": true
}
```

## Health

```bash
GET /health
```

Returns `{ "status": "ok", "service": "inventory-agent" }`.
