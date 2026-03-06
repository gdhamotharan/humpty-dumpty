---
id: kubernetes
title: Kubernetes
sidebar_position: 3
---

# Kubernetes Deployment

DAYBOOKS supports deployment to Kubernetes clusters, with manifests targeting Google Kubernetes Engine (GKE).

## Prerequisites

- GKE cluster (or any K8s 1.28+)
- `kubectl` configured
- Container images pushed to GHCR

## Namespace Setup

```bash
kubectl create namespace daybooks
kubectl config set-context --current --namespace=daybooks
```

## Deploy

```bash
# Apply base manifests
kubectl apply -k k8s/base/

# Apply environment overlay
kubectl apply -k k8s/overlays/production/
```

## Key Resources

| Resource | Replicas | CPU | Memory |
|----------|----------|-----|--------|
| `backend-api` | 3 | 500m | 1Gi |
| `web-frontend` | 2 | 250m | 512Mi |
| `data-fabric` | 2 | 250m | 512Mi |
| `uom-engine` | 2 | 100m | 256Mi |
| AI agents (each) | 1 | 250m | 512Mi |

## Health Checks

All services expose `/health` for liveness and readiness probes:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

## Monitoring

- Prometheus scrapes `/metrics` from all services
- Grafana dashboards in `grafana/dashboards/`
- Alerts configured for error rates, latency, and resource usage
