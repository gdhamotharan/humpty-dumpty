# Daybooks Platform - Deployment & Integration Guide

**Version**: 1.0  
**Date**: December 28, 2025  
**Target**: Production Deployment

---

## Table of Contents

1. [Architecture Overview](#architecture-overview)
2. [Prerequisites](#prerequisites)
3. [Environment Setup](#environment-setup)
4. [Database Configuration](#database-configuration)
5. [Service Dependencies](#service-dependencies)
6. [Local Development](#local-development)
7. [Production Deployment](#production-deployment)
8. [Integration Points](#integration-points)
9. [Module Status](#module-status)
10. [Post-Deployment Checklist](#post-deployment-checklist)

---

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                        Daybooks Platform                           │
├─────────────────────────────────────────────────────────────────┤
│  Frontend (Next.js 14)          │  Backend (Express + tRPC)     │
│  - apps/web                     │  - backend/                   │
│  - apps/api (tRPC routers)      │  - Prisma ORM                 │
├─────────────────────────────────────────────────────────────────┤
│                    Python AI Agent Services                      │
│  - services/agent-orchestrator  (Main orchestrator)             │
│  - services/daybooksiq               (ML Forecasting)                │
│  - services/supply-chain-agent  (SCM AI)                        │
│  - services/field-service-agent (FSM AI)                        │
│  - services/print-server        (Label Printing)                │
│  - services/qa-agent            (QA Copilot)                    │
│  - services/data-cleaner        (Data Import/Cleaning)          │
├─────────────────────────────────────────────────────────────────┤
│                    Infrastructure                                │
│  - PostgreSQL 15+ (TimescaleDB optional)                        │
│  - Redis 7+ (Caching, Queues, Sessions)                         │
│  - S3/MinIO (File Storage)                                      │
└─────────────────────────────────────────────────────────────────┘
```

---

## Prerequisites

### Required Software

| Software | Version | Purpose |
|----------|---------|---------|
| Node.js | 20.x LTS | Runtime for web/backend |
| pnpm | 8.x+ | Package manager |
| Python | 3.11+ | AI agent services |
| PostgreSQL | 15+ | Primary database |
| Redis | 7+ | Cache, sessions, queues |
| Docker | 24+ | Containerization |
| Kubernetes | 1.28+ | Production orchestration |

### Optional Software

| Software | Purpose |
|----------|---------|
| TimescaleDB | Time-series optimization for telemetry |
| MinIO | S3-compatible storage for on-prem |
| Grafana | Monitoring dashboards |
| Prometheus | Metrics collection |

---

## Environment Setup

### 1. Clone and Install

```bash
git clone https://github.com/your-org/daybooks-pro.git
cd daybooks-pro
pnpm install
```

### 2. Environment Files

Create the following `.env` files:

#### Root `.env`
```env
# Database
DATABASE_URL="postgresql://user:password@localhost:5432/daybooks?schema=public"

# Redis
REDIS_URL="redis://localhost:6379"

# JWT/Auth
JWT_SECRET="generate-with-openssl-rand-base64-64"
JWT_EXPIRES_IN="7d"
SESSION_SECRET="generate-with-openssl-rand-base64-32"

# MFA
MFA_ISSUER="Daybooks Platform"
TOTP_WINDOW=1

# File Storage (S3 or MinIO)
S3_BUCKET="daybooks-uploads"
S3_REGION="us-east-1"
S3_ACCESS_KEY="your-access-key"
S3_SECRET_KEY="your-secret-key"
S3_ENDPOINT="https://s3.amazonaws.com"  # or MinIO endpoint

# Email (DaybooksMail)
EMAIL_PROVIDER="daybooksmail"  # primary
DAYBOOKS_EMAIL_API_KEY="em_pp4uwR1Z9tOjrdILu9DSWE54uSPBp6vbwwjrQg5f3qc"
DAYBOOKS_WEBHOOK_SECRET="your-webhook-secret"
EMAIL_FROM="noreply@daybooks.com"
EMAIL_FROM_NAME="Daybooks Platform"

# OpenAI (for AI agents)
OPENAI_API_KEY="sk-..."

# Agent Services
AGENT_ORCHESTRATOR_URL="http://localhost:8000"
ORUIQ_URL="http://localhost:8002"
PRINT_SERVER_URL="http://localhost:8085"
```

#### Backend `.env` (`backend/.env`)
```env
DATABASE_URL="postgresql://user:password@localhost:5432/daybooks?schema=public"
REDIS_URL="redis://localhost:6379"
DEFAULT_TENANT="demo"
REQUEST_LIMIT="10mb"
PORT=4000
NODE_ENV="development"
```

#### Web App `.env.local` (`apps/web/.env.local`)
```env
NEXT_PUBLIC_API_URL="http://localhost:4000"
NEXT_PUBLIC_TRPC_URL="http://localhost:3001"
NEXT_PUBLIC_WS_URL="ws://localhost:4000"
NEXTAUTH_URL="http://localhost:3000"
NEXTAUTH_SECRET="generate-with-openssl"
```

### 3. Generate Secrets

```bash
# Generate all production secrets
pnpm tsx scripts/generate-secrets.ts

# Or manually generate individual secrets
openssl rand -base64 64  # JWT_SECRET
openssl rand -base64 32  # SESSION_SECRET
```

---

## Database Configuration

### 1. Create Database

```sql
-- Connect as postgres superuser
CREATE DATABASE daybooks;
CREATE USER daybooks_app WITH ENCRYPTED PASSWORD 'your-password';
GRANT ALL PRIVILEGES ON DATABASE daybooks TO daybooks_app;

-- Enable extensions
\c daybooks
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";
CREATE EXTENSION IF NOT EXISTS "pg_trgm";
```

### 2. Run Migrations

```bash
cd backend

# Generate Prisma client
pnpm prisma generate

# Run migrations
pnpm prisma migrate deploy

# Seed initial data (development only)
pnpm prisma db seed
```

### 3. Schema Overview

The Prisma schema (`backend/prisma/schema.prisma`) contains ~180 tables across modules:

| Module | Table Prefix | Count |
|--------|--------------|-------|
| Core | Organization, User, Role | ~15 |
| CRM | Crm* | ~12 |
| Finance | Gl*, Budget*, Treasury* | ~25 |
| HCM | Hcm*, Employee* | ~35 |
| SCM | Scm*, Inventory* | ~30 |
| PLM | Plm* | ~15 |
| Commerce | Commerce* | ~25 |
| EHS | Ehs* | ~13 |
| Planning | Planning* | ~16 |
| FSM | Fs* | ~22 |
| QA | QA* | ~6 |

---

## Service Dependencies

### Redis Configuration

Redis is used for:
- Session storage
- API rate limiting
- Real-time WebSocket pub/sub
- Background job queues
- Caching

```bash
# Docker (development)
docker run -d --name redis -p 6379:6379 redis:7-alpine

# Production: Use Redis Cluster or managed Redis (AWS ElastiCache, etc.)
```

### Python AI Services

Each Python service runs independently:

```bash
# Agent Orchestrator (port 8000)
cd services/agent-orchestrator
pip install -r requirements.txt
uvicorn main:app --host 0.0.0.0 --port 8000

# DaybooksIQ Forecasting (port 8002)
cd services/daybooksiq
pip install -e ".[dev]"
uvicorn src.daybooksiq.main:app --host 0.0.0.0 --port 8002

# Print Server (port 8085)
cd services/print-server
pip install -r requirements.txt
uvicorn app.main:app --host 0.0.0.0 --port 8085

# Supply Chain Agent (port 8003)
cd services/supply-chain-agent
pip install -e .
uvicorn app.main:app --host 0.0.0.0 --port 8003
```

---

## Local Development

### Start All Services

```bash
# Terminal 1: Database + Redis (Docker)
docker-compose -f docker-compose.dev.yml up -d

# Terminal 2: Backend API
cd backend && pnpm dev

# Terminal 3: Web App
cd apps/web && pnpm dev

# Terminal 4: tRPC API
cd apps/api && pnpm dev

# Terminal 5: Agent Orchestrator
cd services/agent-orchestrator && uvicorn main:app --reload --port 8000
```

### Development URLs

| Service | URL |
|---------|-----|
| Web App | http://localhost:3000 |
| Backend API | http://localhost:4000 |
| tRPC API | http://localhost:3001 |
| Agent Orchestrator | http://localhost:8000 |
| API Docs (Swagger) | http://localhost:4000/api-docs |

### Default Credentials

```
Super Admin:
  Email: gdhamotharan@daybooks.com
  Password: (set in environment or generate)

Demo Tenant:
  Email: admin@demo.daybooks.com
  Password: demo123
```

---

## Production Deployment

### Option 1: Kubernetes (Recommended)

All K8s manifests are in `k8s/`:

```bash
# Create namespace
kubectl apply -f k8s/namespaces/

# Deploy secrets
kubectl apply -f k8s/security/

# Deploy StatefulSets (PostgreSQL, Redis)
kubectl apply -f k8s/statefulsets/

# Deploy applications
kubectl apply -f k8s/deployments/

# Configure ingress
kubectl apply -f k8s/ingress/

# Enable monitoring
kubectl apply -f k8s/monitoring/
```

### Option 2: Docker Compose

```bash
# Build all images
docker-compose build

# Start production stack
docker-compose -f docker-compose.yml up -d

# Scale services
docker-compose up -d --scale backend=3 --scale web=2
```

### Option 3: Cloud Run / Serverless

The web app can be deployed to Vercel:

```bash
cd apps/web
vercel --prod
```

Backend can deploy to Cloud Run:

```bash
cd backend
gcloud run deploy daybooks-backend --source .
```

---

## Integration Points

### API Endpoints (Backend)

| Endpoint | Method | Purpose |
|----------|--------|---------|
| `/api/auth/login` | POST | User authentication |
| `/api/auth/mfa/verify` | POST | MFA verification |
| `/api/crm/*` | CRUD | CRM module |
| `/api/finance/*` | CRUD | Finance/GL module |
| `/api/treasury/*` | CRUD | Treasury management |
| `/api/inventory/*` | CRUD | Inventory operations |
| `/api/warehouse/*` | CRUD | Warehouse management |
| `/api/production/*` | CRUD | Manufacturing |
| `/api/plm/*` | CRUD | Product lifecycle |
| `/api/commerce/*` | CRUD | E-commerce/B2B |
| `/api/ehs/*` | CRUD | Safety management |
| `/api/planning/*` | CRUD | Connected planning |
| `/api/fsm/*` | CRUD | Field service |
| `/health` | GET | Health check |
| `/livez` | GET | Liveness probe |
| `/readyz` | GET | Readiness probe |

### tRPC Routers (apps/api)

| Router | Purpose |
|--------|---------|
| `crm` | CRM operations (leads, accounts, opportunities) |
| `finance` | Financial transactions |
| `inventory` | Stock management |
| `production` | Work orders |

### WebSocket Events

```typescript
// Connect to WebSocket
const ws = new WebSocket('ws://localhost:4000');

// Events
ws.on('inventory:update', (data) => { /* real-time stock */ });
ws.on('production:status', (data) => { /* work order updates */ });
ws.on('alert:critical', (data) => { /* system alerts */ });
```

### AI Agent APIs

| Service | Endpoint | Purpose |
|---------|----------|---------|
| Orchestrator | POST `/chat` | Natural language queries |
| Orchestrator | POST `/agents/{type}/invoke` | Direct agent invocation |
| DaybooksIQ | POST `/forecast` | ML forecasting |
| DaybooksIQ | POST `/anomaly/detect` | Anomaly detection |
| Print Server | POST `/print` | Label printing |
| Print Server | GET `/printers` | Printer discovery |

---

## Module Status

### Production Ready ✅

| Module | Backend | Frontend | AI Agent |
|--------|---------|----------|----------|
| Authentication/MFA | ✅ | ✅ | N/A |
| CRM | ✅ | ✅ | ✅ |
| Treasury | ✅ | ✅ | ✅ |
| Inventory | ✅ | ✅ | ✅ |
| Warehouse | ✅ | ✅ | ✅ |
| Production | ✅ | ✅ | ✅ |
| Quality | ✅ | ✅ | ✅ |
| EHS | ✅ | ✅ | ✅ |
| PLM | ✅ | ✅ | ✅ |
| Commerce | ✅ | ✅ | ✅ |
| Planning Hub | ✅ | ✅ | ✅ |
| Field Service | ✅ | ✅ | ✅ |
| Print Server | ✅ | ✅ | N/A |

### Requires Configuration

| Item | Status | Notes |
|------|--------|-------|
| Email Provider | ⚠️ | Configure SendGrid/SES API keys |
| S3 Storage | ⚠️ | Configure bucket and credentials |
| OpenAI API | ⚠️ | Required for AI chat features |
| Stripe/Billing | ⚠️ | Configure for subscription billing |
| SSL Certificates | ⚠️ | Required for production |

### Not Yet Implemented

| Feature | Priority | Notes |
|---------|----------|-------|
| SAP RFC Integration | High | Package exists, needs config |
| Mobile App | Medium | Flutter scaffold exists |
| SSO (SAML/OIDC) | Medium | Auth0/Okta integration |
| Audit Log Export | Low | PDF/Excel export |

---

## Post-Deployment Checklist

### Security

- [ ] Change all default passwords
- [ ] Generate new JWT_SECRET and SESSION_SECRET
- [ ] Configure SSL/TLS certificates
- [ ] Set up WAF (Web Application Firewall)
- [ ] Enable rate limiting
- [ ] Configure CORS for production domains
- [ ] Set up audit logging

### Database

- [ ] Run all Prisma migrations
- [ ] Create production admin user
- [ ] Set up automated backups
- [ ] Configure connection pooling (PgBouncer)
- [ ] Set up read replicas if needed

### Monitoring

- [ ] Deploy Prometheus + Grafana stack
- [ ] Configure alerting rules
- [ ] Set up log aggregation (ELK/Loki)
- [ ] Configure APM (Application Performance Monitoring)
- [ ] Set up uptime monitoring

### Infrastructure

- [ ] Configure auto-scaling policies
- [ ] Set up CI/CD pipeline
- [ ] Configure DNS records
- [ ] Set up CDN for static assets
- [ ] Configure backup/disaster recovery

### Testing

- [ ] Run full test suite: `pnpm test`
- [ ] Run E2E tests: `pnpm test:e2e`
- [ ] Load test critical endpoints
- [ ] Security scan (OWASP ZAP)

---

## Support

### Documentation

- API Reference: `docs/api/README.md`
- Architecture: `docs/deployment/`
- Module Guides: `docs/guides/`

### Health Checks

```bash
# Backend health
curl http://localhost:4000/health

# Readiness
curl http://localhost:4000/readyz

# Agent orchestrator
curl http://localhost:8000/health
```

### Logs

```bash
# Docker logs
docker-compose logs -f backend

# K8s logs
kubectl logs -f deployment/daybooks-backend -n daybooks-pro
```

---

## Quick Reference Commands

```bash
# Install dependencies
pnpm install

# Generate Prisma client
cd backend && pnpm prisma generate

# Run migrations
cd backend && pnpm prisma migrate deploy

# Build all packages
pnpm turbo build

# Run tests
pnpm test

# Start development
pnpm dev

# Build Docker images
docker-compose build

# Deploy to K8s
kubectl apply -f k8s/
```

---

*Last updated: December 28, 2025*
