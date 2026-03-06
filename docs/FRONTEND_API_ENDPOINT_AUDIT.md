# Frontend API Endpoint Audit Report

> **Generated**: 2025-01-XX  
> **Scope**: All React Query hooks in `apps/web/hooks/use-*.ts` + delegated API clients in `apps/web/lib/*-api.ts`  
> **Backend reference**: Route registrations in `backend/src/app.ts` (lines 395–507)

---

## Executive Summary

| Metric | Count |
|--------|-------|
| Frontend files audited | 30 |
| Files with real API calls | 25 |
| Files returning mock/placeholder data only | 3 (`use-audit.ts`, `use-industries.ts`, `launchpad-api.ts`) |
| Unique API base prefixes used by frontend | 22 |
| **Base prefixes with NO backend route** | **8** |
| **Base prefix with VERSION MISMATCH** | **1** (`/api/v1/migration` vs `/api/migration`) |
| **Sub-path categories missing on backend** | **6+** |
| Total distinct endpoint URLs called | ~280+ |
| **Estimated broken endpoints** | **~140** (every endpoint under a missing base, plus sub-path mismatches) |

---

## 1. CRITICAL: Entire API Base Prefix Missing on Backend

These frontend files call an `API_BASE` that has **zero route registration** in `backend/src/app.ts`. Every single endpoint under these prefixes will return 404.

| # | Frontend File | Frontend `API_BASE` | Backend Has? | Endpoint Count | Severity |
|---|--------------|---------------------|-------------|----------------|----------|
| 1 | `use-compliance.ts` | `/api/compliance` | **NO** (`/api/audit` + `/api/grc` exist instead) | ~40 | CRITICAL |
| 2 | `use-consolidation.ts` | `/api/consolidation` | **NO** | ~35 | CRITICAL |
| 3 | `use-hrm.ts` | `/api/hrm` | **NO** (`/api/hcm` exists instead) | ~11 | CRITICAL |
| 4 | `use-pharma.ts` | `/api/pharma` | **NO** | ~15 | CRITICAL |
| 5 | `use-portal.ts` | `/api/portal` | **NO** | ~30 | CRITICAL |
| 6 | `use-search.ts` | `/api/search` | **NO** | 2 | HIGH |
| 7 | `launchpad-api.ts` | `/api/launchpad` | **NO** (currently all mock, but comments reference it) | 0 (mock) | LOW |

### 1.1 Version Mismatch

| Frontend File | Frontend Path | Backend Path | Impact |
|--------------|---------------|--------------|--------|
| `lib/api/migration.ts` | `/api/v1/migration/*` | `/api/migration/*` | ALL ~25 migration endpoints 404 |

---

## 2. PARTIAL: Base Exists but Sub-paths Are Wrong

### 2.1 Forge (`/api/forge`)

Backend registers:
- `/api/forge/workflows` ✅
- `/api/forge/integrations` ✅
- `/api/forge/ai` ✅
- `/api/v1/forge-forms` (note: versioned path!)

Frontend `forge-api.ts` calls:

| Frontend Endpoint | Method | Backend Exists? |
|-------------------|--------|----------------|
| `/api/forge/workflows` | GET | ✅ |
| `/api/forge/workflows/:id` | GET/PUT/DELETE | ✅ |
| `/api/forge/workflows/:id/status` | PATCH | ✅ |
| `/api/forge/workflows/:id/duplicate` | POST | ✅ |
| `/api/forge/workflows/:id/execute` | POST | ✅ |
| `/api/forge/workflows/:id/executions` | GET | ✅ |
| `/api/forge/workflows/:id/executions/:eid` | GET | ✅ |
| `/api/forge/workflows/:id/executions/:eid/cancel` | POST | ✅ |
| `/api/forge/forms` | GET/POST | **NO** (backend: `/api/v1/forge-forms`) |
| `/api/forge/forms/:id` | GET/PUT/DELETE | **NO** |
| `/api/forge/forms/slug/:slug` | GET | **NO** |
| `/api/forge/forms/:id/publish` | POST | **NO** |
| `/api/forge/forms/:id/responses` | GET/POST | **NO** |
| `/api/forge/forms/:id/responses/export` | GET | **NO** |
| `/api/forge/apps` | GET/POST | **NO** (no apps route registered) |
| `/api/forge/apps/:id` | GET/PUT/DELETE | **NO** |
| `/api/forge/apps/:id/publish` | POST | **NO** |
| `/api/forge/apps/:id/unpublish` | POST | **NO** |
| `/api/forge/apps/:id/export` | GET | **NO** |
| `/api/forge/apps/import` | POST | **NO** |
| `/api/forge/templates/workflows` | GET | **NO** |
| `/api/forge/templates/forms` | GET | **NO** |
| `/api/forge/templates/apps` | GET | **NO** |
| `/api/forge/templates/:type/:id/create` | POST | **NO** |

