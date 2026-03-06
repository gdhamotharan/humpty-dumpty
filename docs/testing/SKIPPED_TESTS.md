# Skipped Tests Resolution Guide

**Principal Test Automation Architect's Rule:**
> "Every test must either pass reliably or be deleted. Skipped tests are not allowed in production code."

## Policy

**Skipped tests are technical debt.** They represent:
- Broken functionality that needs fixing
- Flaky tests that need stabilization
- External dependency issues that need mocking
- Incomplete features that need proper test coverage

All tests in the main branch must either:
1. ✅ **Pass reliably** - Run consistently without flakiness
2. ❌ **Be deleted** - If the test is obsolete or the feature was removed

## Skipped Test Patterns

### Patterns to Avoid

```typescript
// ❌ DO NOT USE - These patterns indicate technical debt
describe.skip('MyFeature', () => { ... });
it.skip('should do something', () => { ... });
test.skip('important test', () => { ... });
xdescribe('MyFeature', () => { ... });
xit('should do something', () => { ... });
xtest('important test', () => { ... });
```

### Acceptable Alternatives

```typescript
// ✅ CONDITIONAL EXECUTION - Based on environment
const REQUIRES_DATABASE = process.env.DATABASE_URL !== undefined;
(REQUIRES_DATABASE ? describe : describe.skip)('Database Tests', () => { ... });

// ✅ ENVIRONMENT CHECKS - Skip with clear reason
const RUN_LIVE_TESTS = process.env.SAP_INTEGRATION_TESTS === 'true';
(RUN_LIVE_TESTS ? describe : describe.skip)('SAP Live Tests', () => { ... });

// ✅ MOCK TESTS - Always run with mocks, conditionally run live tests
describe('API Integration', () => {
  describe('with mocks (always runs)', () => { /* ... */ });
  
  (hasLiveCredentials ? describe : describe.skip)('with live API', () => { /* ... */ });
});
```

## Common Issues and Fixes

### 1. Flaky Tests (Timing Issues)

**Problem:** Test fails intermittently due to race conditions.

**Symptoms:**
- Passes locally, fails in CI
- Fails 20-30% of the time
- Involves setTimeout, network calls, or async operations

**Solution:**

```typescript
// ❌ BEFORE: Race condition with setTimeout
it.skip('should create user', async () => {
  const promise = userService.create({ email: 'test@example.com' });
  setTimeout(() => {
    expect(mockRepository.create).toHaveBeenCalled();
  }, 100);
  await promise;
});

// ✅ AFTER: Proper async/await
it('should create user', async () => {
  const result = await userService.create({ email: 'test@example.com' });
  
  expect(mockRepository.create).toHaveBeenCalledWith(
    expect.objectContaining({ email: 'test@example.com' })
  );
  expect(result.id).toBeDefined();
});
```

### 2. External Dependencies

**Problem:** Test requires database, Redis, or external API.

**Symptoms:**
- Works when services are running
- Fails in clean CI environment
- Requires specific configuration

**Solution:**

```typescript
// ❌ BEFORE: Requires real database
describe.skip('UserService', () => {
  it('should fetch users', async () => {
    const users = await prisma.user.findMany();
    expect(users).toHaveLength(5);
  });
});

// ✅ AFTER: Use test fixtures
import { setupTestDatabase, testDataFactory } from '../fixtures/test-database';

describe('UserService', () => {
  const getDb = setupTestDatabase();

  it('should fetch users', async () => {
    const db = getDb();
    await testDataFactory.createUser(db.getClient(), db.getTenantId());
    
    const users = await prisma.user.findMany({
      where: { tenantId: db.getTenantId() }
    });
    expect(users.length).toBeGreaterThan(0);
  });
});
```

### 3. SAP/External API Tests

**Problem:** Test requires real SAP connection.

**Solution:**

```typescript
// ❌ BEFORE: Always skipped
describe.skip('SAP Integration', () => { ... });

// ✅ AFTER: Mocked by default, live tests conditional
import { createMockSAPClient } from '../__mocks__/sap-client.mock';

describe('SAP Integration', () => {
  // Always runs with mocks
  describe('with mocks', () => {
    const mockClient = createMockSAPClient();
    
    it('should fetch materials', async () => {
      const result = await mockClient.readTable('MARA', ['MATNR'], [], 10);
      expect(result.rows).toHaveLength(5);
    });
  });

  // Only runs when SAP credentials are available
  const RUN_LIVE = process.env.SAP_INTEGRATION_TESTS === 'true';
  (RUN_LIVE ? describe : describe.skip)('with live connection', () => {
    it('should connect to real SAP', async () => {
      // Live test code
    });
  });
});
```

