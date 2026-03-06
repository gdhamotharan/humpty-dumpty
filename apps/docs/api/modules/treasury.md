---
id: treasury
title: Treasury API
sidebar_position: 5
---

# Treasury API

Treasury management with cash positioning, forecasting, payment batches, and bank reconciliation.

## Cash Positions

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/treasury/positions` | Current cash positions |
| GET | `/api/treasury/positions/history` | Historical positions |

## 13-Week Forecast

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/treasury/forecast/13-week` | Generate forecast |
| GET | `/api/treasury/forecast/13-week` | List forecasts |
| GET | `/api/treasury/forecast/13-week/:id` | Forecast detail |

### Forecast Methods

- **ML** — Machine learning model
- **STATISTICAL** — Time-series decomposition
- **HISTORICAL** — Historical pattern matching
- **DIRECT** — Manual entry

### Scenarios

`BASE` | `OPTIMISTIC` | `PESSIMISTIC` | `STRESS`

## Payment Batches

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/treasury/payment-batches` | List batches |
| POST | `/api/treasury/payment-batches` | Create batch |
| POST | `/api/treasury/payment-batches/:id/submit` | Submit for processing |
| GET | `/api/treasury/payment-batches/:id/ach-file` | Download NACHA file |

### Batch Statuses

`DRAFT` → `SUBMITTED` → `PROCESSING` → `COMPLETED` / `FAILED`

## Bank Reconciliation

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/treasury/reconciliations` | Create reconciliation |
| POST | `/api/treasury/reconciliations/:id/auto-reconcile` | Auto-match |
| POST | `/api/treasury/reconciliations/:id/complete` | Complete |
| POST | `/api/treasury/reconciliations/:id/approve` | Approve |

## CFO Dashboard

```bash
GET /api/treasury/cfo-dashboard
```

Returns unified view: cash positions, forecast summary, payment status, reconciliation metrics.
