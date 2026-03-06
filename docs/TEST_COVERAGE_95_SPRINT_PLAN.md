# Test Coverage 95% Sprint Plan

## Current State (Baseline)

| Package | Source Lines | Test Lines | Tests | Stmts % | Branch % | Func % | Lines % |
|---------|-------------|------------|-------|---------|----------|--------|---------|
| Backend | 160,774 | 27,290 | 1,143 | 18.27% | 9.04% | 11.47% | 18.94% |
| API | 36,231 | 22,345 | 1,171 | 12.31% | 3.25% | 3.94% | 12.79% |
| **Total** | **197,005** | **49,635** | **2,314** | | | | |

## Target: 95% Coverage Across All Metrics

**Estimated tests needed**: ~6,000–8,000 additional tests
**Estimated test code**: ~120,000–160,000 additional lines
**Sprint duration**: 1 Copilot session per sprint

---

## Sprint 1 — Foundation: Utilities, Config & Core Lib (18% → 30%)

**Goal**: Cover all small, high-value shared modules that every route/service depends on.

**Backend files to test** (target: 95%+ each):
- `utils/asyncHandler.ts` (already 100% ✅)
- `utils/encryption.ts` (23% → 95%)
- `utils/json-helpers.ts` (46% → 95%)
- `utils/logger.ts` (84% → 95%)
- `utils/retryWithBackoff.ts` (0% → 95%)
- `utils/secure-evaluator.ts` (5% → 95%)
- `utils/transaction.ts` (16% → 95%)
- `utils/credentialValidation.ts` (0% → 95%)
- `config/config-validator.ts` (0% → 95%)
- `config/cors.ts` (0% → 95%)
- `config/security.ts` (0% → 95%)
- `config/services.ts` (0% → 95%)
- `config/production.config.ts` (0% → 95%)
- `lib/prisma.ts` + `lib/prisma-extensions.ts` + `lib/prisma-tenant.ts`
- `lib/redis.ts`
- `lib/auth/index.ts` + `lib/auth/tokens.ts`
- `lib/security/password-policy.ts` (already tested ✅)
- `lib/security/account-lockout.ts` (already tested ✅)
- `lib/security/encryption.ts` (0% → 95%)
- `lib/security/credential-validator.ts` (0% → 95%)
- `env.ts`, `validateEnvironment.ts`, `telemetry.ts`, `swagger.ts`

**Prompt**:
```
Write comprehensive unit tests for the backend utility, config, and lib modules to achieve 95%+ coverage.

Test these files in `backend/src/`:
1. utils/encryption.ts - test encrypt/decrypt, key generation, hash functions, edge cases (empty input, invalid keys, buffer handling)
2. utils/json-helpers.ts - test toPrismaJson, toAuditSnapshot, fromPrismaJson, buildWhereClause with all input types
3. utils/retryWithBackoff.ts - test retry logic, exponential backoff timing, max retries, error propagation, abort signals
4. utils/secure-evaluator.ts - test safe expression evaluation, injection prevention, all supported operators/functions
5. utils/transaction.ts - test withTransaction wrapper, rollback on error, nested transactions
6. utils/credentialValidation.ts - test all validation rules, edge cases, sanitization
7. config/config-validator.ts - test all validation schemas, valid/invalid configs
8. config/cors.ts - test CORS origin matching, wildcard, allowed methods/headers
9. config/security.ts - test security config loading, defaults, overrides
10. config/services.ts - test service configuration
11. lib/redis.ts - test connection, get/set, TTL, error handling (mock ioredis)
12. lib/prisma-tenant.ts - test tenant scoping, multi-tenant isolation
13. lib/auth/tokens.ts - test JWT sign/verify, refresh tokens, expiry, claims validation
14. lib/security/encryption.ts - test AES encrypt/decrypt, key derivation
15. env.ts - test environment loading, defaults, required vars
16. validateEnvironment.ts - test all validation rules, warnings, fatal errors
17. telemetry.ts - test OpenTelemetry initialization
18. swagger.ts - test OpenAPI spec generation

Use jest mocks for external dependencies (ioredis, @prisma/client, jsonwebtoken).
Each test file should have describe blocks matching the module's exported functions.
Test happy paths, error paths, edge cases, and boundary conditions.
Create test files as: backend/src/__tests__/utils/*.test.ts, backend/src/__tests__/config/*.test.ts, backend/src/__tests__/lib/*.test.ts
```

**Expected outcome**: ~300 new tests, coverage 18% → ~30%
**Threshold update**: `{ statements: 28, branches: 20, functions: 25, lines: 28 }`

---

## Sprint 2 — Middleware Layer (30% → 42%)

**Goal**: Full coverage of all middleware — the security/processing pipeline.

**Files to test** (target: 95%+ each):
- `middleware/auth.ts` (partially tested → 95%)
- `middleware/auditLogger.ts` (0% → 95%)
- `middleware/cache.ts` (0% → 95%)
- `middleware/caching.ts` (0% → 95%)
- `middleware/entitlements.ts` (0% → 95%)
- `middleware/errorHandler.ts` (already tested ✅)
- `middleware/fileUploadValidation.ts` (0% → 95%)
- `middleware/ipWhitelist.ts` (0% → 95%)
- `middleware/performance.ts` (0% → 95%)
- `middleware/rateLimit.ts` (already tested ✅)
- `middleware/sanitize-input.ts` (already tested ✅)
- `middleware/security.ts` (0% → 95%)
- `middleware/securityHeaders.ts` (0% → 95%)
- `middleware/tracing.ts` (0% → 95%)
- `middleware/agentRBAC.ts` (0% → 95%)
- `schemas/crm.schemas.ts`, `schemas/migration.schemas.ts`, `schemas/treasury.schemas.ts`