### 2.2 Sales (`/api/sales`)

Backend registers only: `/api/sales/deliveries`

Frontend `sales-api.ts` calls:

| Frontend Endpoint | Method | Backend Exists? |
|-------------------|--------|----------------|
| `/api/sales/orders` | GET | **NO** |
| `/api/sales/orders/:id` | GET | **NO** |
| `/api/sales/orders` | POST | **NO** |
| `/api/sales/orders/:id/status` | PATCH | **NO** |
| `/api/sales/deliveries` | GET | ✅ |
| `/api/sales/deliveries/wave` | POST | ✅ (likely) |
| `/api/sales/invoices` | GET | **NO** |
| `/api/sales/metrics` | GET | **NO** |
| `/api/sales/pipeline` | GET | **NO** |
| `/api/sales/insights` | GET | **NO** |
| `/api/sales/orders/export` | POST | **NO** |
| `/api/sales/orders/import` | POST | **NO** |

### 2.3 Operations — Warehouse & Logistics Sub-paths

Backend registers:
- `/api/operations` (general) ✅
- `/api/operations/inventory` ✅
- `/api/operations/production` ✅
- `/api/operations/procurement` ✅
- `/api/operations/physical-inventory` ✅
- `/api/operations/rework-orders` ✅
- `/api/warehouse` (separate prefix, NOT under `/api/operations`)

Frontend `operations-api.ts` calls:

| Frontend Endpoint | Method | Backend Exists? |
|-------------------|--------|----------------|
| `/api/operations/inventory/*` | various | ✅ |
| `/api/operations/production/*` | various | ✅ |
| `/api/operations/procurement/*` | various | ✅ |
| `/api/operations/warehouse/kpis` | GET | **NO** (backend: `/api/warehouse`) |
| `/api/operations/warehouse/summary` | GET | **NO** |
| `/api/operations/warehouse/waves` | GET | **NO** |
| `/api/operations/warehouse/waves/:id` | GET | **NO** |
| `/api/operations/warehouse/waves/:id/action` | POST | **NO** |
| `/api/operations/warehouse/dock-appointments` | GET | **NO** |
| `/api/operations/warehouse/alerts` | GET | **NO** |
| `/api/operations/logistics/metrics` | GET | **NO** (no logistics route at all) |
| `/api/operations/logistics/deliveries` | GET | **NO** |
| `/api/operations/logistics/deliveries/:id` | GET | **NO** |
| `/api/operations/logistics/fleet` | GET | **NO** |
| `/api/operations/logistics/fleet/:id` | GET | **NO** |
| `/api/operations/logistics/routes` | GET | **NO** |
| `/api/operations/logistics/routes/optimize` | POST | **NO** |
| `/api/operations/logistics/cold-chain-alerts` | GET | **NO** |

---

## 3. CONFIRMED WORKING: Base Prefix Matches Backend

| # | Frontend File | `API_BASE` | Backend Line | Status |
|---|--------------|-----------|-------------|--------|
| 1 | `use-admin.ts` | `/api/admin` | 499 | ✅ |
| 2 | `use-business-partners.ts` | `/api/business-partners` | 500 | ✅ |
| 3 | `commerce-api.ts` | `/api/commerce` | 421–423 | ✅ |
| 4 | `use-crm.ts` | `/api/crm` | 409 | ✅ |
| 5 | `use-entitlements.ts` | `/api/licensing` | 486 | ✅ |
| 6 | `use-field-service.ts` | `/api/field-service` | 411, 434–436 | ✅ |
| 7 | `finance-api.ts` | `/api/finance` | 412 | ✅ |
| 8 | `use-hcm.ts` | `/api/hcm` | 419 | ✅ |
| 9 | `use-planning.ts` | `/api/planning` | 425–428 | ✅ |
| 10 | `use-plm.ts` | `/api/plm` | 420 | ✅ |
| 11 | `use-treasury.ts` | `/api/treasury` | 410 | ✅ |
| 12 | `comms-api.ts` | `/api/comms` | 403 | ✅ |
| 13 | `operations-api.ts` | `/api/operations` | 396, 492–494 | ✅ (partial — see §2.3) |

