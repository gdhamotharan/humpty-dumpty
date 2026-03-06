# TypeScript Error Fix Guide

**Total: 1,333 errors across 141 files**
**Last audited: 2026-02-12**

---

## Error Landscape

| Category | Errors | Files | % of Total |
|----------|--------|-------|------------|
| Services (`src/services/`) | 795 | ~60 | 59.6% |
| Routes (`src/routes/`) | 520 | ~70 | 39.0% |
| Middleware (`src/middleware/`) | 11 | 3 | 0.8% |
| Other (agents, utils) | 7 | 5 | 0.5% |

## Error Types (Top 10)

| Code | Count | Description | Root Cause |
|------|-------|-------------|------------|
| TS2339 | 451 | Property does not exist on type | Schema drift — code references model fields that don't exist in the generated Prisma client |
| TS2353 | 409 | Object literal: unknown properties | Schema drift — code writes fields that don't exist on the Prisma model |
| TS2503 | 82 | Cannot find namespace 'req' | Tenant migration collateral — `Prisma.XxxWhereInput` became `req.prisma.XxxWhereInput` |
| TS2322 | 76 | Type not assignable | Type mismatches between expected and actual types |
| TS2345 | 59 | Argument type mismatch | Wrong argument types passed to functions (often Decimal issues) |
| TS2561 | 55 | Object literal: unknown properties (strict) | Same as TS2353 — fields don't exist on Prisma models |
| TS2304 | 47 | Cannot find name | Tenant migration collateral — helper functions reference `req` or `prisma` outside handler scope |
| TS18046 | 35 | Variable is of type 'unknown' | Missing type narrowing / unsafe `any` elimination |
| TS2352 | 31 | Type conversion error | Invalid type assertions |
| TS2554 | 13 | Wrong number of arguments | Function signature mismatches |

---

## Fix Strategy: 6 Sprints

### Sprint A: Tenant Migration Collateral (est. ~130 errors → 0)

These are direct consequences of the `prisma.` → `req.prisma.` bulk migration. They are mechanical and safe to batch-fix.

**A1. "Cannot find namespace 'req'" (82 errors in 22 files)**

Type annotations like `const where: req.prisma.XxxWhereInput = {}` are invalid — `req` is a runtime variable, not a namespace.

Fix pattern:
```typescript
// BEFORE (broken)
const where: req.prisma.CommerceProductWhereInput = { tenantId };

// AFTER (correct)
const where: Prisma.CommerceProductWhereInput = { tenantId };
```

Files to fix (by error count):
- `field-service-prisma.routes.ts` (8)
- `forge-ai.routes.ts` (6)
- `finance-prisma.routes.ts` (6)
- `master-data-prisma.routes.ts` (6)
- `hcm-compensation.routes.ts` (5)
- `hcm.routes.ts` (5)
- `plm.routes.ts` (5)
- `qa.routes.ts` (4)
- `commerce.routes.ts` (4)
- `ehs-ppe.routes.ts` (4)
- `planning.routes.ts` (4)
- `forge-workflows.ts` (4)
- `hcm-succession.routes.ts` (3)
- `ehs-training.routes.ts` (3)
- `ehs.routes.ts` (3)
- `hcm-performance.routes.ts` (3)
- `ehs-inspection.routes.ts` (2)
- `planning-forecast.routes.ts` (2)
- `hcm-recruiting.routes.ts` (2)
- `sales-delivery.routes.ts` (1)
- `planning-enterprise.routes.ts` (1)
- `planning-dashboard.routes.ts` (1)

**A2. "Cannot find name 'req' / 'prisma'" (47 errors in 11 files)**

Helper functions outside handler scope reference `req.prisma` but don't have `req` in scope.

Fix pattern: Add a `db` parameter and thread `req.prisma` from the caller.
```typescript
// BEFORE (broken)
async function someHelper(tenantId: string) {
  return req.prisma.model.findMany({ where: { tenantId } });
}

// AFTER (correct)
type DB = Request['prisma'];
async function someHelper(db: DB, tenantId: string) {
  return db.model.findMany({ where: { tenantId } });
}
// At callsite: someHelper(req.prisma, tenantId)
```