**Prompt**:
```
Write comprehensive unit tests for ALL backend middleware modules plus schema validators to achieve 95%+ coverage.

Test these files in `backend/src/middleware/`:
1. auditLogger.ts - test audit log creation, tenant context capture, action recording, PII redaction
2. cache.ts - test cache middleware hit/miss, TTL, invalidation, cache key generation
3. caching.ts - test caching strategies, stale-while-revalidate, conditional caching
4. entitlements.ts - test feature flag checks, tier validation, entitlement enforcement, bypass rules
5. fileUploadValidation.ts - test file type validation, size limits, malicious file detection, MIME checking
6. ipWhitelist.ts - test IP matching, CIDR ranges, whitelist/blacklist, proxy detection
7. performance.ts - test performance monitoring, slow request logging, metrics collection
8. security.ts - test helmet config, CSP, CORS integration, security headers
9. securityHeaders.ts - test all security header setting, environment-specific configs
10. tracing.ts - test distributed tracing, span creation, context propagation, trace ID injection
11. agentRBAC.ts - test role-based access for AI agents, permission checks, deny rules
12. auth.ts - expand existing tests: test MFA flow, session refresh, API key auth, service account auth

Test these schema files in `backend/src/schemas/`:
13. crm.schemas.ts - test all Zod schemas with valid/invalid data
14. migration.schemas.ts - test migration config validation
15. treasury.schemas.ts - test treasury input validation

Use supertest with the Express app for integration-style middleware tests.
Mock next(), req, res objects for unit-style tests.
Test middleware chaining order and error propagation.
Create files as: backend/src/__tests__/middleware/*.test.ts, backend/src/__tests__/schemas/*.test.ts
```

**Expected outcome**: ~350 new tests, coverage 30% → ~42%
**Threshold update**: `{ statements: 40, branches: 32, functions: 38, lines: 40 }`

---

## Sprint 3 — Core Services Part 1: Auth, Cache, Email, Events (42% → 52%)

**Goal**: Cover fundamental services that other modules depend on.

**Files to test** (target: 95%+ each):
- `services/authService.ts` (66% → 95%)
- `services/enhancedAuthService.ts` (0% → 95%)
- `services/cacheService.ts` (already tested ✅)
- `services/emailService.ts` (0% → 95%)
- `services/email/emailService.ts` + providers (0% → 95%)
- `services/eventBus.ts` (0% → 95%)
- `services/jobQueue.ts` (0% → 95%)
- `services/circuitBreaker.ts` (0% → 95%)
- `services/correlationTracing.ts` (0% → 95%)
- `services/invitationService.ts` (0% → 95%)
- `services/mfaPolicyService.ts` (0% → 95%)
- `services/accountLockoutService.ts` (0% → 95%)
- `services/samlService.ts` (0% → 95%)
- `services/webhookService.ts` + `webhookSecurityService.ts` + `webhook-executor.ts` (0% → 95%)
- `services/notification/notification-service.ts` + adapters (0% → 95%)
- `services/presenceService.ts` (0% → 95%)

**Prompt**:
```
Write comprehensive unit tests for core backend services (auth, email, events, notifications, webhooks) to achieve 95%+ coverage.

Test these files in `backend/src/services/`:
1. authService.ts - expand existing: test MFA enrollment, token refresh, session management, concurrent login, lockout integration
2. enhancedAuthService.ts - test SSO, OAuth flows, SAML integration, token exchange
3. emailService.ts - test send, template rendering, queue, retry, provider failover
4. email/emailService.ts + email/providers/*.ts - test DaybooksMail, SES, SendGrid providers, failover chain
5. eventBus.ts - test publish/subscribe, event filtering, handler registration, error isolation
6. jobQueue.ts - test job creation, processing, retry logic, dead letter queue, priority, all JobType values
7. circuitBreaker.ts - test open/closed/half-open states, threshold, timeout, fallback
8. correlationTracing.ts - test trace ID generation, propagation, context management
9. invitationService.ts - test invite creation, expiry, acceptance, revocation
10. mfaPolicyService.ts - test TOTP setup, verification, backup codes, policy enforcement
11. accountLockoutService.ts - test lockout after N attempts, progressive delay, unlock
12. samlService.ts - test SAML assertion parsing, signature validation, attribute mapping
13. webhookService.ts - test registration, delivery, retry, signature generation
14. webhookSecurityService.ts - test HMAC validation, replay protection, IP filtering
15. webhook-executor.ts - test HTTP delivery, timeout handling, retry scheduling
16. notification/notification-service.ts - test multi-channel dispatch, preferences, throttling
17. notification/template-renderer.ts - test template variable substitution, localization
18. notification/adapters/*.ts - test each adapter (email, SMS, push, webhook, in-app)
19. presenceService.ts - test online/offline tracking, heartbeat, broadcast

Mock external HTTP calls, Redis, database, SMTP. Use jest.useFakeTimers() for timing tests.
Create files as: backend/src/__tests__/services/*.test.ts
```

**Expected outcome**: ~400 new tests, coverage 42% → ~52%
**Threshold update**: `{ statements: 50, branches: 42, functions: 48, lines: 50 }`

---

## Sprint 4 — Core Services Part 2: Business Logic Services (52% → 62%)

**Goal**: Cover critical business domain services.

**Files to test** (target: 95%+ each):
- `services/treasuryService.ts` (2,323 lines — 0% → 95%)
- `services/inventoryService.ts` (2,080 lines — 0% → 95%)
- `services/crmService.ts` (1,026 lines — 0% → 95%)
- `services/mrpEngine.ts` (1,850 lines — 0% → 95%)
- `services/dunningService.ts` (0% → 95%)
- `services/glPostingService.ts` (0% → 95%)
- `services/fxRevaluationService.ts` (0% → 95%)
- `services/exchangeRateService.ts` (0% → 95%)
- `services/recurringJournalService.ts` (0% → 95%)
- `services/journalReversalService.ts` (0% → 95%)
- `services/stockValuationService.ts` (0% → 95%)
- `services/uomService.ts` (0% → 95%)
- `services/salesAutomationService.ts` (0% → 95%)

