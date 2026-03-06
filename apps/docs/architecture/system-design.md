---
id: system-design
title: System Design
sidebar_position: 2
---

# System Design

This document covers key system design decisions in the DAYBOOKS platform.

## Request Flow

```
Client → Nginx → Next.js (SSR/API routes) → Express Backend → Prisma → PostgreSQL
                                           ↘ Redis (cache/sessions)
                                           ↘ AI Agent (via HTTP)
```

## Multi-Tenancy

Every database table includes a `tenantId` column. Prisma middleware automatically filters all queries by the authenticated tenant:

```typescript
prisma.$use(async (params, next) => {
  if (params.args.where) {
    params.args.where.tenantId = currentTenantId;
  }
  return next(params);
});
```

## Authentication Flow

```
Login → Validate Credentials → Issue JWT (15min) + Refresh Token (7d)
     → Redis Session Store → Audit Log Entry
```

## AI Agent Communication

Agents communicate via HTTP with the backend:

```
Backend → POST http://agent:808x/endpoint → Agent processes → Response
```

For long-running tasks, the orchestrator uses a task queue:

```
Backend → RabbitMQ → Agent Worker → Redis (result) → WebSocket (notification)
```

## Data Model

The Prisma schema contains ~200+ models organized by domain:

| Domain | Models | Examples |
|--------|--------|---------|
| Core | ~15 | Organization, User, Role |
| CRM | ~10 | Account, Contact, Opportunity |
| Commerce | ~25 | Product, Order, Payment |
| PLM | ~15 | PlmProduct, PlmBom, PlmChangeOrder |
| SCM | ~30 | DemandPlan, SupplyPlan, InventoryPolicy |
| Treasury | ~10 | BankAccount, CashPosition, Forecast |
| HCM | ~35 | Employee, Requisition, PerformanceReview |
| EHS | ~13 | Incident, Inspection, Hazard |
| FSM | ~22 | WorkOrder, Technician, IoTDevice |
| Planning | ~16 | PlanningModel, Cube, Scenario |

## Scalability

| Component | Scaling Strategy |
|-----------|-----------------|
| Backend API | Horizontal (multiple instances behind LB) |
| AI Agents | Horizontal (independent containers) |
| PostgreSQL | Vertical + read replicas |
| Redis | Vertical + cluster mode |
| Frontend | CDN + Edge rendering |