Files to fix (by error count):
- `audit.routes.ts` (11)
- `mobile-api.routes.ts` (6)
- `recurringJournalService.ts` (6)
- `sales-delivery.routes.ts` (6)
- `print-api.routes.ts` (5)
- `webhooks.routes.ts` (3)
- `cycleCountService.ts` (3)
- `hcm-compensation.routes.ts` (3)
- `forge-workflows.ts` (2)
- `mrp-api.routes.ts` (1)
- `mes.routes.ts` (1)

---

### Sprint B: Schema Drift — Missing Fields (est. ~860 errors → 0)

This is the **single biggest category** (TS2339 + TS2353 + TS2561 = 915 combined). The code references Prisma model fields that don't exist in the current `schema.prisma`. There are two sub-causes:

**B1. Fields genuinely missing from schema.prisma**

The code was written assuming certain model fields would exist, but they were never added to the schema (or were removed during refactoring).

Diagnosis approach per file:
1. Run `npx tsc --noEmit 2>&1 | grep "FILENAME"` to get the exact field names
2. Cross-reference each field against the model in `backend/prisma/schema.prisma`
3. If the field makes business sense, ADD it to the schema
4. If the field is wrong, FIX the code

Top 20 files to fix (by error count):
| File | Errors | Likely Missing Fields |
|------|--------|---------------------|
| `successionService.ts` | 40 | Relations/computed fields on succession models |
| `inventoryService.ts` | 39 | Warehouse, batch, location fields |
| `salesAutomationService.ts` | 37 | CRM automation fields |
| `dockSchedulingService.ts` | 36 | Dock/appointment fields |
| `finance-prisma.routes.ts` | 35 | GL, journal, reporting fields |
| `acaComplianceService.ts` | 34 | ACA/employee compliance fields |
| `performanceService.ts` | 34 | Performance review fields |
| `bomExplosionService.ts` | 33 | BOM component/explosion fields |
| `onboarding.routes.ts` | 31 | Subscription/trial fields |
| `mrpEngine.ts` | 29 | MRP planning fields |
| `workflow-scheduler.ts` | 29 | Scheduled job fields |
| `treasuryService.ts` | 26 | Treasury/banking fields |
| `field-service-prisma.routes.ts` | 26 | Work order status history fields |
| `sales-delivery.routes.ts` | 26 | Delivery/shipping fields |
| `grc.routes.ts` | 25 | GRC/compliance fields |
| `mrp-api.routes.ts` | 23 | MRP API fields |
| `jobQueue.ts` | 23 | Job/queue fields |
| `businessRulesEngineService.ts` | 22 | Rules engine fields |
| `rework-order.routes.ts` | 22 | Rework/QA fields |
| `master-data-prisma.routes.ts` | 20 | Master data fields |

**B2. Fix approach — schema-first vs code-first**

For each file group, decide:
- **Schema-first**: If the field is needed, add it to `schema.prisma` → run `prisma generate`
- **Code-first**: If the code is wrong, fix the property access

After ALL schema changes in a sprint, run:
```bash
cd backend
npx prisma generate
npx prisma migrate dev --name fix_schema_drift_sprint_b
```

---

### Sprint C: Type Safety Fixes (est. ~200 errors → 0)

**C1. Type assignability (TS2322 — 76 errors)**
Mostly wrong types passed to Prisma or between function boundaries.

**C2. Argument mismatches (TS2345 — 59 errors)**
Often `Decimal` vs `number` conflicts. Fix with explicit conversion:
```typescript
// BEFORE
const amount: number = order.totalAmount; // Decimal, not number

// AFTER
const amount = Number(order.totalAmount);
```

**C3. 'unknown' type narrowing (TS18046 — 35 errors)**
Add type guards or assertions:
```typescript
// BEFORE
const config = someJsonField; // unknown
config.setting; // TS18046

// AFTER
const config = someJsonField as { setting: string };
```