**Prompt**:
```
Write comprehensive unit tests for core business logic services to achieve 95%+ coverage.

Test these high-priority files in `backend/src/services/`:
1. treasuryService.ts (2,323 lines) - test:
   - Cash position calculation, multi-currency aggregation
   - 13-week forecast generation (ML, statistical, historical methods)
   - Payment batch creation, NACHA ACH file generation
   - Bank reconciliation: auto-match, manual match, complete, approve workflows
   - CFO dashboard aggregation, FX exposure calculation
   - Investment/debt tracking, maturity alerts

2. inventoryService.ts (2,080 lines) - test:
   - Stock level queries, availability checks
   - Movements (receipt, issue, transfer, adjustment)
   - Reservation/allocation logic, ATP calculation
   - Multi-warehouse, multi-location operations
   - Batch/serial number tracking, FIFO/LIFO valuation

3. crmService.ts (1,026 lines) - test:
   - Account/contact CRUD with tenant isolation
   - Opportunity pipeline progression, stage validation
   - Lead scoring, conversion workflow
   - Activity logging, relationship mapping

4. mrpEngine.ts (1,850 lines) - test:
   - BOM explosion (single/multi level)
   - Net requirement calculation
   - Lot sizing (L4L, EOQ, POQ, PPB, Fixed)
   - Lead time offsetting, planned order generation
   - Shortage detection, capacity check integration

5. dunningService.ts - test dunning level progression, letter generation, payment plan creation
6. glPostingService.ts - test journal entry creation, validation, posting, reversal
7. fxRevaluationService.ts - test FX gain/loss calculation, revaluation posting
8. exchangeRateService.ts - test rate fetching, cross-rate calculation, historical lookup
9. recurringJournalService.ts - test schedule execution, period generation, posting
10. journalReversalService.ts - test reversal creation, date validation, posting
11. stockValuationService.ts - test FIFO, LIFO, weighted average, standard cost methods
12. uomService.ts - test unit conversion, base unit normalization
13. salesAutomationService.ts - test pipeline automation rules, stage triggers

Mock Prisma client with jest-mock-extended. Return realistic data shapes.
Create: backend/src/__tests__/services/treasury.test.ts, inventory-service.test.ts, crm-service.test.ts, mrp-engine.test.ts, etc.
```

**Expected outcome**: ~500 new tests, coverage 52% → ~62%
**Threshold update**: `{ statements: 60, branches: 52, functions: 58, lines: 60 }`

---

## Sprint 5 — Core Services Part 3: Operations & Supply Chain (62% → 70%)

**Goal**: Cover manufacturing, warehouse, field service, and SCM services.

**Files to test** (target: 95%+ each):
- `services/fieldServiceService.ts` (1,401 lines)
- `services/fieldServiceDispatchService.ts`
- `services/fieldServiceAnalyticsService.ts`
- `services/dockSchedulingService.ts` (1,412 lines)
- `services/cycleCountService.ts` (1,356 lines)
- `services/receivingService.ts` (1,181 lines)
- `services/yardManagementService.ts` (1,168 lines)
- `services/pickingService.ts` (1,149 lines)
- `services/wavePlanningService.ts` (1,022 lines)
- `services/capacityPlanningService.ts` (930 lines)
- `services/productionExecutionService.ts` (906 lines)
- `services/productionConfirmationService.ts`
- `services/productionCostingService.ts`
- `services/productionGanttService.ts`
- `services/supplyChainPlanningService.ts` (814 lines)
- `services/demandPlanningService.ts` (824 lines)
- `services/mobileService.ts` (844 lines)
- `services/printService.ts`
- `services/bomExplosionService.ts`
- `services/slaMonitoringService.ts`
- `services/spcService.ts`
- `services/reworkOrderService.ts` (825 lines)

**Prompt**:
```
Write comprehensive unit tests for operations, warehouse, manufacturing, field service, and supply chain services to achieve 95%+ coverage.

Test these files in `backend/src/services/`:
1. fieldServiceService.ts (1,401 lines) - test work order CRUD, assignment, status transitions, SLA tracking, parts usage
2. fieldServiceDispatchService.ts - test dispatch optimization, technician matching, route planning
3. fieldServiceAnalyticsService.ts - test KPI calculation, SLA compliance reporting, utilization metrics
4. dockSchedulingService.ts (1,412 lines) - test dock allocation, appointment scheduling, conflict resolution, check-in/out
5. cycleCountService.ts (1,356 lines) - test count creation, variance calculation, approval workflow, ABC classification
6. receivingService.ts (1,181 lines) - test receipt creation, PO matching, quality hold, putaway generation
7. yardManagementService.ts (1,168 lines) - test yard spot assignment, trailer tracking, move requests
8. pickingService.ts (1,149 lines) - test pick list generation, wave picking, zone picking, confirmation
9. wavePlanningService.ts (1,022 lines) - test wave creation, order grouping, release, completion
10. capacityPlanningService.ts (930 lines) - test capacity calculation, load leveling, bottleneck detection
11. productionExecutionService.ts (906 lines) - test order start/complete, material consumption, labor recording
12. productionConfirmationService.ts - test confirmation posting, variance calculation, goods receipt
13. productionCostingService.ts - test cost rollup, standard vs actual, variance analysis
14. productionGanttService.ts - test schedule generation, dependency mapping, critical path
15. supplyChainPlanningService.ts (814 lines) - test S&OP, supply/demand balancing, constraint planning
16. demandPlanningService.ts (824 lines) - test forecast generation, demand sensing, consensus planning
17. mobileService.ts (844 lines) - test device registration, scan processing, offline sync
18. printService.ts - test print job creation, template rendering, printer communication
19. bomExplosionService.ts - test multi-level explosion, phantom items, substitutes, circular reference detection
20. slaMonitoringService.ts - test SLA threshold monitoring, escalation triggers
21. spcService.ts - test control chart calculation, rule violations, Cpk/Ppk
22. reworkOrderService.ts (825 lines) - test rework creation, routing, completion, cost tracking

Mock Prisma, Redis, external HTTP. Use realistic manufacturing/warehouse data shapes.
Create files as: backend/src/__tests__/services/*.test.ts
```

