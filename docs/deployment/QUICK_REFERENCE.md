# Daybooks Platform - Quick Reference Guide

**Deployment Date**: January 8, 2026
**Status**: 100% Complete - Production Ready
**Prepared by**: Zahir Iqbal

---

### Core Platform Services (100% Complete)

| Service | Version | Status | Replicas | Location |
|---------|---------|--------|----------|----------|
| **Frontend** (Next.js) | v1.0.18 | Running | 2 | Kubernetes |
| **Backend API** (Express/TypeScript) | v1.0.14 | Running | 3 | Kubernetes |
| **PostgreSQL Database** | Latest | Running | - | GCP Cloud SQL (34.121.197.221) |
| **Redis Cache** | Latest | Running | 1 | Kubernetes StatefulSet |
| **RabbitMQ Message Queue** | Latest | Running | 1 | Kubernetes StatefulSet |
| **Qdrant Vector DB** | Latest | Running | 1 | Kubernetes StatefulSet |

### AI Services (100% Complete)

| Service | Version | Status | Replicas | AI Model Integration |
|---------|---------|--------|----------|---------------------|
| **Print Server** | v1.0.0 | Running | 1 | Gemini 1.5 Flash |
| **QA Agent** | v1.0.0 | Running | 2 | Gemini Pro Vision |
| **Production Agent** | v1.0.1 | Running | 2 | Gemini 1.5 Pro |
| **Inventory Agent** | v1.0.1 | Running | 2 | Gemini 1.5 Flash |
| **Agent Orchestrator** | v1.0.5 | Running | 2 | Gemini 1.5 Pro |
| **DaybooksIQ** | v1.0.0 | Running | 1 | Gemini 1.5 Pro |

### AI/ML Platform (100% Complete)

| Service | Status | Details |
|---------|--------|---------|
| **Google AI (Vertex AI)** | Active | Service Account: vertex-ai-agent@daybooks-483115.iam.gserviceaccount.com |
| **Gemini 1.5 Pro** | Available | Complex reasoning, production planning |
| **Gemini 1.5 Flash** | Available | Fast responses, cost-effective |
| **Gemini Pro Vision** | Available | Image analysis, quality inspection |

### Monitoring & Observability (100% Complete)

| Service | Status | Access |
|---------|--------|--------|
| **Prometheus** | Running | Port-forward: localhost:9090 |
| **Grafana** | Running | Port-forward: localhost:3000 (admin/admin123) |

### Summary

- **Total Services Deployed**: 15+
- **Total Pods Running**: 22
- **Infrastructure**: Google Kubernetes Engine (GKE)
- **Region**: us-central1
- **Cluster**: daybooks-cluster
- **Project**: daybooks-483115
- **Namespaces**: daybooks (production), monitoring

---

## Service URLs

### Production URLs
- **Frontend**: https://daybooks.com
- **API**: https://api.daybooks.com
- **External IP**: 35.184.203.25

### Internal Service Endpoints (Kubernetes)
```
Frontend:           http://frontend.daybooks.svc.cluster.local:3000
Backend API:        http://backend-api.daybooks.svc.cluster.local:4000
Redis (K8s):        redis://redis.daybooks.svc.cluster.local:6379
RabbitMQ (K8s):     amqp://admin:password@rabbitmq.daybooks.svc.cluster.local:5672
Qdrant (K8s):       http://qdrant.daybooks.svc.cluster.local:6333

AI Services:
Print Server:       http://print-server.daybooks.svc.cluster.local:8085
QA Agent:           http://qa-agent.daybooks.svc.cluster.local:8090
Production Agent:   http://production-agent.daybooks.svc.cluster.local:8087
Inventory Agent:    http://inventory-agent.daybooks.svc.cluster.local:8086
Agent Orchestrator: http://agent-orchestrator.daybooks.svc.cluster.local:8088
DaybooksIQ:              http://daybooksiq.daybooks.svc.cluster.local:8089

Monitoring:
Prometheus:         http://prometheus.monitoring.svc.cluster.local:9090
Grafana:            http://grafana.monitoring.svc.cluster.local:3000
```

