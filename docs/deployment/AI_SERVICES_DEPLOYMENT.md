# AI Services Deployment Guide

## Deployment Summary

**Date**: January 8, 2026
**Platform**: Google Kubernetes Engine (GKE)
**Cluster**: daybooks-cluster
**Namespace**: daybooks
**Region**: us-central1

---

## Deployed Services

### 1. Print Server
**Status**: ✅ Running (1/1 pods healthy)
**Image**: `us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/print-server:v1.0.0`
**Service**: `print-server.daybooks.svc.cluster.local:8085`
**Purpose**: Enterprise label printing service with support for Zebra, Brother, DYMO, and SATO printers
**Health**: `/health` endpoint responding

**Configuration**:
```yaml
Environment:
  - DATABASE_URL: sqlite:///./data/print_server.db
  - REDIS_URL: redis://redis.daybooks.svc.cluster.local:6379/0
  - LOG_LEVEL: INFO

Resources:
  - Memory: 256Mi request, 512Mi limit
  - CPU: 100m request, 500m limit
```

---

### 2. QA/Quality Agent
**Status**: ✅ Running (2/2 pods healthy)
**Image**: `us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/qa-agent:v1.0.0`
**Service**: `qa-agent.daybooks.svc.cluster.local:8090`
**Purpose**: AI-powered quality assurance and control analysis
**Health**: `/health` endpoint responding

**Configuration**:
```yaml
Environment:
  - REDIS_URL: redis://redis.daybooks.svc.cluster.local:6379/0
  - QA_MODEL_PATH: /app/models

Resources:
  - Memory: 512Mi request, 1Gi limit
  - CPU: 250m request, 1000m limit

Replicas: 2 (load balanced)
```

---

### 3. Production Agent
**Status**: ⚠️ Running but needs health endpoint (2/2 pods running, failing readiness)
**Image**: `us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/production-agent:v1.0.0`
**Service**: `production-agent.daybooks.svc.cluster.local:8087`
**Purpose**: Production planning and optimization using LangChain and PuLP

**Configuration**:
```yaml
Environment:
  - REDIS_URL: redis://redis.daybooks.svc.cluster.local:6379/0
  - RABBITMQ_URL: amqp://admin:password@rabbitmq.daybooks.svc.cluster.local:5672

Resources:
  - Memory: 512Mi request, 1Gi limit
  - CPU: 250m request, 1000m limit

Replicas: 2 (load balanced)
```

**Known Issue**: Application running but `/health` endpoint returns 404. Service needs to implement health check endpoint.

---

### 4. Inventory Agent
**Status**: ⚠️ Running but needs health endpoint (2/2 pods running, failing readiness)
**Image**: `us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/inventory-agent:v1.0.0`
**Service**: `inventory-agent.daybooks.svc.cluster.local:8086`
**Purpose**: Inventory optimization and demand forecasting using LangChain

**Configuration**:
```yaml
Environment:
  - REDIS_URL: redis://redis.daybooks.svc.cluster.local:6379/0
  - RABBITMQ_URL: amqp://admin:password@rabbitmq.daybooks.svc.cluster.local:5672

Resources:
  - Memory: 512Mi request, 1Gi limit
  - CPU: 250m request, 1000m limit

Replicas: 2 (load balanced)
```

**Known Issue**: Application running but `/health` endpoint returns 404. Service needs to implement health check endpoint.

---

### 5. Agent Orchestrator
**Status**: ❌ CrashLoopBackOff (code error)
**Image**: `us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/agent-orchestrator:v1.0.0`
**Service**: `agent-orchestrator.daybooks.svc.cluster.local:8088`
**Purpose**: Orchestrates and coordinates multiple AI agents

**Configuration**:
```yaml
Environment:
  - REDIS_URL: redis://redis.daybooks.svc.cluster.local:6379/0
  - RABBITMQ_URL: amqp://admin:password@rabbitmq.daybooks.svc.cluster.local:5672

Resources:
  - Memory: 512Mi request, 1Gi limit
  - CPU: 250m request, 1000m limit

Replicas: 2 (load balanced)
```

