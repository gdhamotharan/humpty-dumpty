# DAYBOOKS Platform — Local Development Setup

Run the entire DAYBOOKS platform locally with all core services, 18 AI agents,
databases, and full observability — from a single command.

---

## Quick Start

```bash
# Linux / macOS
./scripts/platform up
./scripts/platform health

# Windows (PowerShell)
.\scripts\platform.ps1 up
.\scripts\platform.ps1 health
```

> First run pulls images and builds containers — allow 5–10 minutes.
> Subsequent starts take ~30 seconds.

---

## What's Included

### Core Services

| Service      | Host Port | Description                        |
| ------------ | --------- | ---------------------------------- |
| Backend API  | 4000      | Express REST API + Prisma          |
| Data Fabric  | 4100      | GraphQL Federation gateway         |
| UoM Engine   | 8099      | Unit-of-measure conversion service |
| Web App      | 3000      | Next.js frontend (hot-reload)      |

### AI Gateway & Agents (18 services)

| Service                       | Host Port |
| ----------------------------- | --------- |
| LiteLLM Gateway               | 4001      |
| Agent Orchestrator             | 8088      |
| DaybooksIQ Planning                 | 8005      |
| Inventory Agent                | 8014      |
| Production Agent               | 8087      |
| QA Agent                       | 8007      |
| HRM Agent                      | 8091      |
| Field Service Agent            | 8006      |
| Logistics Agent                | 8010      |
| Demand Agent                   | 8011      |
| Procurement Agent              | 8012      |
| Treasury Agent                 | 8013      |
| Decision Noise Agent           | 8015      |
| Manufacturing Agent            | 8016      |
| CRM Agent                      | 8017      |
| EHS Agent                      | 8018      |
| Print Server                   | 8085      |
| Data Cleaner                   | 8019      |
| Federation Agent               | 8020      |
| Predictive Maintenance Agent   | 8021      |

### Infrastructure

| Service    | Host Port     | Credentials    |
| ---------- | ------------- | -------------- |
| PostgreSQL | 5432          | daybooks / daybooks_dev_password |
| Redis      | 6379          | (no auth)      |
| RabbitMQ   | 5672 / 15672  | admin / admin  |
| Qdrant     | 6333 / 6334   | (no auth)      |

### Observability

| Service                  | Host Port | Credentials   |
| ------------------------ | --------- | ------------- |
| Grafana                  | 3001      | admin / admin |
| Prometheus               | 9090      | —             |
| Jaeger (traces)          | 16686     | —             |
| OTel Collector (gRPC)    | 4317      | —             |
| OTel Collector (HTTP)    | 4318      | —             |

---

## CLI Reference

| Command                               | Description                                 |
| ------------------------------------- | ------------------------------------------- |
| `./scripts/platform up`              | Start all services                          |
| `./scripts/platform core`            | Start core + observability only (no agents) |
| `./scripts/platform down`            | Stop all services                           |
| `./scripts/platform restart`         | Restart all services                        |
| `./scripts/platform build`           | Rebuild Docker images                       |
| `./scripts/platform clean`           | Stop + delete all volumes                   |
| `./scripts/platform ps`              | List running containers                     |
| `./scripts/platform logs [service]`  | Tail logs                                   |
| `./scripts/platform health`          | Check health of each service                |
| `./scripts/platform migrate`         | Run Prisma migrations in backend            |
| `./scripts/platform seed`            | Seed database with test data                |

On Windows, use `.\scripts\platform.ps1` instead.

---

## Development Workflow

### Hot-Reload Services (no restart needed)

- **Web App** — Next.js dev server with source bind-mounts
- **Backend API** — nodemon in dev mode

### Restart-Required Services

After changing Python agent code:

```bash
docker compose -f docker-compose.platform.yml -p daybooks-platform restart inventory-agent
```

### Database Migrations

```bash
./scripts/platform migrate   # apply pending migrations
./scripts/platform seed       # seed test data
```

### Starting Only What You Need

```bash
# Core services + observability (no AI agents)
./scripts/platform core

# Specific services
docker compose -f docker-compose.platform.yml -p daybooks-platform up -d \
  postgres redis backend data-fabric web
```

---

## Testing Endpoints

```bash
# Backend health
curl http://localhost:4000/health

# GraphQL query
curl -X POST http://localhost:4100/graphql \
  -H "Content-Type: application/json" \
  -H "X-Tenant-ID: demo" \
  -d '{"query": "{ __schema { types { name } } }"}'

# UoM conversion
curl -X POST http://localhost:8099/api/v1/convert \
  -H "Content-Type: application/json" \
  -d '{"from_unit": "KG", "to_unit": "LB", "value": 100}'
```

---

## Troubleshooting

### Port Conflicts

If a port is already in use, edit the host mapping in
`docker-compose.platform.yml`:

```yaml
ports:
  - "5433:5432"   # move Postgres host port to 5433
```

### Services Won't Start

```bash
# Check logs for the failing service
./scripts/platform logs <service-name>

# Rebuild from scratch
./scripts/platform clean
./scripts/platform build
./scripts/platform up
```

### Slow Performance

Recommended Docker Desktop settings:

| Resource | Minimum | Recommended |
| -------- | ------- | ----------- |
| CPUs     | 4       | 6+          |
| Memory   | 8 GB    | 12 GB+      |
| Swap     | 2 GB    | 4 GB        |
| Disk     | 40 GB   | 60 GB+      |

Use `./scripts/platform core` to skip AI agents if resources are tight.

---

## Architecture

```
┌──────────────────────────────────────────────────────┐
│                     daybooks-platform network             │
│                                                      │
│  ┌──────────┐  ┌───────────┐  ┌──────────────────┐  │
│  │ Web :3000│  │Backend    │  │ Data Fabric :4100│  │
│  │ (Next.js)│──│ API :4000 │──│ (GraphQL Fed)    │  │
│  └──────────┘  └─────┬─────┘  └──────────────────┘  │
│                      │                               │
│           ┌──────────┼──────────┐                    │
│           │          │          │                     │
│  ┌────────▼──┐ ┌─────▼────┐ ┌──▼───────┐            │
│  │ Postgres  │ │  Redis   │ │ RabbitMQ │            │
│  │   :5432   │ │  :6379   │ │  :5672   │            │
│  └───────────┘ └──────────┘ └──────────┘            │
│                                                      │
│  ┌─────────────┐  ┌────────┐  ┌──────────┐          │
│  │ LiteLLM     │  │ Qdrant │  │ UoM      │          │
│  │ :4001       │  │ :6333  │  │ Engine   │          │
│  └──────┬──────┘  └────────┘  │ :8099    │          │
│         │                     └──────────┘          │
│    ┌────┴──────────────────────────┐                 │
│    │   18 AI Agents (8005–8021)    │                 │
│    └───────────────────────────────┘                 │
│                                                      │
│  ┌──────────┐ ┌────────────┐ ┌───────┐ ┌─────────┐ │
│  │Prometheus│ │OTel Collect│ │Jaeger │ │ Grafana │ │
│  │  :9090   │ │ :4317/4318 │ │:16686 │ │  :3001  │ │
│  └──────────┘ └────────────┘ └───────┘ └─────────┘ │
└──────────────────────────────────────────────────────┘
```

---

## Production Deployment

This compose file is for **local development only**.

For production, see:
- Kubernetes manifests: `k8s/`
- Hetzner deployment: `deploy/hetzner/`
- CI/CD pipelines: `.github/workflows/`
