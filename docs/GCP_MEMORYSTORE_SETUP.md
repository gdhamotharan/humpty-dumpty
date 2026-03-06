# GCP Memorystore (Redis) Integration Guide

This guide explains how to configure the Daybooks Platform to use GCP Memorystore for Redis instead of a self-hosted Redis instance.

## Overview

The application uses Redis for:
- **Caching**: API response caching, method result caching
- **Rate Limiting**: Distributed rate limiting across pods
- **Session Storage**: Encrypted session data
- **Job Queues**: BullMQ for background job processing
- **Pub/Sub**: Real-time data synchronization

## Prerequisites

1. **GCP Project** with billing enabled
2. **GKE Cluster** running in the same VPC as Memorystore
3. **gcloud CLI** installed and authenticated
4. **kubectl** configured to access your GKE cluster
5. **external-secrets-operator** installed in the cluster

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        GCP Project                               │
│                                                                  │
│  ┌──────────────┐     ┌─────────────────────┐                   │
│  │   GKE        │     │  GCP Secret Manager │                   │
│  │   Cluster    │     │                     │                   │
│  │              │     │  daybooks-prod-redis-url │                   │
│  │ ┌──────────┐ │     │  daybooks-prod-jwt-*     │                   │
│  │ │ external │◄├─────┤  daybooks-prod-db-*      │                   │
│  │ │ secrets  │ │     └─────────────────────┘                   │
│  │ │ operator │ │                                               │
│  │ └────┬─────┘ │                                               │
│  │      │       │     ┌─────────────────────┐                   │
│  │      ▼       │     │  GCP Memorystore    │                   │
│  │ ┌──────────┐ │     │  (Redis)            │                   │
│  │ │ K8s      │ │     │                     │                   │
│  │ │ Secrets  │ │     │  IP: 10.x.x.x:6379  │                   │
│  │ └────┬─────┘ │     └──────────▲──────────┘                   │
│  │      │       │                │                               │
│  │      ▼       │                │ Private IP                    │
│  │ ┌──────────┐ │                │ (VPC Peering)                │
│  │ │ backend  │─┼────────────────┘                               │
│  │ │ -api     │ │                                               │
│  │ └──────────┘ │                                               │
│  └──────────────┘                                               │
└─────────────────────────────────────────────────────────────────┘
```

## Step 1: Create GCP Memorystore Instance

### Using gcloud CLI

```bash
# Set your project
export PROJECT_ID="your-project-id"
export REGION="us-central1"
export NETWORK="default"  # or your VPC network name

# Create a Standard tier instance (recommended for production)
gcloud redis instances create daybooks-production-redis \
    --project=$PROJECT_ID \
    --region=$REGION \
    --network=$NETWORK \
    --tier=standard \
    --size=5 \
    --redis-version=redis_7_0 \
    --display-name="Daybooks Production Redis"

# For staging (Basic tier is more cost-effective)
gcloud redis instances create daybooks-staging-redis \
    --project=$PROJECT_ID \
    --region=$REGION \
    --network=$NETWORK \
    --tier=basic \
    --size=1 \
    --redis-version=redis_7_0 \
    --display-name="Daybooks Staging Redis"
```

### Get the Instance IP

```bash
# Get the host IP for your Redis instance
gcloud redis instances describe daybooks-production-redis \
    --region=$REGION \
    --project=$PROJECT_ID \
    --format="get(host)"

# Example output: 10.128.0.3
```

### Enable AUTH (Recommended for Production)

```bash
# Enable AUTH on the instance
gcloud redis instances update daybooks-production-redis \
    --region=$REGION \
    --project=$PROJECT_ID \
    --enable-auth

# Get the AUTH string
gcloud redis instances get-auth-string daybooks-production-redis \
    --region=$REGION \
    --project=$PROJECT_ID

# Example output: AUTH_STRING: abc123def456...
```

## Step 2: Configure External Secrets

### Install External Secrets Operator

```bash
# Add the helm repo
helm repo add external-secrets https://charts.external-secrets.io
helm repo update

# Install the operator
helm install external-secrets external-secrets/external-secrets \
    -n external-secrets-system \
    --create-namespace \
    --set installCRDs=true
```

### Configure Workload Identity

```bash
# Create GCP service account
gcloud iam service-accounts create external-secrets-sa \
    --display-name="External Secrets Operator" \
    --project=$PROJECT_ID

# Grant Secret Manager access
gcloud projects add-iam-policy-binding $PROJECT_ID \
    --member="serviceAccount:external-secrets-sa@${PROJECT_ID}.iam.gserviceaccount.com" \
    --role="roles/secretmanager.secretAccessor"

# Link K8s SA to GCP SA (Workload Identity)
gcloud iam service-accounts add-iam-policy-binding \
    external-secrets-sa@${PROJECT_ID}.iam.gserviceaccount.com \
    --role="roles/iam.workloadIdentityUser" \
    --member="serviceAccount:${PROJECT_ID}.svc.id.goog[external-secrets-system/external-secrets-gcp-sa]"
```

### Update and Apply ClusterSecretStore

1. Edit `k8s/security/external-secrets/gcp-cluster-secret-store.yaml`
2. Replace `PROJECT_ID` with your actual GCP project ID
3. Update cluster location and name

```bash
# Apply the ClusterSecretStore
kubectl apply -f k8s/security/external-secrets/gcp-cluster-secret-store.yaml
```

## Step 3: Create Secrets in GCP Secret Manager

### Using the Setup Script (Recommended)

```bash
# Make the script executable
chmod +x scripts/gcp-secrets-setup.sh