### 4. Performance Tests

**Problem:** Tests are slow and block CI.

**Solution:**

```typescript
// ❌ BEFORE: Conditionally skipped
const runPerformanceTests = process.env.RUN_PERF === 'true';
(runPerformanceTests ? describe : describe.skip)('Performance', () => { ... });

// ✅ AFTER: Separate test suite
// File: myservice.performance.test.ts
describe('Performance Tests', () => {
  it('should handle 1000 requests', async () => {
    // Performance test code
  }, 30000);
});

// Run with: pnpm test:performance
```

## Running Different Test Suites

```bash
# Unit tests (fast, no external dependencies)
pnpm test:unit

# Integration tests (requires database/Redis)
pnpm test:integration

# E2E tests (full stack with containers)
pnpm test:e2e

# Performance tests (benchmarks)
pnpm test:performance

# All tests
pnpm test:all

# Audit for skipped tests
pnpm test:audit-skips
```

## Test File Organization

```
src/
  __tests__/
    *.test.ts              # Unit tests (always run)
    e2e/
      *.test.ts            # E2E tests (require full stack)
    integration/
      *.test.ts            # Integration tests (require DB)
    fixtures/
      test-database.ts     # Database test helpers
      test-environment.ts  # E2E environment setup
    services/
      *.test.ts            # Service unit tests
    security/
      *.test.ts            # Security tests
```

## Fixing a Skipped Test

### Step-by-Step Process

1. **Identify why it's skipped**
   ```bash
   git log -p --all -S "describe.skip" -- path/to/test.spec.ts
   ```

2. **Understand the failure**
   - Remove `.skip` temporarily
   - Run the test: `pnpm test path/to/test.spec.ts`
   - Analyze the error message

3. **Apply appropriate fix**
   - Add test fixtures for dependencies
   - Fix async/await issues
   - Mock external services
   - Move to appropriate test suite

4. **Verify fix**
   ```bash
   # Run test multiple times to ensure no flakiness
   pnpm test path/to/test.spec.ts
   pnpm test path/to/test.spec.ts
   pnpm test path/to/test.spec.ts
   ```

5. **Enable in CI**
   - Commit changes
   - Verify CI passes

## Test Maintenance Schedule

### Weekly
- Review test execution time
- Identify flaky tests (< 95% pass rate)
- Update test fixtures

### Monthly
- Review test coverage
- Refactor slow tests
- Update mocks for API changes

### Quarterly
- Audit skipped tests
- Review conditional skip patterns
- Update test infrastructure

## CI/CD Integration

The CI pipeline includes:

1. **Skipped Tests Audit** - Counts and reports skipped tests
2. **Unit Tests** - Run in parallel, fast feedback
3. **Integration Tests** - Run with database services
4. **E2E Tests** - Run with full stack (scheduled/on-demand)
5. **Performance Tests** - Run on schedule or with `[perf]` commit tag

## Pre-commit Hook

A pre-commit hook prevents new skipped tests from being committed:

```bash
# .husky/pre-commit
#!/bin/sh

# Check for skipped tests in staged files
SKIPPED=$(git diff --cached --name-only | \
  grep -E '\.(test|spec)\.(ts|tsx)$' | \
  xargs grep -l "describe\.skip\|it\.skip\|xdescribe\|xit" 2>/dev/null || true)

if [ -n "$SKIPPED" ]; then
  echo "❌ COMMIT BLOCKED: Found skipped tests"
  echo ""
  echo "Files with skipped tests:"
  echo "$SKIPPED"
  echo ""
  echo "Fix or remove skipped tests before committing."
  exit 1
fi
```

## Resources

- [Test Database Fixture](../backend/src/__tests__/fixtures/test-database.ts)
- [E2E Test Environment](../backend/src/__tests__/fixtures/test-environment.ts)
- [SAP Mock Client](../apps/migration-toolkit/tests/__mocks__/sap-client.mock.ts)
- [Audit Script](../scripts/audit-skipped-tests.ps1)
- [CI Workflow](../.github/workflows/quality.yml)

## Contact

For questions about test infrastructure, contact the Test Automation Team.