**C4. Type conversion errors (TS2352 — 31 errors)**
Invalid `as` casts. Replace with proper type narrowing.

---

### Sprint D: Function Signature Fixes (est. ~30 errors → 0)

**D1. Wrong argument count (TS2554 — 13 errors)**
**D2. Duplicate declarations (TS2300 — 6 errors)**
**D3. Missing required properties (TS2783 — 3 errors)**

---

### Sprint E: Module Resolution & Import Fixes (est. ~15 errors → 0)

**E1. Missing file extensions (TS2835 — 5 errors)**
```typescript
// BEFORE
import { x } from './module';
// AFTER
import { x } from './module.js';
```

**E2. Cannot find module (TS2307 — 1 error)**
**E3. Unreachable code (TS7029 — 4 errors)**

---

### Sprint F: Deep Type Instantiation (est. ~6 errors → 0)

**F1. Excessively deep type instantiation (TS2589 — 6 errors)**
These are Prisma-generated types that are too deeply nested. Fix by simplifying the query or adding `as any` escape hatch on complex include chains.

---

## Suggested Prompts

Use these prompts sequentially. Each is designed for one Copilot session.

### Prompt 1 — Fix namespace corruption (Sprint A1, ~82 errors)

```
In the backend, there are 82 TS2503 "Cannot find namespace 'req'" errors across 22 route files.
These were caused by a bulk migration that incorrectly changed Prisma type annotations like
`Prisma.XxxWhereInput` to `req.prisma.XxxWhereInput`.

Fix ALL of them by replacing `req.prisma.XxxWhereInput` (and similar type annotations like
WhereInput, CreateInput, UpdateInput, OrderByWithRelationInput, Include, Select) back to
`Prisma.XxxWhereInput` (capital-P namespace from @prisma/client).

IMPORTANT: Only fix TYPE ANNOTATIONS (things used as TypeScript types after a colon `:` or
in angle brackets `<>`). Do NOT change runtime calls like `await req.prisma.model.findMany()`
— those are correct.

Run `npx tsc --noEmit --project backend/tsconfig.json 2>&1 | Select-String "TS2503"` first
to get the exact list, fix all of them, then verify with the same command that TS2503 count
drops to 0.

Files affected:
field-service-prisma.routes.ts, forge-ai.routes.ts, finance-prisma.routes.ts,
master-data-prisma.routes.ts, hcm-compensation.routes.ts, hcm.routes.ts, plm.routes.ts,
qa.routes.ts, commerce.routes.ts, ehs-ppe.routes.ts, planning.routes.ts, forge-workflows.ts,
hcm-succession.routes.ts, ehs-training.routes.ts, ehs.routes.ts, hcm-performance.routes.ts,
ehs-inspection.routes.ts, planning-forecast.routes.ts, hcm-recruiting.routes.ts,
sales-delivery.routes.ts, planning-enterprise.routes.ts, planning-dashboard.routes.ts
```

### Prompt 2 — Fix "Cannot find name" helpers (Sprint A2, ~47 errors)

```
In the backend, there are 47 TS2304 "Cannot find name" errors in 11 files. These are helper
functions that reference `req.prisma` or `prisma` outside of Express route handlers (i.e., in
standalone functions that don't have `req` in their closure scope).

For each file, apply this fix pattern:
1. Add `type DB = Request['prisma'];` near the top of the file if not present
2. Add a `db: DB` parameter to each broken helper function
3. Replace `req.prisma.xxx` with `db.xxx` inside the function body
4. At each callsite within a route handler, pass `req.prisma` as the first argument

Run `npx tsc --noEmit --project backend/tsconfig.json 2>&1 | Select-String "TS2304"` first
to get the exact locations. Fix all 11 files, then verify TS2304 drops to 0.

Files: audit.routes.ts (11), mobile-api.routes.ts (6), recurringJournalService.ts (6),
sales-delivery.routes.ts (6), print-api.routes.ts (5), webhooks.routes.ts (3),
cycleCountService.ts (3), hcm-compensation.routes.ts (3), forge-workflows.ts (2),
mrp-api.routes.ts (1), mes.routes.ts (1)
```

