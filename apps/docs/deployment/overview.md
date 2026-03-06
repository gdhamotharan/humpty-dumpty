---
id: overview
title: Deployment Overview
sidebar_position: 1
---

# Deployment Overview

DAYBOOKS supports multiple deployment targets for different stages and team sizes.

## Deployment Options

| Method | Best For | Infrastructure |
|--------|----------|---------------|
| Docker Compose | Development, small teams | Single server |
| Hetzner Bare-Metal | Production (current) | 4-server cluster |
| Kubernetes (GKE) | Enterprise scale | Google Cloud |

## Current Production Setup

DAYBOOKS runs on a 4-server Hetzner cluster:

| Server | IP | Role |
|--------|-----|------|
| `daybooks-app` | 65.108.233.222 | Nginx + Next.js + Express |
| `daybooks-db` | 65.21.139.182 | PostgreSQL + Redis + RabbitMQ + MinIO |
| `daybooks-ai` | 95.217.197.163 | LiteLLM + AI Agents |
| `daybooks-ops` | 95.216.33.160 | Monitoring + Backup |

## Deployment Flow

```
Git Push → GitHub Actions → Build Images → Push to GHCR → Deploy via SSH
```

## Quick Commands

```bash
# Deploy to staging
git push origin main

# Deploy to production (manual)
gh workflow run deploy-hetzner.yml -f target=production

# Rollback
gh workflow run deploy-hetzner.yml -f target=rollback -f version=<tag>
```

## Next Steps

- [Docker Compose](./docker-compose) — Local and single-server setup
- [Kubernetes](./kubernetes) — GKE deployment guide
- [Production](./production) — Production hardening checklist
