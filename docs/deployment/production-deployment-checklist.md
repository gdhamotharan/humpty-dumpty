# Production Deployment Checklist

**Version**: 1.0  
**Deployment Target**: Production Environment  
**Estimated Duration**: 4-6 Hours  
**Rollback Time**: < 30 minutes  
**Last Updated**: December 2025

---

## Table of Contents

1. [Pre-Deployment (T-24 Hours)](#pre-deployment-t-24-hours)
2. [Deployment Day (T-0)](#deployment-day-t-0)
3. [Post-Deployment Verification](#post-deployment-verification)
4. [Rollback Procedures](#rollback-procedures)
5. [Communication Plan](#communication-plan)
6. [Go-Live Support](#go-live-support)

---

## Pre-Deployment (T-24 Hours)

### Infrastructure Verification

| # | Task | Owner | Status | Notes |
|---|------|-------|--------|-------|
| 1.1 | Verify production Kubernetes cluster health | DevOps | ☐ | All nodes Ready |
| 1.2 | Confirm database cluster (PostgreSQL) status | DBA | ☐ | Primary + 2 replicas |
| 1.3 | Verify Redis cluster health | DevOps | ☐ | 3-node cluster |
| 1.4 | Check SSL certificates validity | DevOps | ☐ | >30 days remaining |
| 1.5 | Verify DNS configuration | DevOps | ☐ | api.daybooks-platform.com |
| 1.6 | Confirm CDN configuration | DevOps | ☐ | Static assets |
| 1.7 | Check monitoring dashboards | SRE | ☐ | Grafana/Datadog |
| 1.8 | Verify alerting rules active | SRE | ☐ | PagerDuty configured |
| 1.9 | Confirm backup completion | DBA | ☐ | Full backup <24h old |
| 1.10 | Test disaster recovery runbook | SRE | ☐ | DR drill completed |

### Application Readiness

| # | Task | Owner | Status | Notes |
|---|------|-------|--------|-------|
| 2.1 | All CI/CD pipelines green | DevOps | ☐ | main branch |
| 2.2 | All unit tests passing | Dev Lead | ☐ | >95% coverage |
| 2.3 | Integration tests passing | QA Lead | ☐ | 100% pass |
| 2.4 | Security scan completed | Security | ☐ | No critical/high |
| 2.5 | Performance tests validated | QA Lead | ☐ | <200ms P95 |
| 2.6 | UAT sign-off obtained | PM | ☐ | Customer approved |
| 2.7 | Docker images built and tagged | DevOps | ☐ | vX.X.X-prod |
| 2.8 | Environment variables configured | DevOps | ☐ | Secrets in Vault |
| 2.9 | Database migrations tested | DBA | ☐ | Staging successful |
| 2.10 | Feature flags configured | Dev Lead | ☐ | Defaults set |

### Third-Party Integrations

| # | Task | Owner | Status | Notes |
|---|------|-------|--------|-------|
| 3.1 | SAP RFC connection tested | Integration | ☐ | VPN active |
| 3.2 | Payment gateway credentials | Finance | ☐ | Production keys |
| 3.3 | Shipping carrier APIs | Integration | ☐ | UPS/FedEx/USPS |
| 3.4 | Email service (SendGrid) | DevOps | ☐ | Domain verified |
| 3.5 | SMS notifications (Twilio) | DevOps | ☐ | Number provisioned |
| 3.6 | AI services (OpenAI/Claude) | Dev Lead | ☐ | API keys rotated |
| 3.7 | Monitoring (Datadog/NewRelic) | SRE | ☐ | Agent configured |

### Documentation & Training

| # | Task | Owner | Status | Notes |
|---|------|-------|--------|-------|
| 4.1 | API documentation published | Tech Writer | ☐ | docs.daybooks-platform.com |
| 4.2 | User guides distributed | Training | ☐ | PDF + online |
| 4.3 | Admin runbooks updated | SRE | ☐ | Wiki current |
| 4.4 | Support team trained | Support Lead | ☐ | Zendesk ready |
| 4.5 | Escalation matrix distributed | PM | ☐ | Contact list current |

---

## Deployment Day (T-0)

### Phase 1: Pre-Flight Checks (T-60 min)

```bash
# Run pre-flight verification script
./scripts/pre-flight-check.sh production

# Expected output:
# ✓ Kubernetes cluster healthy
# ✓ Database connections available
# ✓ Redis cluster responsive
# ✓ External services reachable
# ✓ SSL certificates valid
# ✓ DNS resolving correctly
```

| # | Task | Owner | Time | Status |
|---|------|-------|------|--------|
| 5.1 | War room established (Teams) | PM | T-60 | ☐ |
| 5.2 | All deployment team members present | PM | T-60 | ☐ |
| 5.3 | Customer notified of maintenance window | PM | T-60 | ☐ |
| 5.4 | Final database backup initiated | DBA | T-45 | ☐ |
| 5.5 | Backup verification complete | DBA | T-30 | ☐ |
| 5.6 | Pre-flight checks passing | DevOps | T-15 | ☐ |
| 5.7 | Go/No-Go decision | PM + Tech Lead | T-5 | ☐ |

### Phase 2: Database Migration (T-0 to T+30 min)

| # | Task | Owner | Time | Status | Rollback |
|---|------|-------|------|--------|----------|
| 6.1 | Enable maintenance mode | DevOps | T+0 | ☐ | N/A |
| 6.2 | Stop application pods | DevOps | T+2 | ☐ | Restart pods |
| 6.3 | Create database snapshot | DBA | T+5 | ☐ | N/A |
| 6.4 | Run schema migrations | DBA | T+10 | ☐ | Restore snapshot |
| 6.5 | Verify migration success | DBA | T+20 | ☐ | Restore snapshot |
| 6.6 | Run data migrations | DBA | T+25 | ☐ | Restore snapshot |

```sql
-- Verify migration status
SELECT * FROM _prisma_migrations ORDER BY finished_at DESC LIMIT 10;

-- Check table row counts
SELECT schemaname, relname, n_live_tup 
FROM pg_stat_user_tables 
ORDER BY n_live_tup DESC 
LIMIT 20;
```

### Phase 3: Application Deployment (T+30 to T+60 min)

| # | Task | Owner | Time | Status | Rollback |
|---|------|-------|------|--------|----------|
| 7.1 | Deploy backend services | DevOps | T+30 | ☐ | kubectl rollback |
| 7.2 | Verify backend health checks | DevOps | T+35 | ☐ | kubectl rollback |
| 7.3 | Deploy frontend application | DevOps | T+40 | ☐ | kubectl rollback |
| 7.4 | Deploy AI agent services | DevOps | T+45 | ☐ | kubectl rollback |
| 7.5 | Deploy print server | DevOps | T+50 | ☐ | kubectl rollback |
| 7.6 | All pods running (3/3) | DevOps | T+55 | ☐ | kubectl rollback |
| 7.7 | Disable maintenance mode | DevOps | T+60 | ☐ | Re-enable |

```bash
# Deploy commands
kubectl apply -f k8s/production/backend-deployment.yaml
kubectl apply -f k8s/production/frontend-deployment.yaml
kubectl apply -f k8s/production/agents-deployment.yaml

# Verify deployment
kubectl get deployments -n production
kubectl get pods -n production

# Check pod logs
kubectl logs -f deployment/backend -n production
```

### Phase 4: Smoke Testing (T+60 to T+90 min)

| # | Test | Owner | Expected | Actual | Status |
|---|------|-------|----------|--------|--------|
| 8.1 | Homepage loads | QA | <2s | | ☐ |
| 8.2 | User login | QA | Success | | ☐ |
| 8.3 | Dashboard renders | QA | Data shown | | ☐ |
| 8.4 | Create test order | QA | Order # | | ☐ |
| 8.5 | Inventory query | QA | Results | | ☐ |
| 8.6 | Report generation | QA | PDF | | ☐ |
| 8.7 | API health check | DevOps | 200 OK | | ☐ |
| 8.8 | WebSocket connection | QA | Connected | | ☐ |
| 8.9 | AI recommendation | QA | Response | | ☐ |
| 8.10 | Print label | QA | Label prints | | ☐ |

```bash
# Smoke test script
curl -s https://api.daybooks-platform.com/health | jq
# Expected: {"status":"healthy","version":"X.X.X"}

# API endpoint test
curl -s -H "Authorization: Bearer $TOKEN" \
  https://api.daybooks-platform.com/api/v1/inventory/summary | jq
```

---

## Post-Deployment Verification

### System Health Monitoring (T+90 to T+180 min)

| # | Metric | Threshold | Actual | Status |
|---|--------|-----------|--------|--------|
| 9.1 | API response time (P95) | <200ms | | ☐ |
| 9.2 | Error rate | <0.1% | | ☐ |
| 9.3 | CPU utilization | <70% | | ☐ |
| 9.4 | Memory utilization | <80% | | ☐ |
| 9.5 | Database connections | <80% pool | | ☐ |
| 9.6 | Redis memory | <70% | | ☐ |
| 9.7 | Disk I/O | <80% | | ☐ |
| 9.8 | Pod restarts | 0 | | ☐ |

### Business Validation

| # | Validation | Owner | Status | Notes |
|---|------------|-------|--------|-------|
| 10.1 | First real order placed | Customer | ☐ | Order # |
| 10.2 | Inventory sync verified | Customer | ☐ | SAP match |
| 10.3 | Customer login successful | Customer | ☐ | |
| 10.4 | Reports accurate | Customer | ☐ | Spot check |
| 10.5 | Notifications received | Customer | ☐ | Email/SMS |

---

## Rollback Procedures

### Decision Criteria for Rollback

Rollback is triggered if ANY of these conditions occur:

- [ ] Critical functionality broken (cannot create orders)
- [ ] Data integrity issues detected
- [ ] Error rate >5% sustained for 5 minutes
- [ ] API response time >2s for 5 minutes
- [ ] Security vulnerability discovered
- [ ] Customer explicitly requests rollback

### Rollback Steps

#### Option A: Application Rollback (< 5 minutes)

```bash
# Rollback to previous deployment
kubectl rollout undo deployment/backend -n production
kubectl rollout undo deployment/frontend -n production
kubectl rollout undo deployment/agents -n production

# Verify rollback
kubectl rollout status deployment/backend -n production
```

#### Option B: Database Rollback (< 15 minutes)

```bash
# Stop all application pods
kubectl scale deployment --all --replicas=0 -n production

# Restore database from snapshot
aws rds restore-db-instance-from-db-snapshot \
  --db-instance-identifier daybooks-prod-restored \
  --db-snapshot-identifier daybooks-prod-pre-deploy-snapshot

# Update connection strings and restart
kubectl apply -f k8s/production/secrets-restored.yaml
kubectl scale deployment --all --replicas=3 -n production
```

#### Option C: Full Rollback (< 30 minutes)

1. Enable maintenance mode
2. Restore database from pre-deployment backup
3. Revert all Kubernetes deployments
4. Clear Redis cache
5. Invalidate CDN cache
6. Disable maintenance mode
7. Notify stakeholders

### Rollback Communication Template

```
Subject: [PRODUCTION] Rollback Initiated - Daybooks Platform

Team,

A rollback has been initiated for the production deployment.

**Reason**: [Brief description]
**Time Initiated**: [Time]
**Expected Completion**: [Time]
**Impact**: [User impact description]

Current Status: [In Progress/Complete]

Next Update: [Time]

Deployment Team
```

---

## Communication Plan

### Stakeholder Notifications

| Timing | Audience | Channel | Message |
|--------|----------|---------|---------|
| T-24h | Customer IT | Email | Deployment schedule |
| T-1h | All stakeholders | Teams | Starting soon |
| T-0 | End users | In-app banner | Maintenance window |
| T+60 | All stakeholders | Email | Deployment complete |
| T+24h | Customer exec | Email | Deployment summary |

### Escalation Matrix

| Level | Trigger | Contact | Response Time |
|-------|---------|---------|---------------|
| L1 | Minor issues | On-call engineer | 15 min |
| L2 | Service degradation | Tech Lead | 10 min |
| L3 | Service outage | VP Engineering | 5 min |
| L4 | Data breach | CTO + Security | Immediate |

---

## Go-Live Support

### Hyper-Care Period (First 72 Hours)

| Shift | Time (UTC) | Primary | Backup |
|-------|------------|---------|--------|
| Shift 1 | 00:00-08:00 | Engineer A | Engineer B |
| Shift 2 | 08:00-16:00 | Engineer C | Engineer D |
| Shift 3 | 16:00-00:00 | Engineer E | Engineer F |

### Support Channels

- **War Room**: teams.microsoft.com/daybooks-production
- **PagerDuty**: daybooks-platform-prod
- **Phone**: +1-800-DAYBOOKS-HELP

### Common Issues & Quick Fixes

| Issue | Symptoms | Quick Fix |
|-------|----------|-----------|
| Slow queries | High DB CPU | ANALYZE tables, check indexes |
| Pod crashes | OOMKilled | Increase memory limits |
| Auth failures | 401 errors | Verify JWT secret, check Redis |
| Sync delays | Stale data | Clear cache, restart workers |
| Print failures | Jobs stuck | Restart print server pods |

---

## Post-Go-Live Checklist

### Day 1 Review

- [ ] All critical functions verified
- [ ] No P1/P2 incidents
- [ ] Performance within SLAs
- [ ] Customer feedback collected
- [ ] Known issues documented

### Week 1 Review

- [ ] Usage metrics analyzed
- [ ] Performance trends reviewed
- [ ] User feedback summarized
- [ ] Backlog of improvements created
- [ ] Lessons learned documented

### Sign-Off

| Role | Name | Signature | Date |
|------|------|-----------|------|
| Tech Lead | | | |
| QA Lead | | | |
| DevOps Lead | | | |
| Customer PM | | | |
| Project Manager | | | |

---

## Appendices

### A. Environment URLs

| Environment | URL | Purpose |
|-------------|-----|---------|
| Production | https://app.daybooks-platform.com | Live system |
| Production API | https://api.daybooks-platform.com | REST API |
| Production WS | wss://ws.daybooks-platform.com | WebSocket |
| Status Page | https://status.daybooks-platform.com | System status |
| Docs | https://docs.daybooks-platform.com | Documentation |

### B. Key Contacts

| Role | Name | Phone | Email |
|------|------|-------|-------|
| Project Manager | | | |
| Tech Lead | | | |
| DevOps Lead | | | |
| DBA | | | |
| Security Lead | | | |
| Customer Success | | | |

### C. Version Information

| Component | Version | Notes |
|-----------|---------|-------|
| Backend API | vX.X.X | |
| Frontend | vX.X.X | |
| Database Schema | Migration #XXX | |
| AI Agents | vX.X.X | |
| Mobile App | vX.X.X | |

---

*Document Control: DEPLOY-PROD-001 v1.0*
