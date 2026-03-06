---
id: ci-cd
title: CI/CD Guide
sidebar_position: 5
---

# CI/CD Guide

DAYBOOKS uses reusable GitHub Actions workflow templates (the "golden path") for consistent CI/CD across all modules.

## Golden Path Overview

```
Code Push → CI (lint, test, security, build) → CD (docker, deploy, verify)
```

### CI Pipeline (`module-ci.yml`)

| Stage | Description |
|-------|-------------|
| **Lint** | ESLint (TS) / Ruff (Python) / golangci-lint (Go) |
| **Test** | Unit tests with coverage upload |
| **Integration** | Tests with Postgres 16 + Redis 7 (optional) |
| **Security** | Trivy scan + dependency audit |
| **SonarQube** | Static analysis (optional) |
| **Build** | Compile and package |
| **Notify** | Slack notification |

### CD Pipeline (`module-cd.yml`)

| Stage | Description |
|-------|-------------|
| **Build Image** | Multi-stage Docker build + GHCR push |
| **Deploy** | K8s rolling update or Hetzner SSH deploy |
| **Verify** | Health check + smoke test |
| **Notify** | Slack notification |

## Quick Start

Create a CI workflow for your module:

```yaml title=".github/workflows/my-module-ci.yml"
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

## Environment Strategy

| Branch | Environment | Auto-Deploy |
|--------|-------------|-------------|
| `develop` | dev | Yes |
| `main` | staging | Yes |
| Manual | production | Approval required |

## Full Documentation

See [Golden Path CI/CD](https://github.com/daybooks/platform/blob/main/docs/GOLDEN_PATH_CI_CD.md) for the complete reference.