**Expected outcome**: ~500 new tests, coverage 62% → ~70%
**Threshold update**: `{ statements: 68, branches: 60, functions: 66, lines: 68 }`

---

## Sprint 6 — Core Services Part 4: AI, Agents & Remaining Services (70% → 78%)

**Goal**: Cover AI/agent services, HR, compliance, and all remaining services.

**Files to test** (target: 95%+ each):
- `services/ai-analytics.service.ts` (1,285 lines)
- `services/ai-query-router.service.ts`
- `services/agentOrchestrator.ts`
- `services/agentABTesting.ts` (1,281 lines)
- `services/agentHealthManager.ts`
- `services/agentInfrastructure.ts`
- `services/agentStateManager.ts`
- `services/agentVersioning.ts`
- `services/promptInjectionFilter.ts` (1,268 lines)
- `services/knowledgeBaseService.ts`
- `services/conversationService.ts` + `conversationHistoryService.ts`
- `services/litellm-client.ts`
- `services/qaAgentService.ts` (partially tested)
- `services/procurementAgentService.ts`
- `services/treasuryAgentService.ts`
- `services/logisticsAgentService.ts`
- `services/demandPlanningAgentService.ts`
- `services/decisionNoiseAgentService.ts`
- `services/migrationService.ts` (1,262 lines)
- `services/documentService.ts` (852 lines)
- `services/bulk-operations.service.ts` (865 lines)
- `services/hcmDocumentService.ts`
- `services/recruitingService.ts`
- `services/skillsInventoryService.ts`
- `services/successionService.ts`
- `services/performanceService.ts`
- `services/payrollTaxService.ts`
- `services/acaComplianceService.ts`
- `services/budgetControlService.ts`
- `services/monteCarloSimulation.ts` (1,157 lines)
- `services/riskManagementService.ts`
- `services/policyManagementService.ts`
- All remaining services with 0% coverage

**Prompt**:
```
Write comprehensive unit tests for AI/agent services, HR services, compliance services, and all remaining untested services to achieve 95%+ coverage.

Test these files in `backend/src/services/`:

AI & Agent Services:
1. ai-analytics.service.ts (1,285 lines) - test insight generation, chart data formatting, anomaly detection, NLQ parsing
2. ai-query-router.service.ts - test intent classification, query routing, context assembly
3. agentOrchestrator.ts - test agent registration, task dispatch, result aggregation, error recovery
4. agentABTesting.ts (1,281 lines) - test experiment creation, variant assignment, metric tracking, significance calculation
5. agentHealthManager.ts - test health monitoring, circuit breaker, degradation detection
6. agentInfrastructure.ts - test agent lifecycle, resource scaling, connection management
7. agentStateManager.ts - test state persistence, snapshot, restore, state machine transitions
8. agentVersioning.ts - test version management, rollback, canary deployment
9. promptInjectionFilter.ts (1,268 lines) - test injection detection patterns, sanitization, scoring, all attack vectors
10. knowledgeBaseService.ts - test document indexing, search, embedding, retrieval
11. conversationService.ts + conversationHistoryService.ts - test conversation CRUD, history, context window management
12. litellm-client.ts - test LLM API calls, streaming, token counting, retry
13. qaAgentService.ts - expand existing: uncovered branches
14. procurementAgentService.ts - test supplier selection, risk analysis, market insights
15. treasuryAgentService.ts - test cash optimization, risk assessment, forecast assistance
16. logisticsAgentService.ts - test route optimization, carrier selection
17. demandPlanningAgentService.ts - test forecast optimization, demand sensing
18. decisionNoiseAgentService.ts - test noise detection, calibration, bias scoring

HR & Talent Services:
19. hcmDocumentService.ts - test document generation, template management
20. recruitingService.ts - test requisition management, candidate pipeline, offer workflow
21. skillsInventoryService.ts - test skill CRUD, gap analysis, matching
22. successionService.ts - test plan management, 9-box scoring, bench strength
23. performanceService.ts - test review cycles, goal tracking, calibration
24. payrollTaxService.ts - test tax calculation, bracket lookup, withholding

Compliance & Financial:
25. acaComplianceService.ts - test ACA reporting, eligibility determination
26. budgetControlService.ts - test budget enforcement, commitment accounting
27. monteCarloSimulation.ts (1,157 lines) - test simulation execution, distribution sampling, percentile calculation
28. riskManagementService.ts - test risk scoring, mitigation tracking, heatmap generation
29. policyManagementService.ts - test policy CRUD, attestation, compliance checking

Remaining:
30. migrationService.ts (1,262 lines) - test data extraction, transformation, loading, validation
31. documentService.ts (852 lines) - test upload, versioning, metadata, search
32. bulk-operations.service.ts (865 lines) - test batch processing, progress tracking, error handling
33. workflow-execution.ts + workflow-runner.ts + workflow-scheduler.ts - test workflow engine
34. form-submission-handler.ts - test submission processing, validation, routing
35. forge-app-builder.ts + forge-deployment.ts - test app building, containerization
36. integration-runner.ts - test integration execution, mapping, error handling
37. All remaining 0% services

Mock LLM API responses, Prisma, Redis, HTTP clients. Use deterministic seeds for Monte Carlo tests.
Create files as: backend/src/__tests__/services/*.test.ts
```

**Expected outcome**: ~600 new tests, coverage 70% → ~78%
**Threshold update**: `{ statements: 76, branches: 68, functions: 74, lines: 76 }`

---

## Sprint 7 — Routes Part 1: Auth, CRM, Finance, Treasury (78% → 84%)

**Goal**: Cover the highest-traffic API route handlers.