# Run for production
./scripts/gcp-secrets-setup.sh \
    --environment production \
    --project-id $PROJECT_ID \
    --redis-host 10.128.0.3 \
    --redis-auth "your-auth-string"

# Run for staging
./scripts/gcp-secrets-setup.sh \
    --environment staging \
    --project-id $PROJECT_ID \
    --redis-host 10.128.0.4
```

### Manual Secret Creation

```bash
# Create Redis URL secret (no AUTH)
echo -n "redis://10.128.0.3:6379" | \
    gcloud secrets create daybooks-production-redis-url \
    --project=$PROJECT_ID \
    --data-file=-

# Create Redis URL secret (with AUTH)
echo -n "redis://:YOUR_AUTH_STRING@10.128.0.3:6379" | \
    gcloud secrets create daybooks-production-redis-url \
    --project=$PROJECT_ID \
    --data-file=-

# Create Redis URL secret (with TLS - port 6378)
echo -n "rediss://:YOUR_AUTH_STRING@10.128.0.3:6378" | \
    gcloud secrets create daybooks-production-redis-url \
    --project=$PROJECT_ID \
    --data-file=-
```

## Step 4: Deploy External Secrets

```bash
# Apply GCP external secrets configuration
kubectl apply -f k8s/security/external-secrets/gcp-production.yaml

# Verify the ExternalSecret is syncing
kubectl get externalsecret -n daybooks-production

# Expected output:
# NAME                 STORE                REFRESH INTERVAL   STATUS
# redis-credentials    gcp-secret-manager   1h                 SecretSynced
# daybooks-secrets          gcp-secret-manager   1h                 SecretSynced

# Verify the K8s secret was created
kubectl get secret redis-credentials -n daybooks-production

# Check the secret content (base64 decoded)
kubectl get secret redis-credentials -n daybooks-production -o jsonpath='{.data.url}' | base64 -d
```

## Step 5: Restart Application

```bash
# Restart the backend pods to pick up new secrets
kubectl rollout restart deployment/backend-api -n daybooks-production

# Watch the rollout
kubectl rollout status deployment/backend-api -n daybooks-production

# Check logs for Redis connection
kubectl logs -l app=backend-api -n daybooks-production --tail=50 | grep -i redis
```

## Verification

### Test Redis Connectivity from Pod

```bash
# Get a shell in a backend pod
kubectl exec -it deployment/backend-api -n daybooks-production -- sh

# Test connectivity (if netcat available)
nc -zv 10.128.0.3 6379

# Or check environment variable
printenv | grep REDIS
```

### Check Application Health

```bash
# Check the health endpoint
kubectl port-forward svc/backend-api 4000:4000 -n daybooks-production

# In another terminal
curl http://localhost:4000/health/ready
```

## Troubleshooting

### Error: ECONNREFUSED 127.0.0.1:6379

**Cause**: The `REDIS_URL` environment variable is not being injected into the container.

**Solutions**:
1. Verify the ExternalSecret is syncing:
   ```bash
   kubectl describe externalsecret redis-credentials -n daybooks-production
   ```

2. Verify the K8s secret exists:
   ```bash
   kubectl get secret redis-credentials -n daybooks-production
   ```

3. Verify the secret has the correct key:
   ```bash
   kubectl get secret redis-credentials -n daybooks-production -o yaml
   ```

4. Check the deployment references the correct secret:
   ```bash
   kubectl get deployment backend-api -n daybooks-production -o yaml | grep -A5 REDIS_URL
   ```

### Error: Connection timeout

**Cause**: VPC peering not configured or firewall rules blocking traffic.

**Solutions**:
1. Verify VPC peering is established:
   ```bash
   gcloud compute networks peerings list --network=$NETWORK
   ```

2. Check if the GKE nodes can reach the Memorystore IP:
   ```bash
   kubectl run test-redis --rm -it --image=redis:7-alpine -- redis-cli -h 10.128.0.3 ping
   ```

### Error: AUTH required

**Cause**: Memorystore has AUTH enabled but URL doesn't include auth string.

**Solution**: Update the secret with the AUTH string:
```bash
echo -n "redis://:YOUR_AUTH_STRING@10.128.0.3:6379" | \
    gcloud secrets versions add daybooks-production-redis-url --data-file=-
```

## Security Best Practices

1. **Enable AUTH**: Always enable AUTH for production Memorystore instances
2. **Use TLS**: Enable in-transit encryption for sensitive data
3. **Private IP Only**: Memorystore should only be accessible via private IP
4. **Least Privilege**: The external-secrets service account should only have `secretmanager.secretAccessor` role
5. **Secret Rotation**: Set up regular rotation of AUTH strings

## Cost Considerations

| Tier | Use Case | Monthly Cost (5GB) |
|------|----------|-------------------|
| Basic | Development/Staging | ~$35/month |
| Standard | Production (with replication) | ~$175/month |

For production workloads, Standard tier is recommended for automatic failover and data persistence.

## Support

For issues with this configuration:
1. Check the [GCP Memorystore documentation](https://cloud.google.com/memorystore/docs/redis)
2. Check the [External Secrets documentation](https://external-secrets.io/latest/)
3. Contact the DevOps team