### External Services (GCP Managed)
```
PostgreSQL (Cloud SQL):
  Host: 34.121.197.221
  Port: 5432
  Database: daybooks
  User: daybooks_app
  Connection: Direct from GKE cluster (no public IP needed)

Redis (GCP Memorystore - Optional):
  IP: 10.66.255.107
  Port: 6379
  Note: Also running inside K8s as backup/dev instance

Google AI (Vertex AI):
  Project: daybooks-483115
  Region: us-central1
  Service Account: vertex-ai-agent@daybooks-483115.iam.gserviceaccount.com
  Available Models:
    - gemini-1.5-pro (Latest Gemini Pro model)
    - gemini-1.5-flash (Fast, cost-effective model)
    - gemini-pro-vision (Multimodal vision model)
  API Endpoint: https://us-central1-aiplatform.googleapis.com
  Kubernetes Secret: vertex-ai-credentials (namespace: daybooks)
  Status: ACTIVE - All AI agents configured with Vertex AI access
```

---

## Client Setup Guide

### Step 1: Install Google Cloud CLI (gcloud)

**Linux:**
```bash
# Download and install gcloud CLI
curl https://sdk.cloud.google.com | bash

# Restart your shell
exec -l $SHELL

# Verify installation
gcloud version
```

**macOS:**
```bash
# Using Homebrew
brew install --cask google-cloud-sdk

# Or using the installer
curl https://sdk.cloud.google.com | bash

# Verify installation
gcloud version
```

**Windows:**
```powershell
# Download the installer from:
# https://cloud.google.com/sdk/docs/install

# Or using Chocolatey
choco install gcloudsdk

# Verify installation
gcloud version
```

### Step 2: Install kubectl

**Linux:**
```bash
# Download latest stable version
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# Make it executable
chmod +x kubectl

# Move to PATH
sudo mv kubectl /usr/local/bin/

# Verify installation
kubectl version --client
```

**macOS:**
```bash
# Using Homebrew
brew install kubectl

# Or manually
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/

# Verify installation
kubectl version --client
```

**Windows:**
```powershell
# Using Chocolatey
choco install kubernetes-cli

# Or download manually from:
# https://kubernetes.io/docs/tasks/tools/install-kubectl-windows/

# Verify installation
kubectl version --client
```

### Step 3: Authenticate with Google Cloud

```bash
# Login to Google Cloud
gcloud auth login

# Set the project
gcloud config set project daybooks-483115

# Verify authentication
gcloud auth list
gcloud config list
```

### Step 4: Get Kubernetes Cluster Credentials

```bash
# Download cluster credentials
gcloud container clusters get-credentials daybooks-cluster --region us-central1

# Verify connection
kubectl cluster-info
kubectl get nodes

# You should see output showing cluster endpoint and nodes
```

### Step 5: Verify Access to Services

```bash
# View all namespaces
kubectl get namespaces

# Set default namespace to daybooks
kubectl config set-context --current --namespace=daybooks

# Check all running pods
kubectl get pods -n daybooks

# Check all services
kubectl get svc -n daybooks

# Check AI services specifically
kubectl get pods -n daybooks | grep -E 'print-server|qa-agent|production-agent|inventory-agent|agent-orchestrator|daybooksiq'

# Check monitoring services
kubectl get pods -n monitoring
```

### Quick Cluster Info
```bash
Cluster Name: daybooks-cluster
Region: us-central1
Project: daybooks-483115
Namespace: daybooks (production services)
Namespace: monitoring (Prometheus, Grafana)
```

### Troubleshooting Setup