### Prompt 3 — Fix schema drift in top 10 services (Sprint B, ~340 errors)

```
In the backend, ~340 TS2339/TS2353/TS2561 errors exist in the top 10 service files because the
code references Prisma model fields that are missing from `backend/prisma/schema.prisma`.

For each file below, do the following:
1. Run the TS compiler to get the exact missing field names
2. Read the service code to understand what each field is supposed to be (type, purpose)
3. Check `backend/prisma/schema.prisma` for the relevant model
4. ADD the missing fields to the Prisma schema with correct types
5. If a field doesn't make sense, fix the code instead

After adding all fields, run `npx prisma generate` (do NOT run migrate — just generate).

Top 10 services to fix (start with these):
1. successionService.ts (40 errors)
2. inventoryService.ts (39 errors)
3. salesAutomationService.ts (37 errors)
4. dockSchedulingService.ts (36 errors)
5. acaComplianceService.ts (34 errors)
6. performanceService.ts (34 errors)
7. bomExplosionService.ts (33 errors)
8. mrpEngine.ts (29 errors)
9. workflow-scheduler.ts (29 errors)
10. treasuryService.ts (26 errors)

IMPORTANT: Group schema changes by model. Each model's new fields should be added in one block.
Preserve existing fields — only add new ones.
```

### Prompt 4 — Fix schema drift in top 10 route files (Sprint B, ~260 errors)

```
In the backend, ~260 TS2339/TS2353/TS2561 errors exist in the top 10 route files because the
code references Prisma model fields that are missing from `backend/prisma/schema.prisma`.

Same approach as the services fix: for each file, identify missing fields, add them to the
schema, and run `npx prisma generate`. Fix code if the field doesn't make business sense.

Top 10 routes to fix:
1. finance-prisma.routes.ts (35 errors)
2. onboarding.routes.ts (31 errors)
3. field-service-prisma.routes.ts (26 errors)
4. sales-delivery.routes.ts (26 errors)
5. grc.routes.ts (25 errors)
6. mrp-api.routes.ts (23 errors)
7. rework-order.routes.ts (22 errors)
8. master-data-prisma.routes.ts (20 errors)
9. hcm.routes.ts (20 errors)
10. real-estate.routes.ts (18 errors)

After ALL changes: `cd backend && npx prisma generate`
```

### Prompt 5 — Fix schema drift in remaining services (Sprint B, ~195 errors)

```
Continue fixing schema drift in the remaining service files. Same approach as Prompt 3.

Remaining services to fix:
1. knowledgeBaseService.ts (19 errors)
2. supplyChainPlanningService.ts (18 errors)
3. recruitingService.ts (17 errors)
4. conversationHistoryService.ts (17 errors)
5. checkPrintingService.ts (16 errors)
6. skillsInventoryService.ts (16 errors)
7. bulk-operations.service.ts (15 errors)
8. glPostingService.ts (13 errors)
9. productionGanttService.ts (13 errors)
10. cycleCountService.ts (13 errors)
11. fxRevaluationService.ts (12 errors)
12. integration-runner.ts (12 errors)
13. productionConfirmationService.ts (12 errors)
14. poPdfService.ts (12 errors)
15. All remaining services with <12 errors each

After ALL changes: `cd backend && npx prisma generate`
```

### Prompt 6 — Fix schema drift in remaining routes (Sprint B, ~165 errors)

```
Continue fixing schema drift in the remaining route files. Same approach as Prompt 4.

Remaining routes to fix:
1. retail.routes.ts (17 errors)
2. business-partners.routes.ts (17 errors)
3. commerce-orders.routes.ts (16 errors)
4. recurringJournal.routes.ts (13 errors)
5. field-service-contracts.routes.ts (13 errors)
6. configuration.routes.ts (11 errors)
7. warehouse-api.routes.ts (10 errors)
8. inventory.routes.ts (9 errors)
9. hcm-compensation.routes.ts (9 errors)
10. commerce.routes.ts (9 errors)
11. physical-inventory.routes.ts (8 errors)
12. licensing.routes.ts (8 errors)
13. All remaining routes with <8 errors each

After ALL changes: `cd backend && npx prisma generate`
```

