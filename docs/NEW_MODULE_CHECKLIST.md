# New Module Checklist

Use this checklist when creating a new DAYBOOKS platform module. Copy it into your PR description and check items off as you go.

---

## 1. Repository Setup

- [ ] Create module directory (`services/<name>/` for Python agents, `apps/<name>/` for TypeScript apps, `packages/<name>/` for shared libraries)
- [ ] Add `README.md` with purpose, setup instructions, and API surface
- [ ] Add `.gitignore` appropriate for language
- [ ] Add `Dockerfile` (multi-stage, non-root user, health check)
- [ ] Add to `pnpm-workspace.yaml` (TypeScript modules) or `pyproject.toml` (Python monorepo)

## 2. Code Quality

- [ ] Linting configured (ESLint for TS, Ruff for Python, golangci-lint for Go)
- [ ] Formatting configured (Prettier for TS, Ruff/Black for Python)
- [ ] Type checking enabled (`strict` in `tsconfig.json`, mypy for Python)
- [ ] Pre-commit hooks (optional but recommended — `husky` / `pre-commit`)
- [ ] EditorConfig or shared VS Code settings

## 3. Testing

- [ ] Unit tests written (target coverage: **>80%**)
- [ ] Integration tests in `tests/integration/` (if the module uses a database or external APIs)
- [ ] Test fixtures and factories for reproducible test data
- [ ] Test scripts in `package.json` (`test`, `test:integration`) or `pyproject.toml` (`[tool.pytest]`)

## 4. CI/CD — Golden Path

- [ ] Create `.github/workflows/<module>-ci.yml` using `module-ci.yml` template
- [ ] Create `.github/workflows/<module>-cd.yml` using `module-cd.yml` template (if deployable)
- [ ] Configure required secrets in GitHub repository settings
- [ ] Test CI pipeline on a feature branch before merging
- [ ] Verify Codecov / SonarQube integration (if available)

### Minimal CI workflow:

```yaml
name: My Module CI

on:
  push:
    branches: [main, develop]
    paths: ['services/my-module/**']
  pull_request:
    paths: ['services/my-module/**']

jobs:
  ci:
    uses: ./.github/workflows/templates/module-ci.yml
    with:
      module_name: my-module
      module_path: services/my-module
      language: python
    secrets: inherit
```

## 5. Documentation

- [ ] API docs (OpenAPI/Swagger for REST, docstrings for library code)
- [ ] Architecture decision record (ADR) for non-obvious design choices
- [ ] Usage examples (code snippets or curl commands)
- [ ] Environment variables documented in README or `.env.example`
- [ ] Add module to the relevant section in `docs/GOLDEN_PATH_CI_CD.md`

## 6. Containerization

- [ ] Dockerfile follows multi-stage build pattern
- [ ] Non-root user (`USER node` / `USER appuser`)
- [ ] Health check defined (`HEALTHCHECK CMD curl -f http://localhost:PORT/health`)
- [ ] `.dockerignore` excludes test files, docs, node_modules
- [ ] Image size under 500 MB (ideally under 200 MB)
- [ ] Add to `docker-compose.platform.yml` with proper service entry

## 7. Kubernetes / Infrastructure

- [ ] Deployment manifest in `k8s/services/<module>/`
- [ ] Service definition (ClusterIP or LoadBalancer)
- [ ] ConfigMap / Secret references
- [ ] Resource requests and limits set
- [ ] Readiness and liveness probes configured
- [ ] HPA (Horizontal Pod Autoscaler) if applicable

## 8. Observability

- [ ] Health check endpoint (`GET /health` returns `{ "status": "ok" }`)
- [ ] Structured JSON logging (use platform logger from `backend/src/utils/logger.ts` or Python `structlog`)
- [ ] Prometheus metrics endpoint (`/metrics`) or StatsD integration
- [ ] OpenTelemetry trace context propagation (pass `X-Trace-ID`)
- [ ] Grafana dashboard (optional for v1, required for production)
- [ ] Error alerting configured (Slack channel or PagerDuty)

## 9. Security

- [ ] No secrets hard-coded (use env vars or secret manager)
- [ ] Dependency scanning enabled via CI template (`run_security_scan: true`)
- [ ] Container scanning enabled via CD template (Trivy)
- [ ] HTTPS/TLS configured for external-facing services
- [ ] Input validation on all API endpoints (Zod for TS, Pydantic for Python)
- [ ] Authentication middleware applied (`authMiddleware({ required: true })`)
- [ ] Rate limiting on public endpoints

## 10. Platform Integration

- [ ] Module registered in Platform SDK (if applicable)
- [ ] Added to `docker-compose.platform.yml`
- [ ] Service mesh configuration (if inter-service communication needed)
- [ ] Event bus integration (RabbitMQ / Socket.IO topics documented)
- [ ] Database migrations added to `backend/prisma/schema.prisma` (if shared DB)

## 11. Go-Live

- [ ] Deploy to **dev** environment — verify basic functionality
- [ ] Run smoke tests (health check + one happy-path API call)
- [ ] Deploy to **staging** — full integration testing
- [ ] User acceptance testing (UAT) pass
- [ ] Deploy to **production** (manual approval via `workflow_dispatch`)
- [ ] Monitor error rates, latency, and resource usage for 24 hours

## 12. Post-Launch

- [ ] On-call rotation established (owner + backup)
- [ ] Runbook created (`docs/runbooks/<module>.md`) with common failure scenarios
- [ ] Performance baseline documented (p50/p95/p99 latency, RPS capacity)
- [ ] Cost monitoring configured (compute + storage + egress)
- [ ] Incident response process tested

---

## Module Directory Templates

### Python Agent

```
services/my-agent/
├── app/
│   ├── __init__.py
│   ├── main.py              # FastAPI entry point
│   ├── routes/
│   ├── services/
│   └── models/
├── tests/
│   ├── __init__.py
│   ├── test_main.py
│   └── integration/
├── Dockerfile
├── requirements.txt
├── pyproject.toml
├── .gitignore
└── README.md
```

### TypeScript Service

```
services/my-service/
├── src/
│   ├── index.ts             # Entry point
│   ├── routes/
│   ├── services/
│   └── types/
├── tests/
│   └── index.test.ts
├── Dockerfile
├── package.json
├── tsconfig.json
├── .gitignore
└── README.md
```

### Shared Package

```
packages/my-package/
├── src/
│   ├── index.ts
│   └── ...
├── tests/
├── package.json
├── tsconfig.json
└── README.md
```

---

## Support

- Golden path docs: `docs/GOLDEN_PATH_CI_CD.md`
- Workflow templates: `.github/workflows/templates/`
- Composite actions: `.github/actions/`
- Slack: `#platform-ci-cd`