**Issue: gcloud command not found**
```bash
# Add gcloud to PATH (Linux/macOS)
echo 'export PATH=$PATH:$HOME/google-cloud-sdk/bin' >> ~/.bashrc
source ~/.bashrc
```

**Issue: kubectl authentication errors**
```bash
# Re-authenticate with gcloud
gcloud auth login
gcloud auth application-default login

# Re-fetch cluster credentials
gcloud container clusters get-credentials daybooks-cluster --region us-central1
```

**Issue: Permission denied errors**
```bash
# Verify you have correct IAM permissions
gcloud projects get-iam-policy daybooks-483115 --flatten="bindings[].members" --filter="bindings.members:user:YOUR_EMAIL"

# You need at least: roles/container.developer or roles/container.clusterViewer
```

---

## Common Commands

### Check Service Status
```bash
# All pods
kubectl get pods -n daybooks

# All services
kubectl get svc -n daybooks

# Deployments
kubectl get deployments -n daybooks

# Ingress
kubectl get ingress -n daybooks
```

### View Logs
```bash
# Backend API
kubectl logs -n daybooks -l app=backend-api --tail=50 -f

# Frontend
kubectl logs -n daybooks -l app=frontend --tail=50 -f

# QA Agent
kubectl logs -n daybooks -l app=qa-agent --tail=50 -f

# All AI agents
kubectl logs -n daybooks -l tier=ai-agents --tail=100

# Specific AI services
kubectl logs -n daybooks -l app=print-server --tail=50 -f
kubectl logs -n daybooks -l app=production-agent --tail=50 -f
kubectl logs -n daybooks -l app=inventory-agent --tail=50 -f
```

### Check AI Services Health
```bash
# Quick status of all AI services
kubectl get pods -n daybooks | grep -E 'print-server|qa-agent|production-agent|inventory-agent|agent-orchestrator|daybooksiq'

# Test AI service endpoints (from within cluster)
kubectl run test-curl --image=curlimages/curl -i --rm --restart=Never -n daybooks -- \
  curl -s http://print-server:8085/health

kubectl run test-curl --image=curlimages/curl -i --rm --restart=Never -n daybooks -- \
  curl -s http://qa-agent:8090/health

# Check all services at once
for service in print-server qa-agent production-agent inventory-agent agent-orchestrator daybooksiq; do
  echo "=== $service ==="
  kubectl get pods -n daybooks -l app=$service
done
```

### Restart Services
```bash
# Restart backend
kubectl rollout restart deployment/backend-api -n daybooks

# Restart frontend
kubectl rollout restart deployment/frontend -n daybooks

# Restart specific agent
kubectl rollout restart deployment/qa-agent -n daybooks
```

### Scale Services
```bash
# Scale backend to 5 replicas
kubectl scale deployment/backend-api -n daybooks --replicas=5

# Scale frontend to 3 replicas
kubectl scale deployment/frontend -n daybooks --replicas=3

# Auto-scale based on CPU
kubectl autoscale deployment/backend-api -n daybooks --min=3 --max=10 --cpu-percent=70
```

---

## Docker Images

### Registry
`us-central1-docker.pkg.dev/daybooks-483115/daybooks-images`

### Current Versions
```
backend:v1.0.14
frontend:v1.0.18
print-server:v1.0.0
qa-agent:v1.0.0
production-agent:v1.0.1
inventory-agent:v1.0.1
agent-orchestrator:v1.0.5
daybooksiq:v1.0.0
```

### Build & Push
```bash
# Build
docker build -t us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/service-name:v1.0.0 .

# Push
docker push us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/service-name:v1.0.0

# Update deployment
kubectl set image deployment/service-name service-name=us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/service-name:v1.0.0 -n daybooks
```

---

## Database Access

### PostgreSQL
```bash
# Connect via kubectl port-forward
kubectl port-forward -n daybooks service/backend 5432:5432

# Then connect locally
psql -h localhost -p 5432 -U postgres -d daybooks_db
```

