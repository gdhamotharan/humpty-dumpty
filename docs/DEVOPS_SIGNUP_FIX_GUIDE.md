# Fix Signup Error - DevOps Steps

## Issue
Signup fails with "An error occurred during signup" - missing DATABASE_URL in frontend deployment.

---

## CI/CD Status

**⚠️ CI/CD requires GitHub Secrets to be configured:**

| Secret | Description | Status |
|--------|-------------|--------|
| `KUBE_CONFIG_PRODUCTION` | Base64-encoded kubectl config for GKE | Required |
| `KUBE_CONFIG_STAGING` | Base64-encoded kubectl config for staging | Optional |
| `PRODUCTION_URL` | `https://www.daybooks.com` | Required |
| `STAGING_API_URL` | `https://api.staging.daybooks.com` | Optional |

**To enable automatic deployments:**
1. Go to GitHub repo → Settings → Secrets and variables → Actions
2. Add `KUBE_CONFIG_PRODUCTION` (run `cat ~/.kube/config | base64` on your local machine with GKE access)

**Current deployment names mismatch:**
- CI/CD uses: `daybooks-backend`, `daybooks-web`
- K8s has: `backend-api`, `frontend-web`

---

## Email Not Sending - DaybooksMail Fix

**The backend needs the DaybooksMail API key configured:**

### 1. Create DaybooksMail secret in GCP
```bash
# Set your project
gcloud config set project YOUR-PROJECT-ID

# Create the DaybooksMail API key secret
echo -n "em_your-daybooksmail-api-key" | gcloud secrets create daybooks-production-daybooks-email-api-key --data-file=-

# Verify it was created
gcloud secrets list | grep daybooks-email
```

### 2. Grant access to GKE service account
```bash
# Get your GKE service account email
SA_EMAIL=$(gcloud container clusters describe YOUR-CLUSTER --zone YOUR-ZONE --format='value(nodeConfig.serviceAccount)')

# Grant access to read secrets
gcloud secrets add-iam-policy-binding daybooks-production-daybooks-email-api-key \
    --member="serviceAccount:$SA_EMAIL" \
    --role="roles/secretmanager.secretAccessor"
```

### 3. Restart backend to pick up the secret
```bash
kubectl rollout restart deployment/backend-api -n daybooks-production
kubectl rollout status deployment/backend-api -n daybooks-production
```

### 4. Verify the secret is available
```bash
kubectl exec -it deploy/backend-api -n daybooks-production -- printenv | grep DAYBOOKS_EMAIL
```

---

## Manual Deployment Steps

### 1. Pull latest code
```bash
git pull origin main
```

### 2. Update DATABASE_URL in ExternalSecret
Edit `k8s/security/external-secrets/gcp-production.yaml` line 104 - replace `PROJECT_ID:REGION` with your actual values:
```yaml
DATABASE_URL: "postgresql://daybooks_user:{{ .database_password }}@/daybooks_production?host=/cloudsql/YOUR-PROJECT:YOUR-REGION:daybooks-production-db&sslmode=require"
```

### 3. Apply the configurations
```bash
kubectl apply -f k8s/security/external-secrets/gcp-production.yaml
kubectl apply -f k8s/deployments/frontend-web.yaml
```

### 4. Restart frontend pods
```bash
kubectl rollout restart deployment/frontend-web -n daybooks-production
kubectl rollout status deployment/frontend-web -n daybooks-production
```

### 5. Verify
```bash
kubectl get pods -n daybooks-production -l app=frontend-web
kubectl logs -n daybooks-production -l app=frontend-web --tail=20
```

### 6. Test signup on the live site

---

**If secrets don't exist yet**, create them first:
```bash
gcloud config set project YOUR-PROJECT-ID
openssl rand -hex 32 | gcloud secrets create daybooks-production-jwt-secret --data-file=-
echo -n "YOUR_DB_PASSWORD" | gcloud secrets create daybooks-production-database-password --data-file=-
```
