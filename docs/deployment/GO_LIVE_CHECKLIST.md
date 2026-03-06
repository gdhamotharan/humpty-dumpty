# Production Go-Live Checklist

## Daybooks Pro Enterprise Platform
**Version:** 1.0.0  
**Target Date:** _____________  
**Customer:** _____________  

---

## T-7 Days: Pre-Deployment Preparation

### Infrastructure Verification
- [ ] GKE cluster provisioned and healthy
- [ ] Node pools sized correctly (min 3 nodes, n2-standard-4)
- [ ] Cloud SQL PostgreSQL 15 provisioned (4 vCPU, 16GB RAM min)
- [ ] Redis cluster provisioned (Memorystore, 5GB)
- [ ] Cloud Storage buckets created (documents, backups, exports)
- [ ] Cloud CDN configured for static assets
- [ ] SSL certificates issued and valid
- [ ] DNS records configured and propagated

### Security Readiness
- [ ] WAF rules deployed (Cloud Armor)
- [ ] DDoS protection enabled
- [ ] VPC firewall rules configured
- [ ] Service accounts with minimal permissions
- [ ] Secrets stored in Secret Manager
- [ ] Encryption at rest enabled
- [ ] Encryption in transit (TLS 1.3) verified

### Monitoring Setup
- [ ] Prometheus/Grafana deployed
- [ ] Alert rules configured
- [ ] PagerDuty/OpsGenie integration tested
- [ ] Log aggregation (Cloud Logging) configured
- [ ] Uptime checks created
- [ ] Dashboard access granted to ops team

---

## T-3 Days: Final Preparation

### Code Readiness
- [ ] All tests passing (unit, integration, e2e)
- [ ] Code freeze in effect
- [ ] Release branch created
- [ ] Version tags applied
- [ ] Change log updated
- [ ] Security scan clean (Snyk, Trivy)

### Database Preparation
- [ ] Schema migrations tested
- [ ] Seed data prepared
- [ ] Backup strategy tested
- [ ] Point-in-time recovery verified
- [ ] Read replica configured (if needed)
- [ ] Connection pooling tuned

### Configuration
- [ ] Environment variables set
- [ ] Feature flags configured
- [ ] Rate limits configured
- [ ] Email service configured (SendGrid/SES)
- [ ] Print server connection verified

---

## T-1 Day: Pre-Go-Live

### Final Validation
- [ ] Smoke tests passing on staging
- [ ] Load test completed successfully
- [ ] Penetration test clean
- [ ] UAT sign-off received
- [ ] Data migration dry-run successful

### Team Readiness
- [ ] On-call schedule confirmed
- [ ] Escalation paths documented
- [ ] War room access setup
- [ ] Communication channels ready (Teams)
- [ ] Customer success notified

### Documentation
- [ ] Runbook reviewed
- [ ] Rollback procedure tested
- [ ] API documentation published
- [ ] User guides distributed
- [ ] Training completed

---

## Go-Live Day (T-0)

### Pre-Deployment (T-4 hours)
- [ ] Team standup completed
- [ ] All stakeholders notified
- [ ] Maintenance window announced
- [ ] Database backup taken
- [ ] Current state snapshot saved

### Deployment Execution

#### Step 1: Database Migration (T-3 hours)
```bash
# Connect to Cloud SQL
gcloud sql connect daybooks-pro-db --user=admin

# Run migrations
pnpm prisma migrate deploy

# Verify schema
pnpm prisma db pull --print
```
- [ ] Migration completed
- [ ] Schema verified
- [ ] Indexes created

#### Step 2: Deploy Backend Services (T-2 hours)
```bash
# Deploy to GKE
kubectl apply -f k8s/production/

# Verify pods
kubectl get pods -n daybooks-pro
```
- [ ] API pods running (3 replicas min)
- [ ] Health checks passing
- [ ] Database connection verified

#### Step 3: Deploy AI Agents (T-1.5 hours)
```bash
# Deploy Python services
kubectl apply -f k8s/production/agents/
```
- [ ] QA Agent running
- [ ] Field Service Agent running
- [ ] Other agents healthy