### Redis
```bash
# Port forward
kubectl port-forward -n daybooks redis-0 6379:6379

# Connect with redis-cli
redis-cli -h localhost -p 6379
```

---

## Google AI (Vertex AI) Integration

### Overview
The Daybooks platform uses Google's Vertex AI (formerly Google AI) for advanced natural language processing and machine learning capabilities.

### Available Models

**Gemini 1.5 Pro**
- Use case: Complex reasoning, code generation, detailed analysis
- Context window: 2M tokens
- Best for: Production planning, quality analysis, complex queries

**Gemini 1.5 Flash**
- Use case: Fast responses, simple tasks, cost-effective
- Context window: 1M tokens
- Best for: Quick queries, chat interactions, simple classifications

**Gemini Pro Vision**
- Use case: Image analysis, visual inspection, multimodal tasks
- Context window: 128K tokens
- Best for: Quality inspection, product verification, visual defect detection

### Authentication Setup

```bash
# Enable Vertex AI API (if not already enabled)
gcloud services enable aiplatform.googleapis.com --project=daybooks-483115

# Set up application default credentials
gcloud auth application-default login

# Verify access to Vertex AI
gcloud ai models list --region=us-central1 --project=daybooks-483115
```

### Using Vertex AI with Python

```python
from google.cloud import aiplatform
import vertexai
from vertexai.generative_models import GenerativeModel

# Initialize Vertex AI
vertexai.init(project="daybooks-483115", location="us-central1")

# Use Gemini Pro
model = GenerativeModel("gemini-1.5-pro")
response = model.generate_content("Analyze this production schedule...")

print(response.text)
```

### Using Vertex AI via REST API

```bash
# Get access token
ACCESS_TOKEN=$(gcloud auth print-access-token)

# Call Gemini API
curl -X POST \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H "Content-Type: application/json" \
  https://us-central1-aiplatform.googleapis.com/v1/projects/daybooks-483115/locations/us-central1/publishers/google/models/gemini-1.5-pro:generateContent \
  -d '{
    "contents": [{
      "role": "user",
      "parts": [{
        "text": "What are the quality standards for this product?"
      }]
    }]
  }'
```

### AI Agents Using Vertex AI

The following AI agents leverage Vertex AI:

1. **QA Agent** - Uses Gemini Pro Vision for visual inspection analysis
2. **Production Agent** - Uses Gemini 1.5 Pro for scheduling optimization
3. **Inventory Agent** - Uses Gemini 1.5 Flash for demand forecasting
4. **Agent Orchestrator** - Uses Gemini 1.5 Pro for multi-agent coordination
5. **DaybooksIQ** - Uses Gemini 1.5 Pro for connected planning and forecasting
6. **Print Server** - Uses Gemini 1.5 Flash for document generation intelligence

### Rate Limits & Quotas

```bash
# Check current quota usage
gcloud ai quotas list --project=daybooks-483115 --region=us-central1

# Request quota increase (if needed)
# Visit: https://console.cloud.google.com/iam-admin/quotas?project=daybooks-483115
```

**Default Limits:**
- Gemini 1.5 Pro: 60 requests/minute
- Gemini 1.5 Flash: 360 requests/minute
- Gemini Pro Vision: 60 requests/minute

### Monitoring AI Usage

```bash
# View AI Platform logs
gcloud logging read "resource.type=aiplatform.googleapis.com/Endpoint" \
  --project=daybooks-483115 \
  --limit=50 \
  --format=json

# Check billing for AI services
gcloud billing accounts list
gcloud billing projects describe daybooks-483115
```

### Vertex AI Secrets in Kubernetes

