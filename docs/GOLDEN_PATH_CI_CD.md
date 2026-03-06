# Golden Path: CI/CD for DAYBOOKS Platform Modules

This guide describes the standardized CI/CD workflow ("golden path") for all DAYBOOKS platform modules. Every team should follow these conventions to ensure consistent quality, security, and deployment practices.

---

## Architecture Overview

```
.github/
├── actions/                    # Composite actions (reusable steps)
│   ├── setup-language/         # Node/Python/Go environment setup
│   ├── prisma-migrate/         # Prisma client generation + migration
│   ├── docker-build/           # Build & push Docker images to GHCR
│   └── notify-slack/           # Formatted Slack notifications
├── workflows/
│   ├── templates/              # Reusable workflow templates
│   │   ├── module-ci.yml       # CI: lint → test → security → build
│   │   └── module-cd.yml       # CD: docker build → deploy → verify
│   ├── inventory-agent-ci.yml  # Example: Python agent CI
│   ├── inventory-agent-cd.yml  # Example: Python agent CD
│   ├── backend-ci.yml          # Example: TypeScript backend CI
│   ├── web-ci.yml              # Example: Next.js frontend CI
│   └── production-agent-ci.yml # Example: Python agent CI
```

---

## Quick Start

### 1. Create a CI Workflow

Create `.github/workflows/<module>-ci.yml` in the repo root:

```yaml
name: My Module CI

on:
  push:
    branches: [main, develop]
    paths:
      - 'services/my-module/**'
  pull_request:
    branches: [main, develop]
    paths:
      - 'services/my-module/**'

concurrency:
  group: ci-my-module-${{ github.ref }}
  cancel-in-progress: true

jobs:
  ci:
    uses: ./.github/workflows/templates/module-ci.yml
    with:
      module_name: my-module
      module_path: services/my-module
      language: python        # or: typescript, go
      run_integration_tests: true
    secrets: inherit
```

### 2. Create a CD Workflow

Create `.github/workflows/<module>-cd.yml`:

```yaml
name: My Module CD

on:
  push:
    branches: [main]
    paths:
      - 'services/my-module/**'
  workflow_dispatch:
    inputs:
      environment:
        description: 'Target environment'
        required: true
        type: choice
        options: [dev, staging, production]

jobs:
  ci:
    uses: ./.github/workflows/templates/module-ci.yml
    with:
      module_name: my-module
      module_path: services/my-module
      language: python
    secrets: inherit

  deploy:
    needs: ci
    uses: ./.github/workflows/templates/module-cd.yml
    with:
      module_name: my-module
      module_path: services/my-module
      dockerfile_path: services/my-module/Dockerfile
      environment: staging
      deploy_method: hetzner   # or: k8s
    secrets: inherit
```

That's it. The templates handle everything else.

---

## What the Golden Path Provides

### Continuous Integration (`module-ci.yml`)

| Stage | What it does | Required |
|-------|-------------|----------|
| **Lint** | ESLint/Ruff/golangci-lint + format checks | ✅ |
| **Test** | Unit tests with coverage upload to Codecov | ✅ |
| **Integration Test** | Tests against Postgres 16 + Redis 7 | Optional |
| **Security** | Trivy filesystem scan + dependency audit | ✅ (default) |
| **SonarQube** | Static analysis + quality gate | Optional |
| **Build** | Compile/package the module | ✅ |
| **Notify** | Slack alert on pipeline result | Optional |

### Continuous Deployment (`module-cd.yml`)

| Stage | What it does | Required |
|-------|-------------|----------|
| **Build Image** | Multi-stage Docker build with GHCR push + Trivy scan | ✅ |
| **Deploy (K8s)** | Apply K8s manifests + rolling update + health check | If `deploy_method: k8s` |
| **Deploy (Hetzner)** | SSH deploy + docker compose restart | If `deploy_method: hetzner` |
| **Notify** | Slack alert with deploy status | Optional |

---

## Composite Actions Reference

### `setup-language`

Sets up the correct language runtime with caching.

```yaml
- uses: ./.github/actions/setup-language
  with:
    language: python          # typescript | python | go
    node_version: '20'        # default: 20
    python_version: '3.11'    # default: 3.11
    go_version: '1.21'        # default: 1.21
    pnpm_version: '9.1.0'     # default: 9.1.0
```

### `prisma-migrate`

Generates the Prisma client and runs database migrations.

```yaml
- uses: ./.github/actions/prisma-migrate
  with:
    database_url: ${{ secrets.DATABASE_URL }}
    working_directory: backend   # default: backend
```

### `docker-build`

Builds and pushes a Docker image with layer caching.

```yaml
- uses: ./.github/actions/docker-build
  with:
    image_name: my-module
    dockerfile: services/my-module/Dockerfile
    context: .
    push: 'true'
```

### `notify-slack`

Sends a formatted notification to Slack.

```yaml
- uses: ./.github/actions/notify-slack
  with:
    webhook_url: ${{ secrets.SLACK_WEBHOOK }}
    title: 'CI Pipeline — my-module'
    status: success
    module_name: my-module
```

---

## Configuration Options

### Language Support

**Python:**
```yaml
language: python
python_version: '3.11'
```

**TypeScript / Node.js:**
```yaml
language: typescript
node_version: '20'
```

**Go:**
```yaml
language: go
go_version: '1.21'
```

### Security Scanning

```yaml
run_security_scan: true       # Trivy + dependency audit (default: true)
```

### Integration Tests

```yaml
run_integration_tests: true   # Spins up Postgres 16 + Redis 7
```

Environment variables provided:
- `DATABASE_URL=postgresql://postgres:postgres@localhost:5432/daybooks_test`
- `REDIS_URL=redis://localhost:6379`

