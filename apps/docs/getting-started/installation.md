---
id: installation
title: Installation Guide
sidebar_position: 3
---

# Installation Guide

Detailed instructions for setting up the DAYBOOKS platform in different environments.

## System Requirements

### Development Machine

- **OS**: macOS, Linux, or Windows (WSL2 recommended)
- **RAM**: 16 GB minimum, 32 GB recommended
- **Disk**: 20 GB free space
- **CPU**: 4+ cores recommended

### Software Dependencies

```bash
# Node.js 20+
node --version   # v20.x.x

# pnpm 9+
pnpm --version   # 9.x.x

# Python 3.11+
python --version # 3.11.x

# Docker 24+
docker --version # 24.x.x
```

## Installation Steps

### 1. Clone the Repository

```bash
git clone https://github.com/daybooks/platform.git
cd platform
```

### 2. Install Node.js Dependencies

```bash
pnpm install
```

This installs dependencies for all workspaces:
- `apps/web` — Next.js frontend
- `backend` — Express API
- `packages/*` — Shared libraries
- `apps/docs` — Documentation site

### 3. Install Python Dependencies

```bash
python -m venv .venv
source .venv/bin/activate  # Linux/macOS
# .venv\Scripts\Activate.ps1  # Windows PowerShell

pip install -r agents-requirements.txt
```

### 4. Environment Variables

Copy the example environment file and configure:

```bash
cp .env.example .env
```

Required variables:

```bash
# Database
DATABASE_URL=postgresql://postgres:postgres@localhost:5432/daybooks_dev

# Redis
REDIS_URL=redis://localhost:6379

# Auth
JWT_SECRET=your-secret-key-change-in-production
NEXTAUTH_SECRET=your-nextauth-secret

# Services
DATA_FABRIC_URL=http://localhost:4100/graphql
UOM_ENGINE_URL=http://localhost:8099
```

### 5. Database Setup

```bash
cd backend

# Generate Prisma client
pnpm prisma generate

# Run migrations
pnpm prisma migrate dev

# Seed test data
pnpm prisma:seed
```

### 6. Verify Installation

```bash
# Run backend health check
curl http://localhost:3001/health

# Should return: { "status": "ok" }
```

## Docker-Based Setup

For a fully containerized setup:

```bash
docker compose -f docker-compose.platform.yml up -d
```

See [Docker Compose Deployment](../deployment/docker-compose) for details.

## Troubleshooting

### Common Issues

**Port already in use:**
```bash
# Find and kill the process
lsof -i :3000
kill -9 <PID>
```

**Prisma generate fails:**
```bash
# Clear and regenerate
rm -rf backend/generated
cd backend && pnpm prisma generate
```

**Python venv issues on Windows:**
```powershell
Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
.venv\Scripts\Activate.ps1
```

**pnpm install fails:**
```bash
pnpm store prune
rm -rf node_modules
pnpm install
```