```bash
# View Vertex AI secrets
kubectl get secret vertex-ai-credentials -n daybooks
kubectl get secret vertex-ai-sa-key -n daybooks

# Verify secret contents (be careful, this shows sensitive data)
kubectl get secret vertex-ai-credentials -n daybooks -o yaml

# Check which pods are using Vertex AI secrets
kubectl get pods -n daybooks -o jsonpath='{range .items[*]}{.metadata.name}{"\t"}{.spec.volumes[*].secret.secretName}{"\n"}{end}' | grep vertex

# Setup Vertex AI from scratch (run setup script)
bash /home/dosh/Pictures/daybooks-pro/daybooks-pro/scripts/setup-vertex-ai.sh
```

### Verify Vertex AI Integration

```bash
# Test Vertex AI access from a pod
kubectl exec -it -n daybooks deployment/qa-agent -- python3 -c "
import vertexai
from vertexai.generative_models import GenerativeModel
vertexai.init(project='daybooks-483115', location='us-central1')
model = GenerativeModel('gemini-1.5-flash')
response = model.generate_content('Hello, test')
print(response.text)
"

# Check environment variables in AI pods
kubectl exec -it -n daybooks deployment/qa-agent -- env | grep -E 'VERTEX|GOOGLE|GEMINI'

# View logs for Vertex AI API calls
kubectl logs -n daybooks -l tier=ai-agents --tail=100 | grep -i vertex
```

---

## Troubleshooting

### Pod Not Starting
```bash
# Describe pod to see events
kubectl describe pod -n daybooks <pod-name>

# Check logs
kubectl logs -n daybooks <pod-name>

# Check previous container logs (if crashed)
kubectl logs -n daybooks <pod-name> --previous
```

### Service Not Accessible
```bash
# Check service endpoints
kubectl get endpoints -n daybooks <service-name>

# Test from within cluster
kubectl run -it --rm debug --image=curlimages/curl --restart=Never -n daybooks -- curl http://service-name:port/health
```

### Image Pull Errors
```bash
# Verify image exists
gcloud artifacts docker images list us-central1-docker.pkg.dev/daybooks-483115/daybooks-images

# Check image pull secret
kubectl get secrets -n daybooks

# Re-authenticate
gcloud auth configure-docker us-central1-docker.pkg.dev
```

---

## Health Checks

### Quick Health Check All Services
```bash
# From within cluster
for service in backend-api frontend print-server qa-agent; do
  echo "Checking $service..."
  kubectl run -it --rm test --image=curlimages/curl --restart=Never -n daybooks -- \
    curl -s http://$service/health || echo "Failed"
done
```

### External Health Check
```bash
# Frontend
curl https://daybooks.com

# Backend API
curl https://api.daybooks.com/health
```

---

## Resource Usage

### View Resource Consumption
```bash
# Pod resource usage
kubectl top pods -n daybooks

# Node resource usage
kubectl top nodes

# Detailed pod resources
kubectl describe pod -n daybooks <pod-name> | grep -A 5 "Limits"
```

### Update Resource Limits
```bash
# Edit deployment
kubectl edit deployment/backend-api -n daybooks

# Or patch directly
kubectl patch deployment backend-api -n daybooks --patch '
spec:
  template:
    spec:
      containers:
      - name: backend-api
        resources:
          limits:
            memory: "2Gi"
            cpu: "2000m"
'
```

---

## Secrets Management

### View Secrets
```bash
kubectl get secrets -n daybooks
```

### Create Secret
```bash
kubectl create secret generic my-secret -n daybooks \
  --from-literal=username=admin \
  --from-literal=password=secret123
```

### Use Secret in Deployment
```yaml
env:
- name: DATABASE_PASSWORD
  valueFrom:
    secretKeyRef:
      name: my-secret
      key: password
```

---

## Backup & Restore

### Backup Database
```bash
# Port forward to PostgreSQL
kubectl port-forward -n daybooks service/backend 5432:5432 &

# Dump database
pg_dump -h localhost -U postgres daybooks_db > backup_$(date +%Y%m%d).sql
```

