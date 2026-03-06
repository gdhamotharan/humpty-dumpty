# Secrets Management Guide

## Overview

The Daybooks Platform uses **AWS Secrets Manager** for production secrets management with **Kubernetes External Secrets Operator** for secure injection into pods. This guide covers the complete secrets lifecycle from generation to rotation.

## Architecture

```
┌─────────────────────┐     ┌─────────────────────┐     ┌─────────────────────┐
│   AWS Secrets       │────▶│  External Secrets   │────▶│  Kubernetes Secret  │
│   Manager           │     │  Operator           │     │  (daybooks-secrets)      │
└─────────────────────┘     └─────────────────────┘     └─────────────────────┘
         │                           │                           │
         │                           │                           │
         ▼                           ▼                           ▼
    IAM Policy              ClusterSecretStore              Pod Environment
    (read access)           (AWS integration)               (injected secrets)
```

## Quick Start

### 1. Generate Secrets

```bash
# Generate all secrets for production
pnpm tsx scripts/generate-secrets.ts generate-env production

# Output saved to .env.production.local
# ⚠️ NEVER commit this file to git!
```

### 2. Upload to AWS Secrets Manager

```bash
# Prerequisite: AWS CLI configured with appropriate permissions
aws configure

# Run setup script
./scripts/setup-secrets-manager.sh production us-east-1

# Or manually upload
aws secretsmanager create-secret \
  --name daybooks/production/secrets \
  --secret-string file://.env.production.local \
  --region us-east-1
```

### 3. Configure Kubernetes

```bash
# Install External Secrets Operator
helm repo add external-secrets https://charts.external-secrets.io
helm install external-secrets external-secrets/external-secrets \
  -n external-secrets-system --create-namespace

# Create ClusterSecretStore
kubectl apply -f k8s/security/external-secrets/cluster-secret-store.yaml

# Create ExternalSecret for production
kubectl apply -f k8s/security/external-secrets/production.yaml

# Verify sync
kubectl get externalsecret daybooks-secrets -n daybooks-production
kubectl get secret daybooks-secrets -n daybooks-production
```

## Secret Types

| Secret | Format | Length | Purpose |
|--------|--------|--------|---------|
| `JWT_SECRET` | hex | 64 chars | JWT access token signing (HS256) |
| `JWT_REFRESH_SECRET` | hex | 64 chars | JWT refresh token signing |
| `SESSION_ENCRYPTION_KEY` | hex | 64 chars | Session data encryption (AES-256) |
| `ENCRYPTION_MASTER_KEY` | hex | 64 chars | PII/PHI field encryption |
| `AUDIT_SIGNING_KEY` | hex | 64 chars | Audit log HMAC chain |
| `API_SIGNING_KEY` | hex | 64 chars | API request signing |
| `CSRF_SECRET` | hex | 32 chars | CSRF token generation |
| `COOKIE_SECRET` | hex | 32 chars | Signed cookie verification |
| `DATABASE_PASSWORD` | alphanumeric | 32 chars | PostgreSQL authentication |
| `REDIS_PASSWORD` | alphanumeric | 32 chars | Redis authentication |

## Commands Reference

### Generate Secrets

```bash
# Generate .env file
pnpm tsx scripts/generate-secrets.ts generate-env production

# Generate AWS Secrets Manager JSON
pnpm tsx scripts/generate-secrets.ts generate-aws production

# Generate Kubernetes ExternalSecret YAML
pnpm tsx scripts/generate-secrets.ts generate-k8s production

# Generate ClusterSecretStore YAML
pnpm tsx scripts/generate-secrets.ts generate-store

# Validate existing .env file
pnpm tsx scripts/generate-secrets.ts validate
```

### Audit Secrets

```bash
# Run comprehensive audit
./scripts/audit-secrets.sh

# Checks performed:
# 1. Placeholder secrets in templates
# 2. Hardcoded secrets in code
# 3. .env files in git
# 4. .gitignore configuration
# 5. Weak secrets in local environment
# 6. Kubernetes secret configuration
# 7. Docker file secrets
# 8. CI/CD configuration
```

### AWS Secrets Manager

```bash
# Setup (creates/updates secret)
./scripts/setup-secrets-manager.sh production us-east-1

# Get secret value
aws secretsmanager get-secret-value \
  --secret-id daybooks/production/secrets \
  --region us-east-1

# Update secret
aws secretsmanager update-secret \
  --secret-id daybooks/production/secrets \
  --secret-string "$(cat .env.production.local)" \
  --region us-east-1

# Delete secret (careful!)
aws secretsmanager delete-secret \
  --secret-id daybooks/production/secrets \
  --force-delete-without-recovery
```

## Secret Rotation

### Recommended Schedule

| Secret Type | Rotation Period | Notes |
|-------------|-----------------|-------|
| JWT secrets | 90 days | Invalidates existing tokens |
| Encryption keys | 365 days | Requires re-encryption |
| Database passwords | 90 days | Coordinate with DBA |
| API keys | 90 days | Update integrations |

### Rotation Procedure

1. **Generate new secrets**
   ```bash
   pnpm tsx scripts/generate-secrets.ts generate-env production > .env.new
   ```

