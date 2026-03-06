---
id: overview
title: Architecture Overview
sidebar_position: 1
---

# Architecture Overview

DAYBOOKS is a modular, AI-native enterprise platform designed to replace legacy ERP systems.

## System Architecture

```
┌─────────────────────────────────────────────────────┐
│                 Web Frontend (Next.js)              │
│              apps/web — Port 3000                    │
└────────────────────────┬────────────────────────────┘
                         │
          ┌──────────────┼──────────────┐
          ▼              ▼              ▼
┌────────────────┐ ┌───────────┐ ┌──────────────┐
│ Backend API    │ │ Data      │ │ AI Agent     │
│ Express+Prisma │ │ Fabric    │ │ Orchestrator │
│ Port 3001      │ │ Port 4100 │ │ Port 8080    │
└───────┬────────┘ └─────┬─────┘ └──────┬───────┘
        │                │              │
        ▼                ▼              ▼
┌────────────────┐ ┌───────────┐ ┌──────────────┐
│ PostgreSQL 16  │ │ Redis 7   │ │ AI Agents    │
│ TimescaleDB    │ │ Cache +   │ │ Ports 8081-  │
│                │ │ PubSub    │ │         8094 │
└────────────────┘ └───────────┘ └──────────────┘
```

## Design Principles

1. **API-First** — Every feature is accessible via REST or GraphQL
2. **Multi-Tenant** — Row-level tenant isolation on every table
3. **AI-Native** — AI agents are first-class citizens, not bolt-ons
4. **Type-Safe** — Zod validation on API boundaries, Prisma for DB
5. **Observable** — OpenTelemetry traces, structured logs, Prometheus metrics
6. **Modular** — Each domain (CRM, PLM, SCM) is a self-contained module

## Technology Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Next.js 15, React 19, Tailwind CSS, shadcn/ui |
| Backend | Express 4, Prisma 6, TypeScript 5 |
| AI Agents | Python 3.11, FastAPI, scikit-learn |
| Database | PostgreSQL 16 + TimescaleDB |
| Cache | Redis 7 |
| Message Queue | RabbitMQ |
| Monitoring | Prometheus, Grafana, OpenTelemetry |
| CI/CD | GitHub Actions |
| Container | Docker, Kubernetes |

## Monorepo Structure

```
daybooks-pro/
├── apps/               # Deployable applications
│   ├── web/            # Next.js frontend
│   ├── api/            # Standalone API (optional)
│   └── docs/           # Documentation portal
├── backend/            # Express API + Prisma
│   ├── prisma/         # Schema + migrations
│   ├── src/routes/     # REST endpoints
│   └── src/services/   # Business logic
├── packages/           # Shared libraries
│   ├── ui/             # Component library
│   ├── platform-sdk/   # Platform client SDK
│   └── types/          # Shared TypeScript types
├── services/           # Python AI agents
│   ├── inventory-agent/
│   ├── production-agent/
│   └── qa-agent/
└── config/             # Shared configuration
```
