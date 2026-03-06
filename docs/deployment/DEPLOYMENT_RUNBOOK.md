# Production Deployment Runbook

**Version**: 1.0  
**Last Updated**: December 2025  
**Owner**: DevOps Team

---

## Pre-Deployment Checklist

### 24 Hours Before

- [ ] Notify stakeholders of deployment window
- [ ] Review change log and release notes
- [ ] Confirm all tests passed in staging
- [ ] Backup production database
- [ ] Verify rollback procedure is documented
- [ ] Check monitoring alerts are configured

### 1 Hour Before

- [ ] Final staging smoke test passed
- [ ] All team members available
- [ ] Communication channels ready (Teams #deployments)
- [ ] Customer support notified
- [ ] Status page updated (scheduled maintenance)

---

## Deployment Steps

### Step 1: Pre-Deployment Verification

```bash
# Check current production status
kubectl get pods -n daybooks-production
kubectl get deployments -n daybooks-production

# Verify current version
curl -s https://api.daybooks.ai/health | jq '.version'

# Check database connectivity
kubectl exec -it deployment/backend-api -n daybooks-production -- \
  npx prisma db execute --stdin <<< "SELECT 1"
```

### Step 2: Database Migrations

```bash
# Create database backup first
kubectl exec -it statefulset/postgresql -n daybooks-production -- \
  pg_dump -U postgres daybooks_production > backup_$(date +%Y%m%d_%H%M%S).sql

# Run migrations
kubectl exec -it deployment/backend-api -n daybooks-production -- \
  npx prisma migrate deploy
```

### Step 3: Deploy Backend Services

```bash
# Update image tags
kubectl set image deployment/backend-api \
  backend-api=gcr.io/daybooks/backend-api:v2.0.0 \
  -n daybooks-production

# Monitor rollout
kubectl rollout status deployment/backend-api -n daybooks-production --timeout=5m

# Verify pods are running
kubectl get pods -n daybooks-production -l app=backend-api
```

### Step 4: Deploy AI Agents

```bash
# Deploy QA Agent
kubectl set image deployment/qa-agent \
  qa-agent=gcr.io/daybooks/qa-agent:v2.0.0 \
  -n daybooks-production

# Deploy Inventory Agent
kubectl set image deployment/inventory-agent \
  inventory-agent=gcr.io/daybooks/inventory-agent:v2.0.0 \
  -n daybooks-production

# Monitor rollouts
kubectl rollout status deployment/qa-agent -n daybooks-production
kubectl rollout status deployment/inventory-agent -n daybooks-production
```

### Step 5: Deploy Frontend

```bash
# Deploy web application
kubectl set image deployment/frontend-web \
  frontend-web=gcr.io/daybooks/frontend-web:v2.0.0 \
  -n daybooks-production

# Monitor rollout
kubectl rollout status deployment/frontend-web -n daybooks-production --timeout=5m
```

### Step 6: Post-Deployment Verification

```bash
# Run smoke tests
npx ts-node scripts/smoke-tests.ts --env production

# Verify new version
curl -s https://api.daybooks.ai/health | jq '.version'
# Expected: "2.0.0"

# Check error rates in last 5 minutes
kubectl logs -l app=backend-api -n daybooks-production --since=5m | grep -c ERROR
# Expected: 0 or very low

# Verify all pods are healthy
kubectl get pods -n daybooks-production | grep -v Running
# Expected: No output (all pods Running)
```

---

## Rollback Procedure

### Automatic Rollback Triggers

Rollback automatically if:
- Error rate > 5% for 2 minutes
- P99 latency > 5 seconds for 5 minutes
- More than 3 pod restarts

### Manual Rollback Steps

```bash
# Rollback backend
kubectl rollout undo deployment/backend-api -n daybooks-production

# Rollback frontend
kubectl rollout undo deployment/frontend-web -n daybooks-production

# Rollback agents
kubectl rollout undo deployment/qa-agent -n daybooks-production
kubectl rollout undo deployment/inventory-agent -n daybooks-production

# Verify rollback
kubectl rollout status deployment/backend-api -n daybooks-production
kubectl get pods -n daybooks-production
```

### Database Rollback (if needed)

```bash
# Restore from backup
kubectl exec -it statefulset/postgresql -n daybooks-production -- \
  psql -U postgres daybooks_production < backup_YYYYMMDD_HHMMSS.sql

# Or use point-in-time recovery
# Contact DBA team for PITR procedures
```

---

## Post-Deployment Tasks

### Immediate (Within 30 minutes)

- [ ] Run full smoke test suite
- [ ] Monitor error rates in Grafana
- [ ] Check key business metrics
- [ ] Verify critical workflows (login, create order, etc.)
- [ ] Update status page (deployment complete)

### Short-term (Within 4 hours)

- [ ] Monitor for customer-reported issues
- [ ] Review application logs for anomalies
- [ ] Confirm batch jobs completed successfully
- [ ] Send deployment summary to stakeholders

### Next Business Day

- [ ] Review deployment metrics
- [ ] Conduct retrospective (if issues occurred)
- [ ] Update documentation if needed
- [ ] Archive deployment artifacts

---

## Emergency Contacts

| Role | Name | Phone | Email |
|------|------|-------|-------|
| DevOps Lead | | | |
| Backend Lead | | | |
| DBA | | | |
| CTO (escalation) | | | |

---

## Monitoring Dashboards

- **Grafana**: https://grafana.daybooks.ai/d/production
- **Prometheus**: https://prometheus.daybooks.ai
- **Sentry**: https://sentry.io/daybooks/production
- **Status Page**: https://status.daybooks.ai

---

## Useful Commands

```bash
# View real-time logs
kubectl logs -f deployment/backend-api -n daybooks-production

# Check resource usage
kubectl top pods -n daybooks-production

# Get detailed pod info
kubectl describe pod <pod-name> -n daybooks-production

# Port forward for debugging
kubectl port-forward svc/backend-api 4000:4000 -n daybooks-production

# Execute command in pod
kubectl exec -it deployment/backend-api -n daybooks-production -- /bin/sh
```

---

*Last successful deployment: [DATE]*  
*Document owner: DevOps Team*