**Backend route files** (target: 95%+ each):
- `routes/auth.routes.ts` (945 lines)
- `routes/crm-prisma.routes.ts` (751 lines)
- `routes/finance-prisma.routes.ts` (947 lines)
- `routes/treasury.routes.ts`
- `routes/treasury-ai.routes.ts`
- `routes/sales-orders.routes.ts` (704 lines)
- `routes/sales-delivery.routes.ts` (929 lines)
- `routes/commerce.routes.ts` (915 lines)
- `routes/commerce-orders.routes.ts` (1,138 lines)
- `routes/commerce-b2b.routes.ts` (1,010 lines)
- `routes/master-data-prisma.routes.ts` (1,041 lines)
- `routes/user.routes.ts`
- `routes/role.routes.ts`
- `routes/organization.routes.ts`
- `routes/health.ts`
- `routes/public.routes.ts`
- `routes/onboarding.routes.ts` (687 lines)
- `routes/onboarding-workflow.routes.ts`
- `routes/admin.routes.ts` + `routes/admin/trials.routes.ts`

**Prompt**:
```
Write comprehensive integration tests for core API routes: auth, CRM, finance, treasury, commerce, sales, master data, admin, and user management to achieve 95%+ coverage.

Test these route files in `backend/src/routes/`:
1. auth.routes.ts (945 lines) - test: signup, login, MFA, token refresh, password reset, session management, logout, API key auth
2. crm-prisma.routes.ts (751 lines) - test: account/contact/opportunity/lead CRUD, pipeline metrics, search, filtering, pagination
3. finance-prisma.routes.ts (947 lines) - test: GL entries, journal posting, cost centers, trial balance, P&L, balance sheet
4. treasury.routes.ts - test: cash positions, bank accounts, transactions, FX, investments, 13-week forecast, reconciliation, payment batches
5. treasury-ai.routes.ts - test: AI cash insights, risk assessment, forecast optimization
6. sales-orders.routes.ts (704 lines) - test: order CRUD, status workflow (draft→confirmed→delivered→invoiced→closed), line items
7. sales-delivery.routes.ts (929 lines) - test: delivery creation, picking, packing, goods issue, proof of delivery
8. commerce.routes.ts (915 lines) - test: catalog, categories, products, variants, pricing, promotions
9. commerce-orders.routes.ts (1,138 lines) - test: cart, checkout, order lifecycle, payments, shipments, refunds, reviews
10. commerce-b2b.routes.ts (1,010 lines) - test: B2B accounts, contract pricing, tier pricing, quotes, purchase orders
11. master-data-prisma.routes.ts (1,041 lines) - test: materials, vendors, BOMs, work centers, routings CRUD and search
12. user.routes.ts - test: profile, preferences, avatar, password change
13. role.routes.ts - test: role CRUD, permission assignment, role hierarchy
14. organization.routes.ts - test: org settings, branding, feature flags
15. health.ts - test: liveness, readiness, deep health checks
16. public.routes.ts - test: public endpoints, marketing pages
17. onboarding.routes.ts + onboarding-workflow.routes.ts - test: tenant provisioning, onboarding steps, completion
18. admin.routes.ts + admin/trials.routes.ts - test: admin operations, trial management

Use supertest with the Express app. Mock Prisma with jest-mock-extended.
Set up test auth headers with valid JWT tokens for each request.
Test all HTTP methods, status codes, validation errors, and tenant isolation.
Create files as: backend/src/__tests__/routes/*.test.ts
```

**Expected outcome**: ~500 new tests, coverage 78% → ~84%
**Threshold update**: `{ statements: 82, branches: 74, functions: 80, lines: 82 }`

---

## Sprint 8 — Routes Part 2: Operations, Manufacturing, Warehouse (84% → 89%)

**Goal**: Cover operations, production, warehouse, and logistics routes.

**Route files** (target: 95%+ each):
- `routes/operations.ts` + `operations-inventory.routes.ts` + `operations-procurement.routes.ts` + `operations-production.routes.ts` + `operations-wl.routes.ts`
- `routes/production.routes.ts`
- `routes/warehouse-api.routes.ts` (1,080 lines)
- `routes/inventory.routes.ts`
- `routes/physical-inventory.routes.ts` (1,119 lines)
- `routes/cycle-count-api.routes.ts`
- `routes/picking-api.routes.ts`
- `routes/receiving-api.routes.ts`
- `routes/dock-yard.routes.ts`
- `routes/demand-api.routes.ts`
- `routes/mrp-api.routes.ts` (974 lines)
- `routes/sop-api.routes.ts`
- `routes/mobile-api.routes.ts` (2,211 lines — largest route file)
- `routes/print-api.routes.ts` (1,166 lines)
- `routes/capacity.routes.ts`
- `routes/quality.routes.ts`
- `routes/qa.routes.ts` (845 lines)
- `routes/pharma.routes.ts`
- `routes/retail.routes.ts`
- `routes/rework-order.routes.ts`
- `routes/electronic-signatures.routes.ts`
- `routes/sandbox.routes.ts`

