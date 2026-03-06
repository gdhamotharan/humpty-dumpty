---
id: production
title: Production Checklist
sidebar_position: 4
---

# Production Deployment Checklist

Use this checklist before deploying DAYBOOKS to production.

## Security

- [ ] JWT_SECRET is a strong random string (32+ characters)
- [ ] Database password changed from default
- [ ] HTTPS/TLS configured with valid certificate
- [ ] Rate limiting enabled on API endpoints
- [ ] CORS configured for allowed origins only
- [ ] Helmet security headers enabled
- [ ] Input validation on all endpoints (Zod/Pydantic)
- [ ] No secrets in source code or logs

## Database

- [ ] PostgreSQL configured with connection pooling (PgBouncer)
- [ ] Automated backups configured (daily + WAL archiving)
- [ ] Point-in-time recovery tested
- [ ] Prisma migrations applied (`prisma migrate deploy`)
- [ ] Database monitoring enabled
- [ ] Connection limits configured

## Infrastructure

- [ ] Container resource limits set (CPU + Memory)
- [ ] Health checks configured for all services
- [ ] Load balancer configured with SSL termination
- [ ] DNS records pointing to production endpoints
- [ ] Firewall rules restrict database access

## Observability

- [ ] Structured logging to stdout (JSON format)
- [ ] Application metrics exposed (Prometheus/StatsD)
- [ ] Distributed tracing enabled (OpenTelemetry)
- [ ] Error alerting configured (Slack/PagerDuty)
- [ ] Grafana dashboards deployed

## Deployment

- [ ] CI/CD pipeline tested end-to-end
- [ ] Rollback procedure documented and tested
- [ ] Blue/green or rolling deployment strategy
- [ ] Smoke tests pass after deploy
- [ ] On-call rotation established
