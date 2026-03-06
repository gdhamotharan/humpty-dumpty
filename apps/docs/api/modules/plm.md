---
id: plm
title: PLM API
sidebar_position: 3
---

# PLM API

Product Lifecycle Management covering products, BOMs, change orders, and compliance.

## Products

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/plm/products` | List products |
| POST | `/api/plm/products` | Create product |
| GET | `/api/plm/products/:id` | Get product |
| PUT | `/api/plm/products/:id` | Update product |

### Lifecycle Phases

`CONCEPT` → `DESIGN` → `PROTOTYPE` → `PILOT` → `PRODUCTION` → `DECLINE` → `END_OF_LIFE`

## BOMs (Bill of Materials)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/plm/boms` | List BOMs |
| POST | `/api/plm/boms` | Create BOM |
| GET | `/api/plm/boms/:id` | Get BOM |
| GET | `/api/plm/boms/:id/expanded` | Multi-level BOM tree |
| GET | `/api/plm/boms/:id/cost-rollup` | Cost rollup |
| POST | `/api/plm/boms/where-used` | Where-used analysis |
| POST | `/api/plm/boms/compare` | Compare two BOMs |

## Change Orders

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/plm/changes` | List change orders |
| POST | `/api/plm/changes` | Create change order |
| POST | `/api/plm/changes/:id/submit` | Submit for approval |
| POST | `/api/plm/changes/:id/approve` | Approve change |
| POST | `/api/plm/changes/:id/reject` | Reject change |
| POST | `/api/plm/changes/:id/implement` | Implement change |

### Change Order Workflow

`DRAFT` → `SUBMITTED` → `APPROVED` → `IMPLEMENTED` / `REJECTED`

## Documents

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/api/plm/documents` | List documents |
| POST | `/api/plm/documents` | Upload document |
| GET | `/api/plm/documents/:id/revisions` | Revision history |

## AI Insights

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/plm/innovation/score` | Score innovation idea |
| POST | `/api/plm/changes/:id/impact` | AI impact analysis |
| POST | `/api/plm/boms/:id/optimize` | AI BOM optimization |