**Prompt**:
```
Write comprehensive integration tests for operations, manufacturing, warehouse, quality, mobile, and printing API routes to achieve 95%+ coverage.

Test these route files in `backend/src/routes/`:
1. operations.ts - test: operations telemetry, decision backlog
2. operations-inventory.routes.ts - test: inventory levels, movements, reservations, stock queries
3. operations-procurement.routes.ts (1,485 lines) - test: PO CRUD, 3-way matching, supplier management, GR/IR
4. operations-production.routes.ts - test: production orders, confirmations, material consumption
5. operations-wl.routes.ts - test: workload management
6. production.routes.ts - test: shop floor routing, work center scheduling
7. warehouse-api.routes.ts (1,080 lines) - test: bin management, putaway, transfer, zone operations
8. inventory.routes.ts - test: stock overview, availability, movement history
9. physical-inventory.routes.ts (1,119 lines) - test: PI document creation, count entry, posting, variance
10. cycle-count-api.routes.ts - test: count generation, entry, approval, adjustments
11. picking-api.routes.ts - test: pick list creation, confirmation, short pick handling
12. receiving-api.routes.ts - test: inbound delivery, ASN matching, quality inspection
13. dock-yard.routes.ts - test: dock scheduling, yard management, driver check-in
14. demand-api.routes.ts - test: demand plan CRUD, forecast entries
15. mrp-api.routes.ts (974 lines) - test: MRP run, planned orders, scheduling, firming
16. sop-api.routes.ts - test: S&OP cycle management, meeting workflow
17. mobile-api.routes.ts (2,211 lines) - test: device management, scan transactions, offline sync, workflows
18. print-api.routes.ts (1,166 lines) - test: printer management, templates, print jobs, quick print
19. capacity.routes.ts - test: capacity overview, load charts, bottleneck reports
20. quality.routes.ts - test: inspection lots, results recording, certificates
21. qa.routes.ts (845 lines) - test: QA inspections, specifications, ML model management
22. pharma.routes.ts - test: GMP validation, batch release, cold chain
23. retail.routes.ts - test: POS operations, store management
24. rework-order.routes.ts - test: rework creation, routing, completion
25. electronic-signatures.routes.ts - test: signature capture, verification, CFR Part 11
26. sandbox.routes.ts - test: sandbox creation, reset, snapshot

Use supertest, mock Prisma. Test pagination, filters, error responses, tenant isolation.
Create files as: backend/src/__tests__/routes/*.test.ts
```

**Expected outcome**: ~500 new tests, coverage 84% → ~89%
**Threshold update**: `{ statements: 87, branches: 80, functions: 85, lines: 87 }`

---

## Sprint 9 — Routes Part 3: PLM, SCM, HCM, EHS, Field Service, Forge, All Remaining (89% → 93%)

**Goal**: Cover all remaining routes.

**Route files** (target: 95%+ each):
- `routes/plm.routes.ts` (858 lines)
- `routes/scm-demand-planning.routes.ts` + `scm-supply-planning.routes.ts` + `scm-inventory.routes.ts` + `scm-sop.routes.ts` + `scm-control-tower.routes.ts` (1,030 lines)
- `routes/planning.routes.ts` + `planning-dashboard.routes.ts` + `planning-forecast.routes.ts` + `planning-enterprise.routes.ts` (1,089 lines)
- `routes/hcm.routes.ts` (1,370 lines) + all HCM sub-routes
- `routes/ehs.routes.ts` + `ehs-inspection.routes.ts` + `ehs-ppe.routes.ts` + `ehs-training.routes.ts`
- `routes/field-service*.routes.ts` (6 files)
- `routes/forge-*.routes.ts` (4 files)
- `routes/compliance.routes.ts` + `audit.routes.ts` + `grc.routes.ts`
- `routes/change-management.routes.ts`
- `routes/documents.routes.ts`
- `routes/migration.routes.ts` (1,070 lines)
- `routes/portal.routes.ts`
- `routes/real-estate.routes.ts`
- `routes/comms.routes.ts`
- `routes/decision.routes.ts` + `decision-noise-ai.routes.ts`
- `routes/agent.routes.ts` + `orchestrator.routes.ts`
- `routes/ai-query.routes.ts` + `demand-planning-ai.routes.ts` + `field-service-ai.routes.ts` + `procurement-ai.routes.ts`
- `routes/bulk-operations.routes.ts`
- `routes/business-partners.routes.ts`
- `routes/configuration.routes.ts`
- `routes/consolidation.routes.ts`
- `routes/dunning.routes.ts`
- `routes/licensing.routes.ts`
- `routes/logs.routes.ts`
- `routes/mes.routes.ts`
- `routes/monitoring.routes.ts`
- `routes/notifications.routes.ts`
- `routes/projects.routes.ts`
- `routes/recurringJournal.routes.ts`
- `routes/search.routes.ts`
- `routes/super-admin.routes.ts`
- `routes/views.routes.ts`
- `routes/webhooks.routes.ts` + `routes/webhooks/email.routes.ts`

**Prompt**:
```
Write comprehensive integration tests for ALL remaining untested backend route files to achieve 95%+ coverage. This is the largest sprint — cover every route module not yet tested.

PLM & Engineering:
1. plm.routes.ts (858 lines) - test: product CRUD, BOM management, change orders, documents, innovation, costing, compliance

SCM & Planning:
2. scm-demand-planning.routes.ts - test: demand plans, forecast items, promotions
3. scm-supply-planning.routes.ts - test: supply plans, MRP, production schedules, capacity
4. scm-inventory.routes.ts - test: policies, optimization, ABC-XYZ, snapshots
5. scm-sop.routes.ts - test: S&OP cycles, meetings, decisions, supplier collaboration
6. scm-control-tower.routes.ts (1,030 lines) - test: alerts, KPIs, networks, risks, ATP/CTP
7. planning.routes.ts + planning-dashboard.routes.ts + planning-forecast.routes.ts - test: planning models, dimensions, cubes, scenarios, forecasts
8. planning-enterprise.routes.ts (1,089 lines) - test: enterprise planning operations

HCM:
9. hcm.routes.ts (1,370 lines) - test: employees, positions, departments, benefits, leave, payroll
10. hcm-recruiting.routes.ts - test: requisitions, candidates, applications, interviews, offers
11. hcm-performance.routes.ts - test: review cycles, reviews, goals, 360 feedback
12. hcm-succession.routes.ts - test: succession plans, talent pools, career paths
13. hcm-compensation.routes.ts - test: comp cycles, reviews, benchmarks

EHS & Safety:
14. ehs.routes.ts - test: incidents, corrective actions, OSHA stats
15. ehs-inspection.routes.ts - test: inspections, hazards, checklists
16. ehs-ppe.routes.ts - test: PPE items, inventory, assignments
17. ehs-training.routes.ts - test: courses, records, training matrix

Field Service:
18. field-service.routes.ts + field-service-prisma.routes.ts - test: work orders, scheduling, dispatch
19. field-service-technician.routes.ts - test: technician CRUD, skills, availability
20. field-service-contracts.routes.ts - test: contracts, SLA, PM schedules
21. field-service-sla.routes.ts - test: SLA monitoring, escalation
22. field-service-ai.routes.ts - test: AI optimization, predictive maintenance

Forge Platform:
23. forge-workflows.ts (919 lines) - test: workflow CRUD, deploy, test, execute, templates
24. forge-ai.routes.ts (879 lines) - test: AI-powered workflow features
25. forge-forms.routes.ts (857 lines) - test: form builder, submissions, webhooks
26. forge-integrations.routes.ts (827 lines) - test: integration management, connectors
27. forge-data-sources.routes.ts - test: data source CRUD, connections

Compliance & Governance:
28. compliance.routes.ts - test: frameworks, controls, testing, findings
29. audit.routes.ts (1,600 lines) - test: audit trails, log queries, compliance reports
30. grc.routes.ts - test: governance, risk, compliance workflows
31. change-management.routes.ts - test: change requests, approvals, scheduling

All Remaining:
32-50. All other routes listed above (documents, migration, portal, real-estate, comms, decision, agent, AI, bulk-ops, business-partners, configuration, consolidation, dunning, licensing, logs, mes, monitoring, notifications, projects, recurring journals, search, super-admin, views, webhooks)

Use supertest, mock Prisma with jest-mock-extended. Test all endpoints, methods, status codes.
Create files as: backend/src/__tests__/routes/*.test.ts (one per route file)
```

