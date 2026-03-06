---
id: testing
title: Testing Guide
sidebar_position: 4
---

# Testing Guide

DAYBOOKS uses a multi-layer testing strategy across TypeScript and Python.

## Testing Pyramid

```
        ╱ E2E Tests ╲         (few, slow, high confidence)
       ╱─────────────╲
      ╱ Integration    ╲      (some, medium speed)
     ╱─────────────────╲
    ╱   Unit Tests       ╲    (many, fast, focused)
   ╱─────────────────────╲
```

## TypeScript (Backend + Frontend)

### Test Runner: Jest

```bash
# Run all tests
pnpm test

# Run with coverage
pnpm test:coverage

# Run specific test file
pnpm test -- --testPathPattern="crm.test"
```

### Unit Test Example

```typescript title="backend/src/__tests__/crm.test.ts"
import { describe, it, expect, beforeAll } from '@jest/globals';

describe('CRM Service', () => {
  it('should create an account', async () => {
    const result = await crmService.createAccount({
      name: 'Acme Corp',
      industry: 'Technology',
    });

    expect(result.id).toBeDefined();
    expect(result.name).toBe('Acme Corp');
  });
});
```

### Integration Tests

Integration tests use real database connections:

```bash
# Requires DATABASE_URL
pnpm test:e2e
```

## Python (AI Agents)

### Test Runner: pytest

```bash
# Run all tests
pytest -v

# With coverage
pytest --cov=app --cov-report=term-missing

# Specific test
pytest tests/test_main.py -v
```

### Unit Test Example

```python title="tests/test_main.py"
import pytest
from httpx import AsyncClient, ASGITransport
from app.main import app

@pytest.fixture
async def client():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as c:
        yield c

@pytest.mark.asyncio
async def test_health(client):
    resp = await client.get("/health")
    assert resp.status_code == 200
    assert resp.json()["status"] == "ok"
```

## Coverage Targets

| Module Type | Minimum | Target |
|-------------|---------|--------|
| Backend routes | 60% | 80% |
| Shared packages | 70% | 90% |
| AI agents | 50% | 75% |
| Frontend components | 40% | 70% |

## CI Integration

The golden-path CI template runs tests automatically:

```yaml
uses: ./.github/workflows/templates/module-ci.yml
with:
  module_name: my-module
  language: python
  run_integration_tests: true  # Spins up Postgres + Redis
```

Coverage reports are uploaded to Codecov for tracking.