### Backup Deployments
```bash
# Export all deployments
kubectl get deployments -n daybooks -o yaml > deployments_backup.yaml

# Export all services
kubectl get services -n daybooks -o yaml > services_backup.yaml

# Export all configmaps
kubectl get configmaps -n daybooks -o yaml > configmaps_backup.yaml
```

---

## Monitoring & Observability

### Access Prometheus
```bash
# Port forward to access locally
kubectl port-forward -n monitoring service/prometheus 9090:9090

# Then open in browser: http://localhost:9090

# Query examples:
# - CPU usage: rate(container_cpu_usage_seconds_total[5m])
# - Memory usage: container_memory_usage_bytes
# - Request rate: rate(http_requests_total[5m])
```

### Access Grafana
```bash
# Port forward to access locally
kubectl port-forward -n monitoring service/grafana 3000:3000

# Then open in browser: http://localhost:3000
# Default credentials:
Username: admin
Password: admin123

# Available Dashboards:
# - Kubernetes Cluster Overview
# - Pod Resource Usage
# - Service Health
# - AI Agents Performance
```

### View Metrics for Specific Services
```bash
# Check if service is being scraped by Prometheus
kubectl get pods -n daybooks --show-labels | grep app=qa-agent

# View service metrics endpoint
kubectl port-forward -n daybooks service/qa-agent 8090:8090
curl http://localhost:8090/metrics
```

### Check Monitoring Stack Status
```bash
# View all monitoring pods
kubectl get pods -n monitoring

# Check Prometheus targets
kubectl port-forward -n monitoring service/prometheus 9090:9090 &
curl http://localhost:9090/api/v1/targets | jq .

# Restart monitoring services if needed
kubectl rollout restart deployment/prometheus -n monitoring
kubectl rollout restart deployment/grafana -n monitoring
```

---

## CI/CD

### Manual Deploy
```bash
# Pull latest code
git pull origin main

# Build image
docker build -t us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/backend:v1.0.15 apps/backend

# Push image
docker push us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/backend:v1.0.15

# Update deployment
kubectl set image deployment/backend-api backend-api=us-central1-docker.pkg.dev/daybooks-483115/daybooks-images/backend:v1.0.15 -n daybooks

# Watch rollout
kubectl rollout status deployment/backend-api -n daybooks
```

### Rollback
```bash
# View rollout history
kubectl rollout history deployment/backend-api -n daybooks

# Rollback to previous version
kubectl rollout undo deployment/backend-api -n daybooks

# Rollback to specific revision
kubectl rollout undo deployment/backend-api -n daybooks --to-revision=2
```

---

## Emergency Procedures

### Service Down
1. Check pod status: `kubectl get pods -n daybooks`
2. View logs: `kubectl logs -n daybooks <pod-name>`
3. Restart: `kubectl rollout restart deployment/<service> -n daybooks`
4. If persists, rollback: `kubectl rollout undo deployment/<service> -n daybooks`

### High Load
1. Scale up: `kubectl scale deployment/<service> -n daybooks --replicas=10`
2. Check resources: `kubectl top pods -n daybooks`
3. Monitor logs: `kubectl logs -n daybooks -l app=<service> --tail=100`

### Database Issues
1. Check connection: `kubectl exec -it -n daybooks <backend-pod> -- env | grep DATABASE`
2. Test connectivity: `kubectl exec -it -n daybooks <backend-pod> -- nc -zv postgres-host 5432`
3. Check PostgreSQL logs

---

## Contact Information

**Platform Engineer**: Zahir Iqbal

**Infrastructure Details**:
- **Cluster**: daybooks-cluster (GKE, us-central1)
- **Project**: daybooks-483115
- **Primary Namespace**: daybooks
- **Monitoring Namespace**: monitoring


**Production URLs**:
- Frontend: https://daybooks.com
- API: https://api.daybooks.com
`

---

**Deployment Date**: January 8, 2026
**Status**: Production Ready - All Services Operational
**Prepared by**: Zahir Iqbal