**Expected outcome**: ~600 new tests, coverage 89% → ~93%
**Threshold update**: `{ statements: 91, branches: 85, functions: 90, lines: 91 }`

---

## Sprint 10 — Agents Module + Backend Final Push to 95% (93% → 95%)

**Goal**: Cover the agents module and close any remaining gaps.

**Files to test** (target: 95%+ each):
- `agents/capacity/index.ts` + `intents.ts` + `optimizer.ts`
- `agents/inventory/executor.ts` + `index.ts` + `intents.ts`
- `agents/production/executor.ts` + `index.ts` + `intents.ts`
- `agents/quality/executor.ts` + `index.ts` + `intents.ts`
- `agents/orchestrator/context.ts` + `executor.ts` + `index.ts` + `intents.ts`
- `agents/decisionNoiseAgent.ts`
- `agents/lib/permission-validator.ts`
- `agents/index.ts`
- `docs/agentOpenAPI.ts`
- Any remaining files below 95% from prior sprints

**Prompt**:
```
Write comprehensive unit tests for the backend agents module and close ALL remaining coverage gaps to reach 95%+ global coverage.

Test ALL files in `backend/src/agents/`:
1. agents/capacity/ - test: capacity intent parsing, optimization execution, constraint handling
2. agents/inventory/ - test: inventory intent parsing, executor actions (check stock, allocate, transfer)
3. agents/production/ - test: production intent parsing, executor actions (schedule, confirm, report)
4. agents/quality/ - test: quality intent parsing, executor actions (inspect, approve, reject, hold)
5. agents/orchestrator/ - test: context building, multi-agent coordination, intent routing, execution
6. agents/decisionNoiseAgent.ts - test: noise measurement, calibration scoring, bias detection
7. agents/lib/permission-validator.ts - test: permission validation, scope checking, deny rules
8. agents/index.ts - test: agent registration, factory methods

Also test:
9. docs/agentOpenAPI.ts - test: OpenAPI spec generation

COVERAGE GAP CLOSURE:
10. Run `pnpm --filter @daybooks/backend run test:ci` and identify any file still below 95%
11. Write targeted tests for uncovered branches in:
    - Complex if/else paths in route handlers
    - Error handling catch blocks
    - Edge cases in service business logic
    - Default switch cases
    - Optional parameter handling

Use jest mocks for Prisma, Redis, external services.
Create files as: backend/src/__tests__/agents/*.test.ts
After writing tests, verify with: jest --coverage --coverageReporters=text
```

**Expected outcome**: ~400 new tests, coverage 93% → 95%+
**Final threshold**: `{ statements: 95, branches: 95, functions: 95, lines: 95 }`

---

## Sprint 11 — API Package: Full Coverage to 95% (12% → 95%)

**Goal**: Bring `apps/api` from 12% to 95% in a comprehensive push.

**API source files** (36,231 lines total):
- `routers/*.router.ts` — 25+ router files
- `services/*.ts` — agent, migration, inventory, comms, logistics, monitoring, websocket
- `middleware/*.ts` — audit, error, logging, rbac
- `lib/**/*.ts` — ai, auth, logging, monitoring, prisma, redis, queue
- `routes/*.ts` — comms, inventory, logistics, monitoring
- `agents/**/*.ts` — capacity, inventory, production, quality
- `jobs/queues.ts`, `scheduler.ts`, `trpc.ts`, `context.ts`