---

## 4. Files With No Real API Calls (Mock/Placeholder Only)

| File | Notes |
|------|-------|
| `use-audit.ts` (245 lines) | All `queryFn` return hardcoded mock objects. Comments: "In production, this would fetch from API" |
| `use-industries.ts` (354 lines) | All `queryFn` return placeholder data. Comments: "call an API" |
| `launchpad-api.ts` (665 lines) | All functions use `setTimeout` + mock data. Comments reference `/api/launchpad` but no real `apiFetch` |

---

## 5. Detailed Broken Endpoint Inventory

### 5.1 `/api/compliance` — 40 endpoints, ALL broken

Source: [use-compliance.ts](apps/web/hooks/use-compliance.ts)

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/compliance/audits` | List audits |
| GET | `/api/compliance/audits/metrics` | Audit metrics |
| GET | `/api/compliance/audits/:id` | Single audit |
| GET | `/api/compliance/audits/:id/team` | Audit team members |
| POST | `/api/compliance/audits` | Create audit |
| PATCH | `/api/compliance/audits/:id` | Update audit |
| POST | `/api/compliance/audits/:id/advance` | Advance audit phase |
| DELETE | `/api/compliance/audits/:id` | Delete audit |
| POST | `/api/compliance/audits/:id/team` | Add team member |
| DELETE | `/api/compliance/audits/:id/team/:memberId` | Remove team member |
| GET | `/api/compliance/controls` | List controls |
| GET | `/api/compliance/controls/metrics` | Control metrics |
| GET | `/api/compliance/controls/:id` | Single control |
| POST | `/api/compliance/controls` | Create control |
| PATCH | `/api/compliance/controls/:id` | Update control |
| POST | `/api/compliance/controls/:id/test` | Test control |
| POST | `/api/compliance/controls/:id/evidence` | Upload evidence |
| DELETE | `/api/compliance/controls/:id` | Delete control |
| GET | `/api/compliance/findings` | List findings |
| GET | `/api/compliance/findings/:id` | Single finding |
| POST | `/api/compliance/findings` | Create finding |
| PATCH | `/api/compliance/findings/:id` | Update finding |
| PATCH | `/api/compliance/findings/:id/status` | Update status |
| POST | `/api/compliance/findings/:id/actions` | Add corrective action |
| PATCH | `/api/compliance/findings/:id/actions/:actionId` | Update action |
| GET | `/api/compliance/findings/export` | Export findings |
| GET | `/api/compliance/grc/stats` | GRC statistics |
| GET | `/api/compliance/grc/risks` | List risks |
| GET | `/api/compliance/grc/risks/:id` | Single risk |
| POST | `/api/compliance/grc/risks` | Create risk |
| PATCH | `/api/compliance/grc/risks/:id` | Update risk |
| DELETE | `/api/compliance/grc/risks/:id` | Delete risk |
| GET | `/api/compliance/grc/access-requests` | Access requests |
| POST | `/api/compliance/grc/access-requests` | Create access request |
| POST | `/api/compliance/grc/access-requests/:id/approve` | Approve |
| POST | `/api/compliance/grc/access-requests/:id/reject` | Reject |
| POST | `/api/compliance/grc/sod-analysis` | SOD analysis |
| GET | `/api/compliance/audit-log` | Audit log entries |
| GET | `/api/compliance/audit-log/:id` | Single entry |
| GET | `/api/compliance/audit-log/metrics` | Log metrics |
| POST | `/api/compliance/audit-log/verify` | Verify integrity |
| GET | `/api/compliance/audit-log/export` | Export log |

**Fix options:**
- A) Register `/api/compliance` router in backend, or
- B) Split frontend: audits → `/api/audit`, GRC → `/api/grc`, audit-log → `/api/audit`

### 5.2 `/api/consolidation` — 35 endpoints, ALL broken

Source: [use-consolidation.ts](apps/web/hooks/use-consolidation.ts)

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/consolidation/dashboard` | Dashboard data |
| POST | `/api/consolidation/run` | Run consolidation |
| POST | `/api/consolidation/dashboard/refresh` | Refresh dashboard |
| GET | `/api/consolidation/entities` | List entities |
| GET | `/api/consolidation/entities/:id` | Single entity |
| POST | `/api/consolidation/entities` | Create entity |
| PATCH | `/api/consolidation/entities/:id` | Update entity |
| DELETE | `/api/consolidation/entities/:id` | Delete entity |
| GET | `/api/consolidation/periods` | List periods |
| GET | `/api/consolidation/periods/current` | Current period |
| GET | `/api/consolidation/periods/:id` | Single period |
| POST | `/api/consolidation/periods` | Create period |
| POST | `/api/consolidation/periods/:id/lock` | Lock period |
| POST | `/api/consolidation/periods/:id/unlock` | Unlock period |
| GET | `/api/consolidation/groups` | List groups |
| GET | `/api/consolidation/groups/:id` | Single group |
| POST | `/api/consolidation/groups` | Create group |
| PATCH | `/api/consolidation/groups/:id` | Update group |
| DELETE | `/api/consolidation/groups/:id` | Delete group |
| GET | `/api/consolidation/eliminations` | List eliminations |
| GET | `/api/consolidation/eliminations/stats` | Elimination stats |
| POST | `/api/consolidation/eliminations/auto-generate` | Auto-generate |
| POST | `/api/consolidation/eliminations` | Create elimination |
| POST | `/api/consolidation/eliminations/:id/approve` | Approve |
| POST | `/api/consolidation/eliminations/:id/reject` | Reject |
| DELETE | `/api/consolidation/eliminations/:id` | Delete |
| GET | `/api/consolidation/ic-matching/transactions` | IC transactions |
| GET | `/api/consolidation/ic-matching/stats` | IC matching stats |
| POST | `/api/consolidation/ic-matching/auto-match` | Auto-match |
| POST | `/api/consolidation/ic-matching/manual-match` | Manual match |
| POST | `/api/consolidation/ic-matching/dispute` | Raise dispute |
| POST | `/api/consolidation/ic-matching/resolve` | Resolve dispute |
| GET | `/api/consolidation/ic-matching/export` | Export |
| GET | `/api/consolidation/reports/consolidated` | Consolidated reports |
| POST | `/api/consolidation/reports/export` | Export report |
| POST | `/api/consolidation/reports/share` | Share report |
| POST | `/api/consolidation/reports/print` | Print report |