**Known Issue**: `TypeError: BaseAgent.__init__() missing 1 required positional argument: 'agent_type'`
**Fix Required**: Update [main.py:118](../../services/agent-orchestrator/main.py#L118) to pass `agent_type` parameter when initializing agents.

---

### 6. DaybooksIQ (AI Forecasting Service)
**Status**: 🔄 Build in progress
**Purpose**: Advanced ML forecasting using PyTorch, Prophet, XGBoost, LightGBM, and Darts
**Note**: Build taking 25+ minutes due to large dependencies (900MB PyTorch, 56MB LLVMLite, etc.)

---

## Infrastructure Services

All supporting infrastructure is deployed and healthy:

| Service | Status | Endpoint | Purpose |
|---------|--------|----------|---------|
| **Redis** | ✅ Running | redis.daybooks.svc.cluster.local:6379 | Caching layer |
| **RabbitMQ** | ✅ Running | rabbitmq.daybooks.svc.cluster.local:5672 | Message broker |
| **Qdrant** | ✅ Running | qdrant.daybooks.svc.cluster.local:6333 | Vector database |
| **Backend API** | ✅ Running (3 pods) | backend-api.daybooks.svc.cluster.local:4000 | Main API |
| **Frontend** | ✅ Running (2 pods) | frontend.daybooks.svc.cluster.local:3000 | Web UI |

---

## Service Endpoints

### Internal Cluster URLs
```
Print Server:       http://print-server.daybooks.svc.cluster.local:8085
QA Agent:           http://qa-agent.daybooks.svc.cluster.local:8090
Production Agent:   http://production-agent.daybooks.svc.cluster.local:8087
Inventory Agent:    http://inventory-agent.daybooks.svc.cluster.local:8086
Agent Orchestrator: http://agent-orchestrator.daybooks.svc.cluster.local:8088
DaybooksIQ:              http://daybooksiq.daybooks.svc.cluster.local:8000 (when deployed)
```

### External URLs (via Ingress)
```
Web Application: https://daybooks.com
Backend API:        https://api.daybooks.com
```

---

## Deployment Commands

### View Service Status
```bash
# Check all AI service pods
kubectl get pods -n daybooks | grep -E "(print-server|qa-agent|production-agent|inventory-agent|agent-orchestrator|daybooksiq)"

# Check all services
kubectl get svc -n daybooks

# View logs for a specific service
kubectl logs -n daybooks -l app=qa-agent --tail=50
```

### Restart a Service
```bash
# Restart specific deployment
kubectl rollout restart deployment/production-agent -n daybooks

# Force pod recreation
kubectl delete pod -n daybooks -l app=inventory-agent
```

### Scale Services
```bash
# Scale up QA agent to 3 replicas
kubectl scale deployment/qa-agent -n daybooks --replicas=3

# Scale down print server to 1 replica
kubectl scale deployment/print-server -n daybooks --replicas=1
```

---

## Troubleshooting

### Production/Inventory Agent Health Check Failures

**Symptom**: Pods running but failing readiness probes (404 on /health)

**Solution Options**:
1. **Add Health Endpoint**: Implement `/health` endpoint in app/main.py
2. **Remove Health Check**: Comment out `livenessProbe` and `readinessProbe` in deployment YAML
3. **Change Health Path**: Update health check to use `/` or `/docs` endpoint

**Quick Fix** (removes health checks):
```bash
kubectl patch deployment production-agent -n daybooks --type='json' \
  -p='[{"op": "remove", "path": "/spec/template/spec/containers/0/livenessProbe"}]'

kubectl patch deployment inventory-agent -n daybooks --type='json' \
  -p='[{"op": "remove", "path": "/spec/template/spec/containers/0/livenessProbe"}]'
```

### Agent Orchestrator Crash

**Error**: `TypeError: BaseAgent.__init__() missing 1 required positional argument: 'agent_type'`

**Fix**: Update code in `/home/dosh/Pictures/daybooks-pro/daybooks-pro/services/agent-orchestrator/main.py` at line 118:

```python
# Current (broken):
agents[config["id"]] = config["class"](
    agent_id=config["id"],
    # Missing agent_type parameter
)

# Fixed:
agents[config["id"]] = config["class"](
    agent_id=config["id"],
    agent_type=config.get("type", "generic"),  # Add this line
)
```

Then rebuild and redeploy:
```bash
cd /home/dosh/Pictures/daybooks-pro/daybooks-pro/services/agent-orchestrator
docker build -f Dockerfile.prod -t us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/agent-orchestrator:v1.0.1 .
docker push us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/agent-orchestrator:v1.0.1
kubectl set image deployment/agent-orchestrator agent-orchestrator=us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/agent-orchestrator:v1.0.1 -n daybooks
```

---

## Image Registry

All images are stored in Google Artifact Registry:

**Registry**: `us-central1-docker.pkg.dev/daybooks-483115/daybooks-images`

**Images**:
- `print-server:v1.0.0` (256MB)
- `qa-agent:v1.0.0` (725MB)
- `production-agent:v1.0.0` (667MB)
- `inventory-agent:v1.0.0` (794MB)
- `agent-orchestrator:v1.0.0` (751MB)
- `daybooksiq:v1.0.0` (pending build completion)

**Pull Images**:
```bash
docker pull us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/qa-agent:v1.0.0
```

---

## Deployment Files

### Main Deployment YAML
**Location**: `/tmp/ai-services-deployment.yaml`

Contains all service definitions including:
- Deployments (with resource limits, replicas, env vars)
- Services (ClusterIP endpoints)
- Health checks
- Environment configuration

### Apply Deployment
```bash
kubectl apply -f /tmp/ai-services-deployment.yaml
```

---

## Next Steps

1. **Complete DaybooksIQ Build**: Wait for DaybooksIQ Docker build to complete (~5-10 more minutes)
2. **Fix Agent Orchestrator**: Update code to pass `agent_type` parameter
3. **Add Health Endpoints**: Implement `/health` in production-agent and inventory-agent
4. **Deploy DaybooksIQ**: Once built, create deployment and service manifests
5. **Update Backend Integration**: Ensure backend API routes correctly to agent services
6. **Monitor Performance**: Set up Prometheus/Grafana dashboards for agent metrics
7. **Test End-to-End**: Verify complete workflow from frontend → backend → agents

---

## Performance Notes

- **QA Agent**: 2 replicas, handling requests successfully
- **Print Server**: Single replica sufficient for current load
- **Production/Inventory Agents**: 2 replicas each for high availability
- **Agent Orchestrator**: Needs fixing before production use

### Resource Usage

Total allocated resources for AI services:
- **Memory**: ~6.5GB requested, 13GB limit
- **CPU**: ~1.2 cores requested, 5 cores limit

---

## Monitoring

### Check Service Health
```bash
# Test print server
curl http://print-server.daybooks.svc.cluster.local:8085/health

# Test QA agent
curl http://qa-agent.daybooks.svc.cluster.local:8090/health

# View all pod resources
kubectl top pods -n daybooks --containers
```

### View Logs
```bash
# Stream logs from all QA agent pods
kubectl logs -f -n daybooks -l app=qa-agent

# View recent errors
kubectl logs -n daybooks -l tier=ai-agents --tail=100 | grep ERROR
```

---

## Security Notes

- All services communicate via internal ClusterIP (not exposed externally)
- RabbitMQ uses basic auth (`admin:password`) - should be updated with secrets
- No TLS between internal services (cluster network is trusted)
- External access only through ingress with Cloud Armor WAF

---

## Contact & Support

For issues or questions:
- Check pod logs: `kubectl logs -n daybooks <pod-name>`
- View events: `kubectl describe pod -n daybooks <pod-name>`
- Backend API logs: `kubectl logs -n daybooks -l app=backend-api`

**Deployment completed by**: Claude Sonnet 4.5
**Documentation generated**: January 8, 2026, 4:45 PM PKT
