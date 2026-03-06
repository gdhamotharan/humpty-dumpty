---
id: quick-start
title: Quick Start
sidebar_position: 2
---

# Quick Start

Get the DAYBOOKS platform running locally in under 5 minutes.

## Prerequisites

| Tool | Version | Install |
|------|---------|---------|
| Node.js | 20+ | [nodejs.org](https://nodejs.org) |
| pnpm | 9+ | `corepack enable pnpm` |
| Python | 3.11+ | [python.org](https://python.org) |
| Docker | 24+ | [docker.com](https://docker.com) |
| PostgreSQL | 16+ | Via Docker or native |

## 1. Clone & Install

```bash
git clone https://github.com/daybooks/platform.git
cd platform
pnpm install
```

## 2. Start Infrastructure

```bash
docker compose -f docker-compose.dev.yml up -d
```

This starts PostgreSQL, Redis, RabbitMQ, and Qdrant.

## 3. Setup Database

```bash
cd backend
pnpm prisma generate
pnpm prisma migrate dev
pnpm prisma:seed
```

## 4. Start the Platform

```bash
# Terminal 1 — Backend API
cd backend && pnpm dev

# Terminal 2 — Web Frontend
pnpm --filter web dev

# Terminal 3 — AI Agents (optional)
cd services/inventory-agent && uvicorn app.main:app --port 8081
```

## 5. Open the App

| Service | URL |
|---------|-----|
| Web app | http://localhost:3000 |
| Backend API | http://localhost:3001 |
| Data Fabric | http://localhost:4100/graphql |
| UoM Engine | http://localhost:8099/docs |

## What's Next?

- [Installation Guide](./installation) — Detailed setup for all environments
- [Create Your First Module](./first-module) — Build a custom module
- [Platform SDK](../development/platform-sdk) — Client library reference