#### Step 4: Deploy Frontend (T-1 hour)
```bash
# Deploy web app
kubectl apply -f k8s/production/web/

# Verify CDN cache
curl -I https://app.daybooks-pro.com
```
- [ ] Frontend accessible
- [ ] Static assets loading
- [ ] API calls working

#### Step 5: Enable Traffic (T-30 min)
```bash
# Update ingress
kubectl apply -f k8s/ingress/production-ingress.yaml

# Verify SSL
curl -vI https://api.daybooks-pro.com/health
```
- [ ] SSL certificate valid
- [ ] WAF rules active
- [ ] Traffic routing correctly

### Post-Deployment Verification (T+0)

#### Smoke Tests
```bash
# Run smoke test suite
npx ts-node scripts/smoke-tests.ts --env production
```
- [ ] Health endpoint: ✓
- [ ] Database connectivity: ✓
- [ ] Redis connectivity: ✓
- [ ] Authentication: ✓
- [ ] Core API endpoints: ✓
- [ ] AI agent health: ✓

#### Business Validation
- [ ] User can log in
- [ ] Dashboard loads
- [ ] Create test order successful
- [ ] Reports generate
- [ ] Email notifications sent
- [ ] Mobile app connects

### Monitoring Checklist
- [ ] CPU usage normal (<50%)
- [ ] Memory usage normal (<70%)
- [ ] API response times <200ms
- [ ] No error spikes
- [ ] Database connections stable
- [ ] Cache hit rate >80%

---

## Post-Go-Live (T+1 to T+7 days)

### Day 1 Hypercare
- [ ] Engineering team on standby
- [ ] Monitor error rates hourly
- [ ] Address critical issues immediately
- [ ] Daily customer check-in
- [ ] Document any issues

### Day 2-3 Stabilization
- [ ] Review performance metrics
- [ ] Tune caching if needed
- [ ] Address non-critical bugs
- [ ] Gather user feedback
- [ ] Update documentation

### Day 4-7 Optimization
- [ ] Analyze slow queries
- [ ] Review log patterns
- [ ] Implement quick wins
- [ ] Plan iteration improvements
- [ ] Prepare post-mortem

---

## Emergency Procedures

### Rollback Trigger Conditions
- [ ] API error rate >5%
- [ ] P99 latency >2 seconds
- [ ] Database connection failures
- [ ] Security incident detected
- [ ] Data corruption discovered

### Rollback Steps
```bash
# 1. Revert deployment
kubectl rollout undo deployment/daybooks-api -n daybooks-pro

# 2. Restore database (if needed)
gcloud sql backups restore $BACKUP_ID --restore-instance=daybooks-pro-db

# 3. Notify stakeholders
# Use pre-defined communication template
```

### Emergency Contacts
| Role | Name | Phone | Email |
|------|------|-------|-------|
| Engineering Lead | | | |
| DevOps Lead | | | |
| Database Admin | | | |
| Security Team | | | |
| Customer Success | | | |

---

## Sign-Off

### Pre-Deployment Approval
| Role | Name | Signature | Date |
|------|------|-----------|------|
| Engineering Lead | | | |
| QA Lead | | | |
| Security Lead | | | |
| Operations Lead | | | |

### Go-Live Approval
| Role | Name | Signature | Date |
|------|------|-----------|------|
| Product Owner | | | |
| Customer Representative | | | |
| Executive Sponsor | | | |

---

## Post-Go-Live Summary

**Go-Live Status:** ☐ Successful / ☐ Rolled Back

**Deployment Duration:** _______________

**Issues Encountered:**
| Issue | Severity | Resolution |
|-------|----------|------------|
| | | |

**Lessons Learned:**
1. 
2. 
3. 

**Next Steps:**
1. 
2. 
3. 

---

**Document Version:** 1.0  
**Last Updated:** _______________  
**Prepared By:** _______________
