---
id: scm
title: SCM API
sidebar_position: 4
---

# SCM API

Advanced Supply Chain Management with demand planning, MRP, inventory optimization, and S&OP.

## Demand Planning

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/scm/demand-plans` | List demand plans |
| POST | `/api/scm/demand-plans` | Create demand plan |
| GET | `/api/scm/demand-plans/:id/items` | Plan line items |
| POST | `/api/scm/demand-plans/:id/generate-forecast` | AI forecast |

## Supply Planning (MRP)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/scm/supply-plans` | List supply plans |
| POST | `/api/scm/supply-plans` | Create supply plan |
| POST | `/api/scm/supply-plans/:id/run-mrp` | Execute MRP run |
| GET | `/api/scm/supply-plans/:id/planned-orders` | View planned orders |

### Lot Sizing Methods

- **L4L** — Lot-for-Lot
- **EOQ** — Economic Order Quantity
- **POQ** — Period Order Quantity
- **PPB** — Part Period Balancing
- **Fixed** — Fixed quantity

## Inventory Optimization

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/scm/inventory/policies` | List policies |
| POST | `/api/scm/inventory/policies` | Create policy |
| POST | `/api/scm/inventory/optimize` | Run optimization |
| POST | `/api/scm/inventory/abc-xyz` | ABC-XYZ analysis |

## S&OP

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/scm/sop/cycles` | List S&OP cycles |
| POST | `/api/scm/sop/cycles` | Create cycle |
| POST | `/api/scm/sop/meetings` | Schedule meeting |
| POST | `/api/scm/sop/decisions` | Record decision |

### S&OP Phases

`PLANNING` → `DEMAND_REVIEW` → `SUPPLY_REVIEW` → `EXECUTIVE` → `CLOSED`

## Control Tower

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/scm/control-tower/alerts` | Active alerts |
| GET | `/api/scm/control-tower/kpis` | KPI metrics |
| POST | `/api/scm/control-tower/atp` | ATP check |
| POST | `/api/scm/control-tower/ctp` | CTP check |