### Prompt 7 — Fix type safety issues (Sprint C, ~200 errors)

```
After schema drift is fixed, fix the remaining type safety errors:

1. TS2322 (Type not assignable) — ~76 errors
   Fix with proper type narrowing or explicit conversions
   
2. TS2345 (Argument type mismatch) — ~59 errors
   Common: Decimal vs number. Fix with `Number(decimalValue)` or `new Decimal(number)`
   
3. TS18046 ('unknown' type) — ~35 errors
   Add type assertions: `const config = jsonField as { key: Type }`
   
4. TS2352 (Type conversion) — ~31 errors
   Replace invalid `as` casts with proper type guards

Run `npx tsc --noEmit --project backend/tsconfig.json 2>&1 | Select-String "TS(2322|2345|18046|2352)"`
to get the list. Fix all, verify the count drops to 0.
```

### Prompt 8 — Fix remaining miscellaneous errors (Sprints D-F, ~50 errors)

```
Fix all remaining TS errors after the previous sprints:

1. TS2554 (Wrong argument count) — ~13 errors: Fix function signatures/callsites
2. TS2300 (Duplicate declarations) — ~6 errors: Remove duplicate names
3. TS2589 (Deep type instantiation) — ~6 errors: Simplify Prisma queries or add `as any`
4. TS2835 (Missing file extensions) — ~5 errors: Add `.js` extensions to imports
5. TS7029 (Unreachable code) — ~4 errors: Remove dead code after return/throw
6. TS2531 (Possibly null) — ~4 errors: Add null checks
7. TS2783 (Missing required properties) — ~3 errors: Add required fields
8. All other remaining errors

Target: 0 TS errors. Run `npx tsc --noEmit --project backend/tsconfig.json` and verify clean.
```

---

## Execution Order & Dependencies

```
Sprint A (Prompts 1-2) ← No dependencies, pure mechanical fixes
    ↓
Sprint B (Prompts 3-6) ← Requires prisma generate after schema changes
    ↓
Sprint C (Prompt 7)    ← Must run after Sprint B (error landscape changes)
    ↓
Sprint D-F (Prompt 8)  ← Final cleanup
```

**After each sprint, always run:**
```bash
cd backend
npx prisma generate          # If schema.prisma was modified
npx tsc --noEmit --project tsconfig.json 2>&1 | Select-String "error TS" | Measure-Object
```

## Tips for Efficient Fixing

1. **Fix Sprint A first** — these are mechanical regex-replaceable fixes that immediately drop 130 errors
2. **Group schema changes by model** — don't bounce between models, fix all missing fields on one model before moving to the next
3. **Use the error output** — `npx tsc 2>&1 | grep "FILENAME"` shows exactly what's missing per file
4. **Prisma type naming convention**: `Model` → `ModelWhereInput`, `ModelCreateInput`, `ModelUpdateInput`, `ModelInclude`, `ModelSelect`, `ModelOrderByWithRelationInput`
5. **After Sprint B, re-run the error count** — many TS2322/TS2345 errors will auto-resolve once the schema matches
6. **Don't skip `prisma generate`** — the TypeScript types are derived from schema.prisma, not the database

## Validation Checklist

- [ ] Sprint A complete: TS2503 = 0, TS2304 = 0
- [ ] Sprint B complete: TS2339 < 20, TS2353 = 0, TS2561 = 0
- [ ] Sprint C complete: TS2322 = 0, TS2345 = 0, TS18046 = 0
- [ ] Sprint D-F complete: All remaining = 0
- [ ] Final: `npx tsc --noEmit` exits with code 0
- [ ] Migration: `npx prisma migrate dev --name schema_drift_fixes` runs clean
