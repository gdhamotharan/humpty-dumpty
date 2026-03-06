---
id: docker-compose
title: Docker Compose
sidebar_position: 2
---

# Docker Compose Deployment

DAYBOOKS provides several Docker Compose configurations for different environments.

## Available Compose Files

| File | Purpose |
|------|---------|
| `docker-compose.dev.yml` | Development infrastructure (DB, Redis) |
| `docker-compose.yml` | Standard deployment |
| `docker-compose.agents.yml` | AI agent cluster |
| `docker-compose.platform.yml` | Full platform (28 services) |

## Development Setup

Start infrastructure only:

```bash
docker compose -f docker-compose.dev.yml up -d
```

Services started:
- PostgreSQL 16 on port 5432
- Redis 7 on port 6379
- RabbitMQ on port 5672 (management: 15672)
- Qdrant on port 6333

## Full Platform

Start everything:

```bash
docker compose -f docker-compose.platform.yml up -d
```

This includes:
- Backend API
- Web frontend
- Data Fabric gateway
- UoM Engine
- All AI agents
- Supporting infrastructure

## Environment Variables

Create a `.env` file:

```bash
DATABASE_URL=postgresql://postgres:postgres@db:5432/daybooks_prod
REDIS_URL=redis://redis:6379
JWT_SECRET=your-production-secret
NODE_ENV=production
```

## Scaling

```bash
# Scale AI agents
docker compose -f docker-compose.agents.yml up -d --scale inventory-agent=3
```