**Prompt**:
```
Write comprehensive tests for the entire apps/api package to achieve 95%+ coverage. Currently at 12%.

ROUTERS (create apps/api/src/__tests__/routers/*.test.ts):
1. admin.router.ts - test: admin panel CRUD operations
2. agent.router.ts - test: agent management, status, tasks
3. auth.router.ts - expand existing: test all branches
4. barcode.router.ts - test: barcode generation, scanning, lookup
5. commerce.router.ts - test: storefront operations
6. consolidation.router.ts + consolidation-part2.router.ts - test: financial consolidation
7. crm.router.ts - test: tRPC procedures for accounts, contacts, opportunities, leads
8. decision.router.ts - test: decision support operations
9. ehs.router.ts - test: EHS tRPC procedures
10. field-service/ (8 sub-routers) - test: work orders, technicians, equipment, contracts, routes, sites, appointments, truck stock
11. finance.router.ts - expand existing: test all branches
12. healthcare.router.ts - expand existing: test all branches
13. hrm.router.ts - test: employee management, payroll, leave, attendance
14. inventory.router.ts - test: stock queries, movements, reservations
15. lms.router.ts - test: learning management procedures
16. logistics.router.ts - test: shipment tracking, carrier management
17. manufacturing.router.ts - test: production operations, quality control
18. masterData.router.ts - test: materials, vendors, BOMs, work centers
19. migration.router.ts - test: data migration procedures
20. mobile.router.ts - test: mobile API procedures
21. mrp.router.ts - expand existing: all branches
22. partner.router.ts - expand existing: all branches
23. plm.router.ts - test: product lifecycle procedures
24. procurement.router.ts - test: purchase orders, supplier management
25. production.router.ts - test: shop floor operations
26. project.router.ts - test: project management procedures
27. qa.router.ts - test: quality assurance procedures
28. retail.router.ts - expand existing: all branches
29. revenue-recognition.router.ts - test: ASC 606 compliance

SERVICES (create apps/api/src/__tests__/services/*.test.ts):
30. agentOrchestrator.ts - test: multi-agent coordination
31. agents/inventoryAgent.ts - test: inventory AI actions
32. commsService.ts - test: communication dispatch
33. inventoryService.ts - test: stock operations
34. logisticsService.ts - test: logistics operations
35. migration/ (7 files) - test: SAP/Oracle/Salesforce connectors, transformation, validation
36. monitoringService.ts - test: system monitoring
37. websocket/websocketServer.ts - test: WebSocket connection, message handling

MIDDLEWARE + LIB (create apps/api/src/__tests__/middleware/*.test.ts, lib/*.test.ts):
38. middleware/audit.ts - test: audit trail middleware
39. middleware/error.ts - test: error handling
40. middleware/logging.ts - test: request logging
41. middleware/rbac.ts - test: role-based access control
42. lib/ai/ - test: AI agent, providers, index
43. lib/auth/ - test: auth utilities
44. lib/logging/ - test: logging infrastructure
45. lib/monitoring.ts - test: monitoring setup
46. lib/prisma.ts + redis.ts + queue.ts - test: database, cache, queue clients

OTHER (create apps/api/src/__tests__/*.test.ts):
47. agents/ (capacity, inventory, production, quality, orchestrator) - test: agent intents, executors
48. jobs/queues.ts - test: job queue definitions
49. scheduler.ts - test: scheduled task management
50. trpc.ts + context.ts + router.ts - test: tRPC setup, context creation, router composition
51. openapi/ - test: spec generation, swagger UI

Use tRPC test client (createCaller) for router tests. Mock Prisma with jest-mock-extended.
Target 95% on statements, branches, functions, and lines.
```

**Expected outcome**: ~1,500 new tests, API coverage 12% → 95%
**Final API threshold**: `{ statements: 95, branches: 95, functions: 95, lines: 95 }`

---

## Summary

| Sprint | Focus | New Tests | Backend % | API % | Cumulative |
|--------|-------|-----------|-----------|-------|------------|
| 1 | Utils, Config, Lib | ~300 | 30% | — | 30% / 12% |
| 2 | Middleware + Schemas | ~350 | 42% | — | 42% / 12% |
| 3 | Core Services (Auth/Email/Events) | ~400 | 52% | — | 52% / 12% |
| 4 | Business Services (Treasury/MRP) | ~500 | 62% | — | 62% / 12% |
| 5 | Operations/Warehouse/Mfg Services | ~500 | 70% | — | 70% / 12% |
| 6 | AI/Agent/HR/Remaining Services | ~600 | 78% | — | 78% / 12% |
| 7 | Routes: Auth/CRM/Finance/Commerce | ~500 | 84% | — | 84% / 12% |
| 8 | Routes: Ops/Warehouse/Quality | ~500 | 89% | — | 89% / 12% |
| 9 | Routes: PLM/SCM/HCM/EHS/Forge/All | ~600 | 93% | — | 93% / 12% |
| 10 | Agents + Gap Closure | ~400 | **95%** | — | **95%** / 12% |
| 11 | Full API Package | ~1,500 | 95% | **95%** | **95% / 95%** |
| **Total** | | **~6,150** | | | |

## Execution Instructions

1. Copy the **Prompt** from each sprint into a Copilot session
2. After each sprint, run: `pnpm --filter @daybooks/backend run test:ci` or `pnpm --filter @daybooks/api run test:ci`
3. Update the `coverageThreshold` in the jest config to the new values listed
4. Fix any failing tests before moving to the next sprint
5. Commit after each sprint: `git commit -m "test: Sprint N — [description]"`

## Threshold Ratchet Schedule

Update `backend/jest.config.cjs` after each sprint:

```javascript
// Sprint 1:  { statements: 28, branches: 20, functions: 25, lines: 28 }
// Sprint 2:  { statements: 40, branches: 32, functions: 38, lines: 40 }
// Sprint 3:  { statements: 50, branches: 42, functions: 48, lines: 50 }
// Sprint 4:  { statements: 60, branches: 52, functions: 58, lines: 60 }
// Sprint 5:  { statements: 68, branches: 60, functions: 66, lines: 68 }
// Sprint 6:  { statements: 76, branches: 68, functions: 74, lines: 76 }
// Sprint 7:  { statements: 82, branches: 74, functions: 80, lines: 82 }
// Sprint 8:  { statements: 87, branches: 80, functions: 85, lines: 87 }
// Sprint 9:  { statements: 91, branches: 85, functions: 90, lines: 91 }
// Sprint 10: { statements: 95, branches: 95, functions: 95, lines: 95 }
```

Update `apps/api/jest.config.cjs` after Sprint 11:
```javascript
// Sprint 11: { statements: 95, branches: 95, functions: 95, lines: 95 }
```