2. **Update AWS Secrets Manager**
   ```bash
   aws secretsmanager update-secret \
     --secret-id daybooks/production/secrets \
     --secret-string file://.env.new \
     --region us-east-1
   ```

3. **Wait for ExternalSecret sync** (up to 1 hour)
   ```bash
   # Force immediate sync
   kubectl annotate externalsecret daybooks-secrets \
     -n daybooks-production \
     force-sync="$(date +%s)" \
     --overwrite
   ```

4. **Rolling restart pods**
   ```bash
   kubectl rollout restart deployment -n daybooks-production
   ```

5. **Verify application health**
   ```bash
   kubectl get pods -n daybooks-production
   kubectl logs -f deployment/daybooks-backend -n daybooks-production
   ```

6. **Clean up**
   ```bash
   rm .env.new
   ```

### Automated Rotation (Optional)

Enable AWS Secrets Manager automatic rotation:

```bash
aws secretsmanager rotate-secret \
  --secret-id daybooks/production/secrets \
  --rotation-lambda-arn arn:aws:lambda:us-east-1:ACCOUNT:function:DaybooksSecretsRotation \
  --rotation-rules AutomaticallyAfterDays=90
```

## IAM Configuration

### Required IAM Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "AllowSecretsManagerRead",
      "Effect": "Allow",
      "Action": [
        "secretsmanager:GetSecretValue",
        "secretsmanager:DescribeSecret"
      ],
      "Resource": "arn:aws:secretsmanager:*:*:secret:daybooks/*"
    }
  ]
}
```

### IRSA Setup (EKS)

```bash
# Create IAM service account
eksctl create iamserviceaccount \
  --name external-secrets-sa \
  --namespace external-secrets-system \
  --cluster daybooks-production \
  --attach-policy-arn arn:aws:iam::ACCOUNT_ID:policy/DaybooksSecretsReadPolicy \
  --approve

# Verify
kubectl describe sa external-secrets-sa -n external-secrets-system
```

## Troubleshooting

### ExternalSecret Not Syncing

```bash
# Check ExternalSecret status
kubectl describe externalsecret daybooks-secrets -n daybooks-production

# Check External Secrets Operator logs
kubectl logs -n external-secrets-system deployment/external-secrets

# Verify ClusterSecretStore
kubectl describe clustersecretstore aws-secrets-manager

# Force sync
kubectl annotate externalsecret daybooks-secrets \
  -n daybooks-production \
  force-sync="$(date +%s)" \
  --overwrite
```

### Application Can't Access Secrets

```bash
# Verify Kubernetes Secret exists
kubectl get secret daybooks-secrets -n daybooks-production

# Check secret contents (base64 encoded)
kubectl get secret daybooks-secrets -n daybooks-production -o yaml

# Check pod environment
kubectl exec -it POD_NAME -n daybooks-production -- env | grep JWT

# Verify pod uses the secret
kubectl describe pod POD_NAME -n daybooks-production | grep -A5 "Environment"
```

### Validation Failures

```bash
# Run validation
pnpm tsx scripts/generate-secrets.ts validate

# Common issues:
# - Secret too short: Generate new secret with correct length
# - Placeholder detected: Replace with real value
# - Low entropy: Use cryptographically random generation
```

## Security Best Practices

### ✅ DO

- Use AWS Secrets Manager or HashiCorp Vault for all secrets
- Generate secrets using cryptographically secure random generators
- Rotate secrets every 90 days
- Use different secrets for each environment
- Enable CloudTrail logging for secret access
- Use IRSA for Kubernetes-to-AWS authentication
- Audit secret access regularly

### ❌ DON'T

- Commit secrets to git (even encrypted)
- Share secrets via email, chat, or other insecure channels
- Use weak/predictable secrets
- Reuse secrets across environments
- Store secrets in plain text files
- Log secrets in application logs
- Expose secrets in error messages

## Environment-Specific Configuration

### Production

```bash
# Secret name: daybooks/production/secrets
# Namespace: daybooks-production
# Refresh interval: 1 hour
# Deletion policy: Retain
```

### Staging

```bash
# Secret name: daybooks/staging/secrets
# Namespace: daybooks-staging
# Refresh interval: 15 minutes
# Deletion policy: Delete
```

### Development

```bash
# Use local .env file (not AWS)
# Generate with: pnpm tsx scripts/generate-secrets.ts generate-env development
# Copy to .env in project root
```

## Compliance

### Audit Trail

All secret access is logged via:
- AWS CloudTrail (Secrets Manager access)
- Kubernetes audit logs (Secret access)
- Application audit logs (secret validation)

### Access Control

- Secrets are accessible only to:
  - DevOps team (AWS console, CLI)
  - External Secrets Operator (via IRSA)
  - Application pods (via Kubernetes Secret)

### Encryption

- At rest: AWS Secrets Manager encryption (AES-256)
- In transit: TLS 1.3
- In Kubernetes: etcd encryption (configurable)

## Related Documentation

- [AWS Secrets Manager Documentation](https://docs.aws.amazon.com/secretsmanager/)
- [External Secrets Operator](https://external-secrets.io/)
- [Kubernetes Secrets Best Practices](https://kubernetes.io/docs/concepts/security/secrets-good-practices/)
- [IRSA Documentation](https://docs.aws.amazon.com/eks/latest/userguide/iam-roles-for-service-accounts.html)