**Fix**: Create `backend/src/routes/consolidation.routes.ts` and register at `/api/consolidation`

### 5.3 `/api/hrm` — 11 endpoints, ALL broken

Source: [use-hrm.ts](apps/web/hooks/use-hrm.ts)

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/hrm/employees` | List employees |
| GET | `/api/hrm/employees/:id` | Single employee |
| GET | `/api/hrm/org-chart` | Org chart |
| GET | `/api/hrm/departments` | Departments |
| GET | `/api/hrm/positions` | Positions |
| GET | `/api/hrm/employees/stats` | Employee stats |
| POST | `/api/hrm/employees` | Create employee |
| PATCH | `/api/hrm/employees/:id` | Update employee |
| PATCH | `/api/hrm/employees/:id/status` | Update status |
| POST | `/api/hrm/employees/:id/terminate` | Terminate |
| POST | `/api/hrm/employees/:id/transfer` | Transfer |

**Fix option A**: Change frontend `API_BASE` from `/api/hrm` to `/api/hcm`
**Fix option B**: Register `/api/hrm` as an alias in backend

### 5.4 `/api/pharma` — 15 endpoints, ALL broken

Source: [use-pharma.ts](apps/web/hooks/use-pharma.ts)

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/pharma/validation` | Validation data |
| GET | `/api/pharma/release-queue` | Release queue |
| GET | `/api/pharma/cold-chain` | Cold chain data |
| GET | `/api/pharma/audit-trail` | Audit trail |
| POST | `/api/pharma/batches/:lotNumber/release` | Release batch |
| POST | `/api/pharma/batches/:lotNumber/hold` | Place hold |
| POST | `/api/pharma/batches/:lotNumber/hold/:holdId/release` | Release hold |
| POST | `/api/pharma/deviations` | Create deviation |
| GET | `/api/pharma/deviations` | List deviations |
| POST | `/api/pharma/cold-chain/alerts/:alertId/acknowledge` | Acknowledge alert |
| POST | `/api/pharma/cold-chain/reroute` | Reroute |
| POST | `/api/pharma/automations/approve` | Approve automation |
| POST | `/api/pharma/compliance/export-cfr` | Export CFR |
| GET | `/api/pharma/compliance/gmp` | GMP compliance |
| PUT | `/api/pharma/batches/:lotNumber/gates` | Update gates |