### SonarQube

Requires `SONAR_TOKEN` secret:
```yaml
secrets:
  SONAR_TOKEN: ${{ secrets.SONAR_TOKEN }}
```

---

## Environment Strategy

### Branch → Environment Mapping

| Branch | Environment | Auto-Deploy | Approval |
|--------|-------------|-------------|----------|
| `develop` | dev | ✅ Yes | None |
| `main` | staging | ✅ Yes | None |
| Manual dispatch | production | ❌ No | Required |

### Required Secrets per Environment

| Secret | Description | Dev | Staging | Prod |
|--------|-------------|-----|---------|------|
| `HETZNER_SSH_KEY` | SSH key for deploy user | ✅ | ✅ | ✅ |
| `HETZNER_HOST_DEV` | Dev server IP | ✅ | | |
| `HETZNER_HOST_STAGING` | Staging server IP | | ✅ | |
| `HETZNER_HOST_PROD` | Production server IP | | | ✅ |
| `SLACK_WEBHOOK` | Slack notifications | ✅ | ✅ | ✅ |
| `SONAR_TOKEN` | SonarQube analysis | ✅ | ✅ | ✅ |
| `CODECOV_TOKEN` | Coverage uploads | ✅ | ✅ | ✅ |

For GKE deployments, also provide `GCP_PROJECT_ID`, `GCP_SA_KEY`, `GKE_CLUSTER`, `GKE_ZONE`.

---

## Testing Requirements

### Unit Tests

**Python modules:**
```bash
pytest --cov=. --cov-report=xml --junitxml=test-results.xml -v
```

**TypeScript modules:**
```bash
pnpm test -- --coverage --passWithNoTests
```

**Minimum coverage:** 80% (enforced by Codecov/SonarQube gates)

### Integration Tests

Place integration tests in `tests/integration/` (Python) or use `pnpm test:integration` (TypeScript).

The CI template automatically provisions:
- PostgreSQL 16 on `localhost:5432`
- Redis 7 on `localhost:6379`

---

## Security Requirements

### Automated Checks

1. **Trivy** — filesystem + container vulnerability scanning
2. **pip-audit / pnpm audit** — dependency vulnerability detection
3. **SonarQube** — SAST, code smells, security hotspots
4. **SARIF upload** — results visible in GitHub Security tab

### Security Gates

PRs are blocked if:
- Critical vulnerabilities detected by Trivy
- SonarQube quality gate fails (if configured)
- Secrets detected in code (GitGuardian / GitHub secret scanning)

---

## Deployment Process

### Build Phase

```
Code Push → CI Pipeline → Docker Build → Push to GHCR → Image Scan
```

### Deploy Phase (Hetzner)

```
SSH → docker pull → docker tag → docker compose up -d → health check
```

### Deploy Phase (Kubernetes)

```
Auth GCP → Apply manifests → Set image → Rollout status → Smoke test
```

### Rollback

**Automatic:** Kubernetes automatically rolls back if pods fail health checks.

**Manual (Hetzner):**
```bash
ssh deploy@daybooks-app "cd /opt/daybooks-platform && docker compose up -d --no-deps <module>"
```

**Manual (Kubernetes):**
```bash
kubectl rollout undo deployment/my-module -n daybooks
```

---

## Notifications

### Slack Integration

Configure `SLACK_WEBHOOK` secret for notifications on:
- ❌ CI failures
- ✅ Successful deployments
- ⚠️ Security issues found

### Notification Format

```
✅ CI Pipeline — inventory-agent
Module:  inventory-agent
Status:  success
Branch:  main
Commit:  abc1234
Triggered by user123 via push
```

---

## Troubleshooting

### CI Pipeline Fails

```bash
# View workflow run logs
gh run list --workflow=inventory-agent-ci.yml
gh run view <run-id>

# Re-run failed jobs only
gh run rerun <run-id> --failed
```

### Deployment Fails

```bash
# Hetzner: Check service status
ssh deploy@daybooks-app "docker compose ps"
ssh deploy@daybooks-app "docker compose logs --tail 50 my-module"

# Kubernetes: Check pod status
kubectl get pods -n daybooks -l app=my-module
kubectl logs -n daybooks deployment/my-module
kubectl describe deployment my-module -n daybooks
```

### Image Build Fails

```bash
# Test build locally
docker build -f services/my-module/Dockerfile .

# Check cache usage
docker buildx du
```

---

## Best Practices

1. **Fast feedback** — Keep unit tests under 5 minutes. Use `--passWithNoTests` for new modules.
2. **No flaky tests** — If a test is flaky, fix it or delete it. Never `continue-on-error` on tests.
3. **Path filtering** — Always use `paths:` in triggers so only affected modules run CI.
4. **Concurrency control** — Use `concurrency` groups to cancel stale runs.
5. **`secrets: inherit`** — Prefer this over listing individual secrets to reduce maintenance.
6. **Separate CI and CD** — CI runs on every push/PR. CD only on main/develop merge.

---

## Working Examples

| Module | Language | CI | CD |
|--------|----------|----|----|
| `services/inventory-agent` | Python | `inventory-agent-ci.yml` | `inventory-agent-cd.yml` |
| `services/production-agent` | Python | `production-agent-ci.yml` | — |
| `backend` | TypeScript | `backend-ci.yml` | — |
| `apps/web` | TypeScript | `web-ci.yml` | — |

---

## Support

- Slack: `#platform-ci-cd`
- Docs: `docs/GOLDEN_PATH_CI_CD.md` (this file)
- Templates: `.github/workflows/templates/`
- Actions: `.github/actions/`