**Fix**: Create `backend/src/routes/pharma.routes.ts` and register at `/api/pharma`

### 5.5 `/api/portal` — ~30 endpoints, ALL broken

Source: [use-portal.ts](apps/web/hooks/use-portal.ts)

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/portal/carriers` | Carriers |
| GET | `/api/portal/supplier-requests` | Supplier requests |
| GET | `/api/portal/customer-orders` | Customer orders |
| GET | `/api/portal/documents` | Documents |
| GET | `/api/portal/temperature-feeds` | Temperature feeds |
| GET | `/api/portal/forecasts` | Forecasts |
| GET | `/api/portal/settings/profile` | User profile |
| PUT | `/api/portal/settings/profile` | Update profile |
| GET | `/api/portal/settings/company` | Company settings |
| PUT | `/api/portal/settings/company` | Update company |
| GET | `/api/portal/settings/notifications` | Notification prefs |
| PUT | `/api/portal/settings/notifications` | Update notifications |
| GET | `/api/portal/settings/branding` | Branding |
| PUT | `/api/portal/settings/branding` | Update branding |
| GET | `/api/portal/settings/team` | Team members |
| POST | `/api/portal/settings/team/invite` | Invite member |
| PATCH | `/api/portal/settings/team/:id` | Update member role |
| DELETE | `/api/portal/settings/team/:id` | Remove member |
| GET | `/api/portal/settings/payment-methods` | Payment methods |
| POST | `/api/portal/settings/payment-methods/:id/default` | Set default |
| DELETE | `/api/portal/settings/payment-methods/:id` | Remove method |
| GET | `/api/portal/settings/sessions` | Active sessions |
| DELETE | `/api/portal/settings/sessions/:id` | Revoke session |
| POST | `/api/portal/settings/security/password` | Change password |
| GET | `/api/portal/partner/info` | Partner info |
| GET | `/api/portal/partner/balance` | Partner balance |
| GET | `/api/portal/partner/user` | Partner user |
| GET | `/api/portal/partner/notifications` | Notifications |
| GET | `/api/portal/support/tickets` | Support tickets |
| GET | `/api/portal/support/tickets/:id` | Single ticket |
| GET | `/api/portal/support/stats` | Ticket stats |
| GET | `/api/portal/support/contact` | Support contact |
| POST | `/api/portal/support/tickets` | Create ticket |
| POST | `/api/portal/support/tickets/:id/messages` | Send message |
| POST | `/api/portal/support/tickets/:id/escalate` | Escalate ticket |

**Fix**: Create `backend/src/routes/portal.routes.ts` and register at `/api/portal`

### 5.6 `/api/search` — 2 endpoints, ALL broken

Source: [use-search.ts](apps/web/hooks/use-search.ts)

| Method | Endpoint | Purpose |
|--------|----------|---------|
| GET | `/api/search` | Search |
| GET | `/api/search/suggestions` | Suggestions |

**Fix**: Create `backend/src/routes/search.routes.ts` and register at `/api/search`

### 5.7 `/api/v1/migration` — ~25 endpoints, ALL broken (version mismatch)

Source: [lib/api/migration.ts](apps/web/lib/api/migration.ts)

Frontend uses `BASE_PATH = '/api/v1/migration'` but backend registers at `/api/migration`.

| Method | Frontend Endpoint | Correct Backend Path |
|--------|-------------------|---------------------|
| GET | `/api/v1/migration/connections` | `/api/migration/connections` |
| GET | `/api/v1/migration/connections/:id` | `/api/migration/connections/:id` |
| POST | `/api/v1/migration/connections` | `/api/migration/connections` |
| PUT | `/api/v1/migration/connections/:id` | `/api/migration/connections/:id` |
| POST | `/api/v1/migration/connections/:id/test` | `/api/migration/connections/:id/test` |
| DELETE | `/api/v1/migration/connections/:id` | `/api/migration/connections/:id` |
| GET | `/api/v1/migration/projects` | `/api/migration/projects` |
| GET | `/api/v1/migration/projects/:id` | `/api/migration/projects/:id` |
| POST | `/api/v1/migration/projects` | `/api/migration/projects` |
| PUT | `/api/v1/migration/projects/:id` | `/api/migration/projects/:id` |
| DELETE | `/api/v1/migration/projects/:id` | `/api/migration/projects/:id` |
| GET | `/api/v1/migration/modules` | `/api/migration/modules` |
| GET | `/api/v1/migration/modules/:code/schema` | `/api/migration/modules/:code/schema` |
| GET | `/api/v1/migration/projects/:id/modules/:mod/mappings` | `/api/migration/...` |
| PUT | `/api/v1/migration/projects/:id/modules/:mod/mappings` | `/api/migration/...` |
| POST | `/api/v1/migration/projects/:id/modules/:mod/mappings/auto-generate` | `/api/migration/...` |
| GET | `/api/v1/migration/runs` | `/api/migration/runs` |
| GET | `/api/v1/migration/runs/:id` | `/api/migration/runs/:id` |
| POST | `/api/v1/migration/runs` | `/api/migration/runs` |
| POST | `/api/v1/migration/runs/:id/pause` | `/api/migration/runs/:id/pause` |
| POST | `/api/v1/migration/runs/:id/resume` | `/api/migration/runs/:id/resume` |
| POST | `/api/v1/migration/runs/:id/cancel` | `/api/migration/runs/:id/cancel` |
| POST | `/api/v1/migration/runs/:id/retry` | `/api/migration/runs/:id/retry` |
| GET | `/api/v1/migration/runs/:id/progress` | `/api/migration/runs/:id/progress` |
| GET | `/api/v1/migration/runs/:id/progress/stream` | `/api/migration/.../stream` (SSE) |
| GET | `/api/v1/migration/runs/:id/report` | `/api/migration/runs/:id/report` |
| GET | `/api/v1/migration/runs/:id/reconciliation` | `/api/migration/runs/:id/reconciliation` |
| POST | `/api/v1/migration/projects/:id/assess` | `/api/migration/projects/:id/assess` |
| GET | `/api/v1/migration/projects/:id/assessment` | `/api/migration/projects/:id/assessment` |
| GET | `/api/v1/migration/runs/:id/dead-letter` | `/api/migration/runs/:id/dead-letter` |
| POST | `/api/v1/migration/runs/:id/dead-letter/:eid/retry` | `/api/migration/.../retry` |
| POST | `/api/v1/migration/runs/:id/dead-letter/:eid/skip` | `/api/migration/.../skip` |

**Fix**: Change `BASE_PATH` in `apps/web/lib/api/migration.ts` from `'/api/v1/migration'` to `'/api/migration'`

---

## 6. Sub-path Concerns on Otherwise Valid Bases

These bases exist but specific frontend endpoints may not be implemented in the backend router. These require deeper route-by-route verification.

### 6.1 `/api/admin` — Potentially missing sub-routes

Frontend `use-admin.ts` calls these sub-paths. The `/api/admin` router exists, but some may not be handled:

| Endpoint | Likely Status |
|----------|--------------|
| `/api/admin/users` | Needs verification |
| `/api/admin/activity` | Needs verification |
| `/api/admin/departments` | Needs verification |
| `/api/admin/security` | Needs verification |
| `/api/admin/ai-access` | Needs verification |
| `/api/admin/audit` | Needs verification |
| `/api/admin/migration/waves` | **Likely NO** — migration is at `/api/migration`, not `/api/admin/migration` |
| `/api/admin/migration/telemetry` | **Likely NO** |
| `/api/admin/migration/insights` | **Likely NO** |
| `/api/admin/migration/waves/:waveId/checklist` | **Likely NO** |
| `/api/admin/migration/waves/:waveId/cutover` | **Likely NO** |
| `/api/admin/organization` | Needs verification (maybe at `/api/organizations`) |
| `/api/admin/integrations` | Needs verification |
| `/api/admin/notifications` | Needs verification (maybe at `/api/notifications`) |
| `/api/admin/billing` | Needs verification |
| `/api/admin/data-retention` | Needs verification |
| `/api/admin/modules` | Needs verification |

### 6.2 `/api/hcm` — Payroll/time-off/performance sub-routes

Frontend `use-hcm.ts` calls payroll-specific endpoints that may not exist on the HCM router:

| Endpoint | Concern |
|----------|---------|
| `/api/hcm/payroll/metrics` | HCM router may not have payroll sub-routes |
| `/api/hcm/payroll/employees` | May need separate payroll module |
| `/api/hcm/payroll/runs` | May need separate payroll module |
| `/api/hcm/payroll/compliance` | May need separate payroll module |
| `/api/hcm/payroll/calendar` | May need separate payroll module |
| `/api/hcm/time-off/requests` | Needs verification |
| `/api/hcm/performance/reviews` | HCM-advanced performance is at `/api/hcm-advanced/performance` |
| `/api/hcm/training/enrollments` | Needs verification |

### 6.3 `/api/treasury` — Specific sub-routes

Frontend `use-treasury.ts` calls:

| Endpoint | Concern |
|----------|---------|
| `/api/treasury/stats` | Needs verification |
| `/api/treasury/transfers` | Needs verification |
| `/api/treasury/transfers/:id` | Needs verification |
| `/api/treasury/accounts/balances` | Needs verification |
| `/api/treasury/cash-position` | Needs verification |
| `/api/treasury/cash-flow` | Needs verification |

### 6.4 `/api/finance` — Revenue recognition sub-routes

Frontend `finance-api.ts` calls many revenue recognition endpoints. These may or may not be in the finance router:

| Endpoint | Concern |
|----------|---------|
| `/api/finance/revenue-recognition/metrics` | Needs verification |
| `/api/finance/revenue-recognition/contracts` | Needs verification |
| `/api/finance/revenue-recognition/contracts/:id` | Needs verification |
| `/api/finance/revenue-recognition/contracts/:id/recognize` | Needs verification |
| `/api/finance/revenue-recognition/trends` | Needs verification |
| `/api/finance/revenue-recognition/alerts` | Needs verification |
| `/api/finance/revenue-recognition/disclosures` | Needs verification |
| `/api/finance/revenue-recognition/export` | Needs verification |
| `/api/finance/period-close/status` | Needs verification |
| `/api/finance/period-close/tasks/:id` | Needs verification |
| `/api/finance/period-close/tasks/:id/complete` | Needs verification |
| `/api/finance/period-close/export` | Needs verification |
| `/api/finance/period-close/calendar` | Needs verification |

### 6.5 `/api/plm` — Extended PLM sub-routes

Frontend `use-plm.ts` calls many endpoints beyond basic products/BOMs:

| Endpoint | Concern |
|----------|---------|
| `/api/plm/ecos` | Needs verification |
| `/api/plm/npd` | Needs verification (New Product Development) |
| `/api/plm/npd/:id/advance` | Needs verification |
| `/api/plm/npd/:id/gates/:gateId/review` | Needs verification |
| `/api/plm/formulas` | Needs verification |
| `/api/plm/formulas/:id` | Needs verification |
| `/api/plm/formulas/:id/cost` | Needs verification |
| `/api/plm/formulas/:id/clone` | Needs verification |
| `/api/plm/formulas/:id/scale` | Needs verification |
| `/api/plm/formulas/:id/submit-review` | Needs verification |
| `/api/plm/formulas/:id/approve` | Needs verification |
| `/api/plm/products/export` | Needs verification |
| `/api/plm/products/import` | Needs verification |
| `/api/plm/products/:id/clone` | Needs verification |
| `/api/plm/products/:id/archive` | Needs verification |

### 6.6 `/api/planning` — MRP sub-routes

Frontend `use-planning.ts` calls MRP-specific endpoints:

| Endpoint | Concern |
|----------|---------|
| `/api/planning/mrp` | Backend has `/api/mrp` as a separate prefix — this path may 404 |
| `/api/planning/mrp/run` | Same concern |
| `/api/planning/mrp/convert` | Same concern |
| `/api/planning/purchase-orders` | Needs verification |
| `/api/planning/schedule` | Needs verification |
| `/api/planning/constraints` | Needs verification |
| `/api/planning/optimize` | Needs verification |
| `/api/planning/orders/:id/status` | Needs verification |

---

## 7. Comms API — Verified Working

Source: [comms-api.ts](apps/web/lib/comms-api.ts) → `/api/comms` ✅ EXISTS

| Method | Endpoint | Status |
|--------|----------|--------|
| GET | `/api/comms/channels` | ✅ |
| GET | `/api/comms/channels/:id/messages` | ✅ |
| POST | `/api/comms/channels/:id/messages` | ✅ |
| PATCH | `/api/comms/messages/:id` | ✅ |
| DELETE | `/api/comms/messages/:id` | ✅ |
| POST | `/api/comms/messages/:id/reactions` | ✅ |
| POST | `/api/comms/messages/:id/pin` | ✅ |
| GET | `/api/comms/presence` | ✅ |
| POST | `/api/comms/channels` | ✅ |
| GET | `/api/comms/messages/:id/thread` | ✅ |

---

## 8. Recommended Fix Priority

### Priority 1 — Quick Wins (fix in frontend, no backend changes)

| Fix | File | Change |
|-----|------|--------|
| Migration version mismatch | `apps/web/lib/api/migration.ts` | `BASE_PATH = '/api/v1/migration'` → `'/api/migration'` |
| HRM vs HCM naming | `apps/web/hooks/use-hrm.ts` | `API_BASE = '/api/hrm'` → `'/api/hcm'` |
| Forge forms path | `apps/web/lib/forge-api.ts` | `/api/forge/forms` → `/api/v1/forge-forms` |
| Operations warehouse path | `apps/web/lib/operations-api.ts` | `/api/operations/warehouse` → `/api/warehouse` |
| Planning MRP path | `apps/web/hooks/use-planning.ts` | `/api/planning/mrp` → `/api/mrp` |

### Priority 2 — Backend Route Creation Required

| Route | Complexity | Endpoints |
|-------|-----------|-----------|
| `/api/compliance` | HIGH | ~40 endpoints (audits, controls, findings, GRC, audit-log) |
| `/api/consolidation` | HIGH | ~35 endpoints (entities, periods, groups, eliminations, IC matching, reports) |
| `/api/portal` | HIGH | ~30 endpoints (settings, partner, support) |
| `/api/pharma` | MEDIUM | ~15 endpoints (batches, deviations, cold chain, compliance) |
| `/api/search` | LOW | 2 endpoints |

### Priority 3 — Backend route additions on existing routers

| Router | Missing Sub-routes |
|--------|-------------------|
| `/api/sales` | orders, invoices, metrics, pipeline, insights, export/import |
| `/api/operations` | logistics/* (entire sub-module) |
| `/api/forge` | apps/*, templates/* |
| `/api/admin` | migration/*, billing, data-retention, modules |

---

## 9. Impact Summary

| Category | Count | Impact |
|----------|-------|--------|
| **Fully broken prefixes** | 8 bases × ~170 endpoints | 100% 404 — entire feature modules inoperable |
| **Version mismatch** | 1 base × ~25 endpoints | 100% 404 — migration toolkit unusable |
| **Sub-path mismatches** | 3+ bases × ~30 endpoints | 100% 404 for affected operations |
| **Needs verification** | 5+ bases × ~50 endpoints | May work, may 404 depending on router implementation |
| **Confirmed working** | 13 bases + comms | Prefix exists; sub-routes likely implemented |
| **Mock-only (no risk)** | 3 files | No real API calls made |

**Total estimated broken endpoints: ~225 out of ~280+ frontend API calls (~80%)**
