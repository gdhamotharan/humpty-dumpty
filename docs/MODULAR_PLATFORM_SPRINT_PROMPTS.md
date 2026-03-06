# DAYBOOKS Modular Platform Refocus — Sprint Prompts

> **Purpose**: Copy-paste each sprint prompt into a new AI chat session to implement that sprint.
> **Order**: Execute sprints 1→6 sequentially. Each sprint depends on the previous one.
> **Estimated total effort**: 6 sprints × 2-4 hours each = 12-24 hours of implementation.

---

## SPRINT 1: Seed the Module Registry & Edition Catalog

### Goal
Populate the existing `Edition`, `Module`, `ModuleEditionPricing` tables with DAYBOOKS's canonical module catalog so every subsequent sprint can reference real module slugs. Also seed a default `TenantSubscription` + `TenantModule` rows for the demo tenant.

### Context
- The licensing schema models already exist in `backend/prisma/schema.prisma` (lines ~18232-18560): `Edition`, `Module`, `ModuleEditionPricing`, `TenantSubscription`, `TenantModule`, `TenantEntitlement`, `TenantAIAgent`, `TenantUsage`, `BillingEvent`.
- The seed file `backend/prisma/seed.ts` (~1,500 lines) seeds business data but has **zero** licensing/module seed data.
- The licensing API at `backend/src/routes/licensing.routes.ts` (702 lines) already has CRUD for editions, modules, subscriptions, and entitlements — it's mounted at `/api/licensing`.
- The `Tenant` model exists at schema line ~1356 with relations: `subscription TenantSubscription?`, `modules TenantModule[]`, `entitlements TenantEntitlement[]`, `aiAgents TenantAIAgent[]`, `usage TenantUsage[]`.

### Prompt

```
I need you to seed the DAYBOOKS module registry. The licensing Prisma models already exist (Edition, Module, ModuleEditionPricing, TenantSubscription, TenantModule, TenantEntitlement, TenantAIAgent). They are currently EMPTY — no seed data.

**FILES TO MODIFY:**

1. `backend/prisma/seed.ts` — Add a new `seedLicensing()` function and call it from `main()`.

**WHAT TO SEED:**

### Editions (4 tiers):
| slug | name | pricePerUser/month | maxUsers | features (JSON) |
|------|------|--------------------|----------|-----------------|
| starter | Starter | 29.00 | 25 | { maxModules: 3, maxAiQueries: 500, support: "email" } |
| growth | Growth | 79.00 | 100 | { maxModules: 8, maxAiQueries: 5000, support: "priority" } |
| business | Business | 149.00 | 500 | { maxModules: 20, maxAiQueries: 25000, support: "dedicated" } |
| enterprise | Enterprise | 299.00 | null (unlimited) | { maxModules: null, maxAiQueries: null, support: "24x7" } |

### Modules (18 canonical modules):
| slug | name | category | aiAgentSlug | requiredModules | trialDays |
|------|------|----------|-------------|-----------------|-----------|
| core | Core Platform | platform | agent-orchestrator | [] | 0 |
| crm | CRM | functional | crm-agent | [] | 30 |
| finance | Finance & Accounting | functional | finance-agent | [] | 30 |
| treasury | Treasury Management | functional | treasury-agent | [finance] | 30 |
| hcm | Human Capital Management | functional | hrm-agent | [] | 30 |
| plm | Product Lifecycle Management | functional | plm-agent | [] | 30 |
| scm | Supply Chain Management | functional | supply-chain-agent | [] | 30 |
| commerce | Commerce | functional | commerce-agent | [] | 30 |
| ehs | Environment Health & Safety | functional | ehs-agent | [] | 30 |
| fsm | Field Service Management | functional | field-service-agent | [] | 30 |
| manufacturing | Manufacturing & MES | functional | manufacturing-agent | [] | 30 |
| quality | Quality Management | functional | qa-agent | [] | 30 |
| warehouse | Warehouse Management | functional | warehouse-agent | [] | 30 |
| planning | DaybooksIQ Planning | functional | daybooksiq | [] | 30 |
| compliance | Audit & Compliance | functional | grc-agent | [] | 30 |
| projects | Project Management | functional | project-agent | [] | 30 |
| documents | Document Management | functional | documents-agent | [] | 30 |
| forge | Forge App Builder | enterprise | null | [] | 14 |

### ModuleEditionPricing:
- `core` module: free on all editions (priceMonthly: 0)
- All `functional` modules: starter=$19/mo, growth=$15/mo, business=$12/mo, enterprise=$0 (included)
- `forge`: not available on starter, growth=$49/mo, business=$39/mo, enterprise=$0

### Demo Tenant Setup:
- Find or create a Tenant with code "demo"
- Create a TenantSubscription on the "growth" edition with status "active", 10 seats
- Activate these TenantModules for the demo tenant: core, crm, finance, hcm (to simulate a client that picked 4 modules)
- Create TenantEntitlements for the activated modules' features
- Create TenantAIAgent entries for the activated modules' agents

Use `prisma.edition.upsert()`, `prisma.module.upsert()`, etc. so the seed is idempotent.

**ALSO CREATE:**
2. `backend/prisma/seed-licensing.ts` — Extract the licensing seed into its own file for clarity, imported by seed.ts.

**VALIDATION:**
After seeding, running `SELECT count(*) FROM editions` should return 4, `SELECT count(*) FROM modules` should return 18, and the demo tenant should have 4 active modules.
```

---

## SPRINT 2: Wire Backend Entitlement Enforcement

### Goal
Apply the existing `requireModule()` middleware to every module route mount in `backend/src/app.ts` so that API endpoints are gated by the tenant's active modules.

### Context
- `backend/src/middleware/entitlements.ts` (240 lines) exports `requireModule(slug)`, `requireFeature(feature)`, `requireAIAgent(slug)`, `checkUsageQuota(metric, limit)`, `loadEntitlements`, `requireAnyFeature(features)`, `requireAllFeatures(features)`. These are **fully implemented but applied to zero routes**.
- `backend/src/app.ts` (~532 lines) mounts ~87 route groups. Currently all use only `authMiddleware({ required: true }), requireTenantAccess` — no module checks.
- The `requireModule()` middleware loads the tenant's `TenantModule` rows and returns 403 `{ error: "Module not available", module: slug, upgradeUrl: "..." }` if the module isn't active.

### Prompt

```
The entitlement middleware at `backend/src/middleware/entitlements.ts` is fully implemented but applied to ZERO routes. I need you to wire `requireModule()` into every module route mount in `backend/src/app.ts`.

**FILE TO MODIFY:**
`backend/src/app.ts` (the main Express server file, ~532 lines)

**WHAT TO DO:**

For every `app.use()` call that mounts a module route, add the appropriate `requireModule('slug')` middleware AFTER `authMiddleware` and `requireTenantAccess` but BEFORE the route handler.

First, add the import at the top of app.ts:
```typescript
import { requireModule, loadEntitlements } from './middleware/entitlements';
```

Then apply `loadEntitlements` globally (once, after auth middleware), so entitlements are available to all downstream handlers:
```typescript
app.use(loadEntitlements); // Add this right after the global authMiddleware
```

Then add `requireModule()` to each module's route mount. Here is the complete mapping:

| Route Prefix | Module Slug | Current Code → New Code |
|---|---|---|
| `/api/crm` | crm | Add `requireModule('crm')` |
| `/api/treasury` | treasury | Add `requireModule('treasury')` |
| `/api/finance` (finance-prisma) | finance | Add `requireModule('finance')` |
| `/api/v1/finance` | finance | Add `requireModule('finance')` |
| `/api/hcm` | hcm | Add `requireModule('hcm')` |
| `/api/hcm-advanced/*` (recruiting, performance, succession, compensation) | hcm | Add `requireModule('hcm')` |
| `/api/plm` | plm | Add `requireModule('plm')` |
| `/api/commerce` (all 3 commerce route files) | commerce | Add `requireModule('commerce')` |
| `/api/ehs` (all 4 EHS route files) | ehs | Add `requireModule('ehs')` |
| `/api/field-service/*` (all field-service route files) | fsm | Add `requireModule('fsm')` |
| `/api/scm/*` (all 5 SCM route files) | scm | Add `requireModule('scm')` |
| `/api/operations/*` (production, procurement, inventory) | manufacturing | Add `requireModule('manufacturing')` |
| `/api/manufacturing` | manufacturing | Add `requireModule('manufacturing')` |
| `/api/mes` | manufacturing | Add `requireModule('manufacturing')` |
| `/api/quality` | quality | Add `requireModule('quality')` |
| `/api/qa` | quality | Add `requireModule('quality')` |
| `/api/warehouse` | warehouse | Add `requireModule('warehouse')` |
| `/api/receiving` | warehouse | Add `requireModule('warehouse')` |
| `/api/picking` | warehouse | Add `requireModule('warehouse')` |
| `/api/dock-scheduling` | warehouse | Add `requireModule('warehouse')` |
| `/api/cycle-count` | warehouse | Add `requireModule('warehouse')` |
| `/api/planning/*` (all planning route files) | planning | Add `requireModule('planning')` |
| `/api/mrp` | planning | Add `requireModule('planning')` |
| `/api/sop` | planning | Add `requireModule('planning')` |
| `/api/demand` | planning | Add `requireModule('planning')` |
| `/api/audit` | compliance | Add `requireModule('compliance')` |
| `/api/grc` | compliance | Add `requireModule('compliance')` |
| `/api/projects` | projects | Add `requireModule('projects')` |
| `/api/documents` | documents | Add `requireModule('documents')` |
| `/api/forge/*` (all forge route files) | forge | Add `requireModule('forge')` |
| `/api/real-estate` | real-estate | (SKIP — this is a niche module, leave as-is for now) |
| `/api/print` | core | (SKIP — printing is cross-module) |
| `/api/mobile` | core | (SKIP — mobile is cross-module) |

**DO NOT add requireModule() to these routes** (they are part of the core platform):
- `/api/auth/*` — authentication
- `/api/users`, `/api/roles` — user management
- `/api/organizations` — org management
- `/api/admin/*` — admin routes
- `/api/notifications` — notifications
- `/api/onboarding` — onboarding
- `/api/comms` — communications
- `/api/health`, `/api/monitoring` — health checks
- `/api/licensing` — the licensing API itself
- `/api/webhooks` — webhooks
- `/api/search` — global search
- `/api/migration` — migration toolkit
- `/api/decision*` — decision intelligence (core AI brain)
- `/api/agents`, `/api/orchestrator` — agent orchestration (core AI brain)
- `/api/billing` — billing management
- `/api/bulk` — bulk operations utility

**EXAMPLE of the change pattern:**
```typescript
// BEFORE:
app.use('/api/crm', authMiddleware({ required: true }), requireTenantAccess, crmPrismaRoutes);

// AFTER:
app.use('/api/crm', authMiddleware({ required: true }), requireTenantAccess, requireModule('crm'), crmPrismaRoutes);
```

**VALIDATION:**
After this change, if a tenant does NOT have the 'plm' module activated, calling `GET /api/plm/products` should return:
```json
{ "error": "Module not available", "module": "plm", "upgradeUrl": "/settings/billing" }
```
with HTTP 403.

Routes without requireModule (core routes) should continue working for all authenticated users.
```

---

## SPRINT 3: Rebuild Frontend Navigation as Module-Aware

### Goal
Restructure the sidebar navigation so that every module section has a `moduleId` and is dynamically shown/hidden based on the tenant's activated modules (fetched from the server, not localStorage).

### Context
- `apps/web/lib/navigation.ts` (593 lines) defines `navigationSections` with only 5 sections covering ~31 items. Only 7 items have `moduleId`. Major modules (CRM, Finance, HCM, PLM, Commerce, EHS, FSM, SCM, Planning, Compliance, etc.) are NOT in the sidebar at all.
- `apps/web/hooks/use-entitlements.ts` (464 lines) has `useActiveModules()`, `useHasModule()`, `useHasFeature()` — fully implemented but unused outside settings pages.
- `apps/web/stores/organization-settings.ts` (113 lines) stores `enabledModules` in localStorage — this is the WRONG source of truth.
- `apps/web/app/(dashboard)/layout.tsx` (348 lines) calls `getNavigationForOrganization()` which reads from the localStorage store, not from server entitlements.

### Prompt

```
The sidebar navigation needs to be rebuilt to be module-aware. Currently only 7 of ~31 nav items have `moduleId`, and major modules (CRM, Finance, HCM, PLM, etc.) aren't even in the sidebar. The navigation uses localStorage for module checks instead of the server entitlement API.

**FILES TO MODIFY:**

### 1. `apps/web/lib/navigation.ts` — Complete rewrite of `navigationSections`

Replace the current `navigationSections` array with a comprehensive module-aware structure. Every module section must have a `moduleId` that maps to the module slugs from Sprint 1.

Here is the COMPLETE new navigation structure:

```typescript
export const navigationSections: NavSection[] = [
  // ===== ALWAYS VISIBLE (Core Platform) =====
  {
    id: 'platform',
    title: 'Platform Control',
    requiredRole: 'SUPER_ADMIN',
    items: [
      { label: 'Super Admin Dashboard', href: '/super-admin/dashboard', icon: 'Shield', requiredRole: 'SUPER_ADMIN' },
      { label: 'Tenant Management', href: '/tenant-overview', icon: 'Building2', requiredRole: 'SUPER_ADMIN' },
      { label: 'Platform Settings', href: '/super-admin/settings', icon: 'Settings', requiredRole: 'SUPER_ADMIN' },
      { label: 'System Health', href: '/system-health', icon: 'Activity', requiredRole: 'SUPER_ADMIN' },
    ],
  },
  {
    id: 'admin',
    title: 'Administration',
    requiredRole: 'TENANT_ADMIN',
    items: [
      { label: 'User Management', href: '/admin/users', icon: 'Users', requiredRole: 'TENANT_ADMIN' },
      { label: 'Roles & Permissions', href: '/admin/roles', icon: 'ShieldCheck', requiredRole: 'TENANT_ADMIN' },
      { label: 'Org Settings', href: '/settings/organization', icon: 'Building', requiredRole: 'TENANT_ADMIN' },
      { label: 'Security', href: '/admin/security', icon: 'Lock', requiredRole: 'TENANT_ADMIN' },
      { label: 'Audit Log', href: '/admin/audit-log', icon: 'FileText', requiredRole: 'TENANT_ADMIN' },
    ],
  },
  {
    id: 'home',
    title: 'Home',
    items: [
      { label: 'Dashboard', href: '/launchpad', icon: 'LayoutDashboard' },
      { label: 'Notifications', href: '/notifications', icon: 'Bell' },
      { label: 'AI Assistant', href: '/ai', icon: 'Sparkles' },
    ],
  },

  // ===== MODULE SECTIONS (only visible when module is active) =====
  {
    id: 'crm',
    title: 'CRM',
    moduleId: 'crm',
    items: [
      { label: 'Accounts', href: '/crm/accounts', icon: 'Building2' },
      { label: 'Contacts', href: '/crm/contacts', icon: 'Users' },
      { label: 'Opportunities', href: '/crm/opportunities', icon: 'Target' },
      { label: 'Leads', href: '/crm/leads', icon: 'UserPlus' },
      { label: 'Activities', href: '/crm/activities', icon: 'Calendar' },
    ],
  },
  {
    id: 'finance',
    title: 'Finance',
    moduleId: 'finance',
    items: [
      { label: 'General Ledger', href: '/finance/general-ledger', icon: 'BookOpen' },
      { label: 'Accounts Payable', href: '/finance/accounts-payable', icon: 'CreditCard' },
      { label: 'Accounts Receivable', href: '/finance/accounts-receivable', icon: 'Receipt' },
      { label: 'Budgets', href: '/finance/budgets', icon: 'PiggyBank' },
      { label: 'Reports', href: '/finance/reports', icon: 'BarChart3' },
    ],
  },
  {
    id: 'treasury',
    title: 'Treasury',
    moduleId: 'treasury',
    items: [
      { label: 'Cash Management', href: '/treasury/cash', icon: 'Banknote' },
      { label: 'Bank Accounts', href: '/treasury/bank-accounts', icon: 'Landmark' },
      { label: 'Payments', href: '/treasury/payments', icon: 'ArrowRightLeft' },
      { label: 'FX Management', href: '/treasury/fx', icon: 'Globe' },
      { label: 'CFO Dashboard', href: '/treasury/cfo-dashboard', icon: 'LineChart' },
    ],
  },
  {
    id: 'hcm',
    title: 'Human Capital',
    moduleId: 'hcm',
    items: [
      { label: 'Employees', href: '/hcm/employees', icon: 'Users' },
      { label: 'Recruiting', href: '/hcm/recruiting', icon: 'UserSearch' },
      { label: 'Performance', href: '/hcm/performance', icon: 'Award' },
      { label: 'Payroll', href: '/hcm/payroll', icon: 'DollarSign' },
      { label: 'Time & Leave', href: '/hcm/time-leave', icon: 'Clock' },
    ],
  },
  {
    id: 'plm',
    title: 'Product Lifecycle',
    moduleId: 'plm',
    items: [
      { label: 'Products', href: '/plm/products', icon: 'Package' },
      { label: 'BOMs', href: '/plm/boms', icon: 'GitBranch' },
      { label: 'Change Orders', href: '/plm/changes', icon: 'GitPullRequest' },
      { label: 'Documents', href: '/plm/documents', icon: 'FileText' },
      { label: 'Innovation', href: '/plm/innovation', icon: 'Lightbulb' },
    ],
  },
  {
    id: 'scm',
    title: 'Supply Chain',
    moduleId: 'scm',
    items: [
      { label: 'Demand Planning', href: '/planning/demand', icon: 'TrendingUp' },
      { label: 'Supply Planning', href: '/planning/supply', icon: 'Truck' },
      { label: 'Inventory Optimization', href: '/operations/inventory', icon: 'Warehouse' },
      { label: 'S&OP', href: '/planning/sop', icon: 'Handshake' },
      { label: 'Control Tower', href: '/operations/control-tower', icon: 'Radio' },
    ],
  },
  {
    id: 'commerce',
    title: 'Commerce',
    moduleId: 'commerce',
    items: [
      { label: 'Catalog', href: '/commerce/catalog', icon: 'ShoppingBag' },
      { label: 'Orders', href: '/commerce/orders', icon: 'ShoppingCart' },
      { label: 'Customers', href: '/commerce/customers', icon: 'Users' },
      { label: 'Pricing', href: '/commerce/pricing', icon: 'Tag' },
      { label: 'B2B Portal', href: '/commerce/b2b', icon: 'Building' },
    ],
  },
  {
    id: 'ehs',
    title: 'EHS',
    moduleId: 'ehs',
    items: [
      { label: 'Incidents', href: '/ehs/incidents', icon: 'AlertTriangle' },
      { label: 'Inspections', href: '/ehs/inspections', icon: 'ClipboardCheck' },
      { label: 'Training', href: '/ehs/training', icon: 'GraduationCap' },
      { label: 'PPE Management', href: '/ehs/ppe', icon: 'HardHat' },
      { label: 'Hazards', href: '/ehs/hazards', icon: 'Flame' },
    ],
  },
  {
    id: 'fsm',
    title: 'Field Service',
    moduleId: 'fsm',
    items: [
      { label: 'Work Orders', href: '/field-service/work-orders', icon: 'Wrench' },
      { label: 'Technicians', href: '/field-service/technicians', icon: 'HardHat' },
      { label: 'Dispatch', href: '/field-service/dispatch', icon: 'MapPin' },
      { label: 'Assets', href: '/field-service/assets', icon: 'Server' },
      { label: 'Contracts', href: '/field-service/contracts', icon: 'FileSignature' },
    ],
  },
  {
    id: 'manufacturing',
    title: 'Manufacturing',
    moduleId: 'manufacturing',
    items: [
      { label: 'Production Orders', href: '/manufacturing/orders', icon: 'Factory' },
      { label: 'Shop Floor', href: '/manufacturing/shopfloor', icon: 'Cog' },
      { label: 'BOM Management', href: '/manufacturing/bom', icon: 'GitBranch' },
      { label: 'Work Centers', href: '/manufacturing/work-centers', icon: 'Settings' },
      { label: 'MRP', href: '/planning/mrp', icon: 'Calculator' },
    ],
  },
  {
    id: 'quality',
    title: 'Quality',
    moduleId: 'quality',
    items: [
      { label: 'Inspections', href: '/quality/inspections', icon: 'CheckCircle' },
      { label: 'Non-Conformances', href: '/quality/ncr', icon: 'XCircle' },
      { label: 'CAPA', href: '/quality/capa', icon: 'Shield' },
      { label: 'Specifications', href: '/quality/specifications', icon: 'FileCheck' },
    ],
  },
  {
    id: 'warehouse',
    title: 'Warehouse',
    moduleId: 'warehouse',
    items: [
      { label: 'Inventory', href: '/warehouse/inventory', icon: 'Package' },
      { label: 'Receiving', href: '/warehouse/receiving', icon: 'PackagePlus' },
      { label: 'Picking', href: '/warehouse/picking', icon: 'PackageSearch' },
      { label: 'Cycle Counts', href: '/warehouse/cycle-counts', icon: 'RefreshCw' },
      { label: 'Dock Management', href: '/warehouse/dock', icon: 'Container' },
    ],
  },
  {
    id: 'planning',
    title: 'DaybooksIQ Planning',
    moduleId: 'planning',
    items: [
      { label: 'Models', href: '/planning/models', icon: 'Boxes' },
      { label: 'Scenarios', href: '/planning/scenarios', icon: 'GitCompare' },
      { label: 'Forecasting', href: '/planning/forecasting', icon: 'TrendingUp' },
      { label: 'Dashboards', href: '/planning/dashboards', icon: 'BarChart3' },
    ],
  },
  {
    id: 'compliance',
    title: 'Audit & Compliance',
    moduleId: 'compliance',
    items: [
      { label: 'Audit Trail', href: '/audit/trail', icon: 'ScrollText' },
      { label: 'Compliance', href: '/compliance/frameworks', icon: 'ShieldCheck' },
      { label: 'GRC', href: '/grc/dashboard', icon: 'Scale' },
      { label: 'Risk Management', href: '/grc/risks', icon: 'AlertTriangle' },
    ],
  },
  {
    id: 'projects',
    title: 'Projects',
    moduleId: 'projects',
    items: [
      { label: 'All Projects', href: '/projects', icon: 'FolderKanban' },
      { label: 'Tasks', href: '/projects/tasks', icon: 'ListTodo' },
      { label: 'Gantt', href: '/projects/gantt', icon: 'GanttChart' },
    ],
  },
  {
    id: 'documents',
    title: 'Documents',
    moduleId: 'documents',
    items: [
      { label: 'All Documents', href: '/documents', icon: 'Files' },
      { label: 'Templates', href: '/documents/templates', icon: 'FileTemplate' },
    ],
  },
  {
    id: 'forge',
    title: 'Forge',
    moduleId: 'forge',
    items: [
      { label: 'Apps', href: '/forge/apps', icon: 'AppWindow' },
      { label: 'Workflows', href: '/forge/workflows', icon: 'Workflow' },
      { label: 'Integrations', href: '/forge/integrations', icon: 'Plug' },
      { label: 'Reports', href: '/forge/reports', icon: 'FileBarChart' },
    ],
  },

  // ===== ALWAYS VISIBLE (Settings — bottom of sidebar) =====
  {
    id: 'settings',
    title: 'Settings',
    items: [
      { label: 'Profile', href: '/settings/profile', icon: 'UserCircle' },
      { label: 'Organization', href: '/settings/organization', icon: 'Building', requiredRole: 'TENANT_ADMIN' },
      { label: 'Modules', href: '/settings/modules', icon: 'Puzzle', requiredRole: 'TENANT_ADMIN' },
      { label: 'Billing', href: '/settings/billing', icon: 'CreditCard', requiredRole: 'TENANT_ADMIN' },
    ],
  },
];
```

### 2. `apps/web/lib/navigation.ts` — Update `getNavigationForOrganization()`

Modify the filtering function so that instead of reading `enabledModules` from the Zustand localStorage store, it accepts a `activeModules: string[]` parameter that comes from the server entitlements API.

The function signature should change from:
```typescript
export function getNavigationForOrganization(systemRole: string, orgSettings: OrgSettings): NavSection[]
```
to:
```typescript
export function getNavigationForOrganization(
  systemRole: string, 
  activeModules: string[],  // from server entitlements
  industry?: string         // optional industry filter
): NavSection[]
```

The module filtering logic should check: if a section has `moduleId`, only include it if `activeModules.includes(section.moduleId)`.

### 3. `apps/web/app/(dashboard)/layout.tsx` — Fetch entitlements from server

Modify the layout to:
- Import and use `useActiveModules()` from `@/hooks/use-entitlements` to fetch the tenant's activated modules from the server (`/api/licensing/tenant/modules`)
- Pass the server-fetched modules to `getNavigationForOrganization()` instead of reading from localStorage
- Show a loading skeleton while entitlements are being fetched
- Remove the dependency on `useOrganizationSettings()` for module filtering (keep it only for non-module settings like theme, locale, etc.)

```typescript
// In the layout component:
const { data: activeModules, isLoading: modulesLoading } = useActiveModules();
const modulesSlugs = activeModules?.map(m => m.moduleSlug) ?? ['core']; // fallback to core only

const filteredNavSections = useMemo(() => {
  return getNavigationForOrganization(systemRole, modulesSlugs, industry);
}, [systemRole, modulesSlugs, industry]);
```

### 4. `apps/web/components/module-gate.tsx` — CREATE NEW FILE

Create a reusable `ModuleGate` component:

```typescript
'use client';
import { useHasModule } from '@/hooks/use-entitlements';
import { ModuleUpsellPage } from './module-upsell-page';

interface ModuleGateProps {
  module: string;
  children: React.ReactNode;
  fallback?: React.ReactNode;
}

export function ModuleGate({ module, children, fallback }: ModuleGateProps) {
  const hasModule = useHasModule(module);
  
  if (hasModule === undefined) return <ModuleLoadingSkeleton />;
  if (!hasModule) return fallback ?? <ModuleUpsellPage module={module} />;
  return <>{children}</>;
}
```

### 5. `apps/web/components/module-upsell-page.tsx` — CREATE NEW FILE

Create a beautiful upsell page shown when a user navigates to a module they haven't activated:

The page should show:
- Module name and description
- Key features of the module
- A "Start Free Trial" button (calls the activate module mutation)
- A "View Pricing" link to /settings/billing
- Contact sales CTA for enterprise

**VALIDATION:**
- A tenant with only CRM and Finance active should see: Home, CRM, Finance, Settings in sidebar
- A tenant with all modules should see all sections
- Navigating to /plm when PLM isn't active should show the upsell page, not a blank page or error
```

---

## SPRINT 4: Add Module Gate Layouts to All Frontend Modules

### Goal
Wrap every module's frontend route group with a `ModuleGate` component so navigating to an inactive module shows an upsell page instead of broken/empty content.

### Context
- Sprint 3 created `apps/web/components/module-gate.tsx` and `apps/web/components/module-upsell-page.tsx`
- The `(dashboard)` directory has ~54 module subdirectories, most with their own `page.tsx` files
- Currently, all module pages render unconditionally — no entitlement checks

### Prompt

```
Sprint 3 created `ModuleGate` and `ModuleUpsellPage` components. Now I need to wrap every module's route group with a `ModuleGate` layout so inactive modules show an upsell page.

**WHAT TO DO:**

For each module listed below, create or modify a `layout.tsx` file in the module's route directory that wraps children with `<ModuleGate>`:

```typescript
// Example: apps/web/app/(dashboard)/crm/layout.tsx
import { ModuleGate } from '@/components/module-gate';

export default function CRMLayout({ children }: { children: React.ReactNode }) {
  return <ModuleGate module="crm">{children}</ModuleGate>;
}
```

**FILES TO CREATE OR MODIFY** (one layout.tsx per module):

| # | Directory | Module Slug | File to Create/Modify |
|---|---|---|---|
| 1 | `apps/web/app/(dashboard)/crm/` | crm | `layout.tsx` |
| 2 | `apps/web/app/(dashboard)/finance/` | finance | `layout.tsx` |
| 3 | `apps/web/app/(dashboard)/treasury/` | treasury | `layout.tsx` |
| 4 | `apps/web/app/(dashboard)/hcm/` | hcm | `layout.tsx` |
| 5 | `apps/web/app/(dashboard)/hrm/` | hcm | `layout.tsx` (same module as hcm) |
| 6 | `apps/web/app/(dashboard)/plm/` | plm | `layout.tsx` |
| 7 | `apps/web/app/(dashboard)/commerce/` | commerce | `layout.tsx` |
| 8 | `apps/web/app/(dashboard)/ehs/` | ehs | `layout.tsx` |
| 9 | `apps/web/app/(dashboard)/manufacturing/` | manufacturing | `layout.tsx` |
| 10 | `apps/web/app/(dashboard)/production/` | manufacturing | `layout.tsx` (same module) |
| 11 | `apps/web/app/(dashboard)/quality/` | quality | `layout.tsx` |
| 12 | `apps/web/app/(dashboard)/warehouse/` | warehouse | `layout.tsx` |
| 13 | `apps/web/app/(dashboard)/inventory/` | warehouse | `layout.tsx` (same module) |
| 14 | `apps/web/app/(dashboard)/planning/` | planning | `layout.tsx` |
| 15 | `apps/web/app/(dashboard)/operations/` | scm | `layout.tsx` |
| 16 | `apps/web/app/(dashboard)/audit/` | compliance | `layout.tsx` |
| 17 | `apps/web/app/(dashboard)/compliance/` | compliance | `layout.tsx` (same module) |
| 18 | `apps/web/app/(dashboard)/grc/` | compliance | `layout.tsx` (same module) |
| 19 | `apps/web/app/(dashboard)/projects/` | projects | `layout.tsx` |
| 20 | `apps/web/app/(dashboard)/documents/` | documents | `layout.tsx` |
| 21 | `apps/web/app/(dashboard)/forge/` | forge | `layout.tsx` |
| 22 | `apps/web/app/(dashboard)/sales/` | crm | `layout.tsx` (sales is part of CRM) |
| 23 | `apps/web/app/(dashboard)/procurement/` | scm | `layout.tsx` |
| 24 | `apps/web/app/(dashboard)/maintenance/` | fsm | `layout.tsx` |
| 25 | `apps/web/app/(dashboard)/traceability/` | quality | `layout.tsx` |
| 26 | `apps/web/app/(dashboard)/master-data/` | core | (SKIP — master data is core) |
| 27 | `apps/web/app/(dashboard)/data-governance/` | compliance | `layout.tsx` |
| 28 | `apps/web/app/(dashboard)/change-management/` | compliance | `layout.tsx` |
| 29 | `apps/web/app/(dashboard)/real-estate/` | real-estate | `layout.tsx` (if this module exists) |
| 30 | `apps/web/app/(dashboard)/energy/` | ehs | `layout.tsx` (energy is part of EHS) |
| 31 | `apps/web/app/(dashboard)/learning/` | hcm | `layout.tsx` (LMS is part of HCM) |

**DO NOT add ModuleGate to these directories** (they are core platform):
- `launchpad/` — dashboard home
- `admin/` — administration
- `super-admin/` — platform admin
- `settings/` — settings
- `profile/` — user profile
- `notifications/` — notifications
- `ai/` — AI assistant
- `intelligence/` — core AI brain
- `collaboration/` — communications
- `comms/` — communications
- `command-center/` — core dashboard
- `configuration/` — system config
- `search/` — global search
- `tenant/` — tenant home
- `employee/` — employee self-service
- `employee-self-service/` — employee portal

**IMPORTANT:** If a `layout.tsx` already exists in a directory, wrap its existing content inside `<ModuleGate>` — don't replace the entire layout. For example:

```typescript
// If existing layout has sidebar or header:
import { ModuleGate } from '@/components/module-gate';

export default function PLMLayout({ children }: { children: React.ReactNode }) {
  return (
    <ModuleGate module="plm">
      {/* existing layout content */}
      {children}
    </ModuleGate>
  );
}
```

**ALSO: Remove the industry-specific section from navigation**

The `/industries/*` routes (food-beverage, pharmaceutical, manufacturing, retail, healthcare) should be REMOVED from `navigationSections` in `apps/web/lib/navigation.ts`. Industries are NOT modules — they are pre-configured module bundles handled during onboarding (Sprint 6). The industry-specific pages can stay on disk but should not appear in the sidebar.

**VALIDATION:**
- Navigate to `/plm/products` when PLM is not in the tenant's active modules → should show ModuleUpsellPage
- Navigate to `/crm/accounts` when CRM IS active → should render normally
- Navigate to `/launchpad` → should always render (core platform)
- Navigate to `/settings/modules` → should always render (core platform)
```

---

## SPRINT 5: Unify Tenancy Model & Clean Up Dead Code

### Goal
Standardize the data model so everything hangs off `Tenant` (not `Organization`), remove duplicate model groups, and delete orphaned route files.

### Context
- `Organization` (schema lines 14-90) has ~52 relations and acts as root for Treasury, Planning, PLM, SCM models
- `Tenant` (schema lines 1356-1420) has ~40 relations and acts as root for Forge, Compliance, Licensing models
- There is NO FK between `Organization` and `Tenant` — they are completely disconnected
- Many models use a bare `tenantId String` with no FK constraint
- Duplicate model groups exist: `HcmJobRequisition` vs `JobRequisition`, `HcmPerformanceReview` vs `PerformanceReview`, etc.
- 19 route files exist on disk but are never imported in `backend/src/app.ts`

### Prompt

```
The data architecture has two disconnected god objects (Organization and Tenant) that need to be unified. This is a large migration that should be done carefully.

**PHASE A: Add Tenant-Organization link**

FILE TO MODIFY: `backend/prisma/schema.prisma`

1. Add a `tenantId` field to the `Organization` model linking it to `Tenant`:
```prisma
model Organization {
  // ... existing fields ...
  tenantId   String?  @unique
  tenant     Tenant?  @relation(fields: [tenantId], references: [id])
}
```

2. Add the reverse relation to `Tenant`:
```prisma
model Tenant {
  // ... existing fields ...
  organization Organization?
}
```

This creates a 1:1 bridge between the two models WITHOUT breaking any existing code. Future sprints can progressively move relations from Organization to Tenant.

**PHASE B: Delete orphaned route files**

DELETE these 19 files from `backend/src/routes/` (they are never imported or mounted — confirmed dead code):

1. `backend/src/routes/field-service.routes.ts` (superseded by field-service-prisma.routes.ts)
2. `backend/src/routes/field-service-enhancements.routes.ts`
3. `backend/src/routes/finance.routes.ts` (superseded by finance-prisma.routes.ts)
4. `backend/src/routes/master-data.routes.ts` (superseded by master-data-prisma.routes.ts)
5. `backend/src/routes/print.routes.ts` (superseded by print-api.routes.ts)
6. `backend/src/routes/forge-builder.routes.ts`
7. `backend/src/routes/forge-deployments.ts`
8. `backend/src/routes/forge-reports.routes.ts`
9. `backend/src/routes/grc-enhancements.routes.ts`
10. `backend/src/routes/launchpad.routes.ts`
11. `backend/src/routes/logistics.routes.ts`
12. `backend/src/routes/mfg-quality.routes.ts`
13. `backend/src/routes/record.routes.ts`
14. `backend/src/routes/sales-orders.routes.ts`
15. `backend/src/routes/search.routes.ts`
16. `backend/src/routes/billing.routes.ts`
17. `backend/src/routes/budget.routes.ts`
18. `backend/src/routes/auth/saml.routes.ts`
19. `backend/src/routes/webhooks/email.routes.ts`

**PHASE C: Mark duplicate models for deprecation**

Add deprecation comments to the OLDER duplicate model groups. DO NOT delete them yet (that's a future migration), just mark them clearly:

In `backend/prisma/schema.prisma`, find these duplicate models and add a comment above each:

```prisma
/// @deprecated Use HcmJobRequisition instead. Remove after migration Sprint 8.
model JobRequisition {
```

```prisma
/// @deprecated Use HcmPerformanceReview instead. Remove after migration Sprint 8.
model PerformanceReview {
```

```prisma
/// @deprecated Use HcmPerformanceReviewCycle instead. Remove after migration Sprint 8.
model PerformanceReviewCycle {
```

```prisma  
/// @deprecated Use HcmGoal instead. Remove after migration Sprint 8.
model PerformanceGoal {
```

```prisma
/// @deprecated Use HcmSuccessionPlan instead. Remove after migration Sprint 8.
model SuccessionPlan {
```

```prisma
/// @deprecated Use HcmTalentPool instead. Remove after migration Sprint 8.
model TalentPool {
```

```prisma
/// @deprecated Use HcmCompensationPlanningCycle instead. Remove after migration Sprint 8.
model CompensationCycle {
```

Search for these model names in schema.prisma and add the deprecation comments. There may be more duplicates — if you find any model that duplicates an Hcm* prefixed model, mark it deprecated.

**PHASE D: Remove unused middleware files**

DELETE these middleware files that are never imported in app.ts:

1. `backend/src/middleware/audit.middleware.ts` (if not imported anywhere)
2. `backend/src/middleware/auditLogger.ts` (if not imported anywhere)
3. `backend/src/middleware/csrfProtection.ts` (if not imported anywhere)
4. `backend/src/middleware/rateLimiter.ts` (if duplicate of rateLimit.ts)
5. `backend/src/middleware/agentRBAC.ts` (if not imported anywhere)
6. `backend/src/middleware/aiTimeout.ts` (if not imported anywhere)

IMPORTANT: Before deleting any middleware file, grep the ENTIRE codebase for its exports. Only delete if it's truly unused. If it's imported anywhere other than app.ts, keep it.

**PHASE E: Delete empty stub agent services**

DELETE these agent service directories — they contain no meaningful code (no main.py, no routes, no logic):

First, verify each one is truly empty by checking if it has a main.py or app/ directory with actual Python code. Only delete if it's a stub with no real implementation.

Candidates to check and potentially delete:
1. `services/audit-agent/`
2. `services/billing-agent/`
3. `services/documents-agent/`
4. `services/energy-agent/`
5. `services/grc-agent/`
6. `services/industry-agents/`
7. `services/master-data-agent/`
8. `services/mes-agent/`
9. `services/real-estate-agent/`
10. `services/warehouse-agent/`

**VALIDATION:**
- `npx prisma validate` should pass after schema changes
- `npx prisma generate` should succeed
- `pnpm build` in backend should succeed (no broken imports from deleted files)
- No grep results for imports of deleted route files
```

---

## SPRINT 6: Onboarding Flow with Industry Templates & Module Selection

### Goal
Create the onboarding experience where new tenants pick an industry template (which pre-selects modules) and then customize their module selection before starting their trial.

### Context
- Sprint 1 seeded the module catalog (18 modules, 4 editions)
- Sprint 2 wired backend entitlement enforcement
- Sprint 3 rebuilt the navigation to be module-aware
- Sprint 4 added ModuleGate layouts to all module routes
- The onboarding page exists at `apps/web/app/onboarding/` but doesn't include module selection
- `backend/src/routes/licensing.routes.ts` already has `POST /tenant/modules/activate` and `POST /tenant/modules/deactivate`

### Prompt

```
I need to create the onboarding flow where new clients pick an industry template (which pre-selects recommended modules) and then customize their module selection.

**FILES TO CREATE:**

### 1. `apps/web/lib/industry-templates.ts` — Industry template definitions

```typescript
export interface IndustryTemplate {
  id: string;
  name: string;
  description: string;
  icon: string; // Lucide icon name
  recommendedModules: string[]; // module slugs from Sprint 1
  optionalModules: string[]; // suggested but not pre-selected
  presets: Record<string, any>; // industry-specific default settings
}

export const industryTemplates: IndustryTemplate[] = [
  {
    id: 'manufacturing',
    name: 'Manufacturing',
    description: 'Discrete & process manufacturing with shop floor, BOM, quality, and supply chain',
    icon: 'Factory',
    recommendedModules: ['crm', 'finance', 'scm', 'plm', 'manufacturing', 'quality', 'warehouse'],
    optionalModules: ['hcm', 'ehs', 'planning', 'compliance', 'fsm'],
    presets: { defaultCurrency: 'USD', fiscalYearStart: 'january' },
  },
  {
    id: 'pharmaceutical',
    name: 'Pharmaceutical',
    description: 'GMP compliance, batch tracing, cold-chain, clinical supply, and validation',
    icon: 'Pill',
    recommendedModules: ['crm', 'finance', 'scm', 'plm', 'manufacturing', 'quality', 'compliance', 'ehs', 'warehouse'],
    optionalModules: ['hcm', 'planning', 'documents', 'fsm'],
    presets: { complianceFramework: 'gmp', requireElectronicSignatures: true },
  },
  {
    id: 'retail',
    name: 'Retail & E-Commerce',
    description: 'Omnichannel commerce, POS, inventory, pricing, and customer management',
    icon: 'Store',
    recommendedModules: ['crm', 'finance', 'commerce', 'warehouse', 'scm'],
    optionalModules: ['hcm', 'planning', 'documents', 'fsm'],
    presets: { defaultCurrency: 'USD', multiChannel: true },
  },
  {
    id: 'professional-services',
    name: 'Professional Services',
    description: 'Project management, time tracking, resource planning, and billing',
    icon: 'Briefcase',
    recommendedModules: ['crm', 'finance', 'hcm', 'projects', 'documents'],
    optionalModules: ['planning', 'compliance'],
    presets: { billingModel: 'time-and-materials' },
  },
  {
    id: 'healthcare',
    name: 'Healthcare',
    description: 'Patient management, compliance, credentialing, and supply chain for providers',
    icon: 'Heart',
    recommendedModules: ['hcm', 'compliance', 'ehs', 'documents', 'finance'],
    optionalModules: ['crm', 'scm', 'warehouse', 'quality'],
    presets: { complianceFramework: 'hipaa' },
  },
  {
    id: 'food-beverage',
    name: 'Food & Beverage',
    description: 'Recipe management, batch tracing, shelf-life tracking, and food safety',
    icon: 'UtensilsCrossed',
    recommendedModules: ['crm', 'finance', 'scm', 'manufacturing', 'quality', 'warehouse', 'ehs'],
    optionalModules: ['hcm', 'planning', 'compliance', 'commerce'],
    presets: { complianceFramework: 'haccp', requireLotTracking: true },
  },
  {
    id: 'construction',
    name: 'Construction & Real Estate',
    description: 'Project management, field service, procurement, and asset management',
    icon: 'HardHat',
    recommendedModules: ['crm', 'finance', 'projects', 'fsm', 'documents'],
    optionalModules: ['hcm', 'scm', 'warehouse', 'ehs', 'compliance'],
    presets: {},
  },
  {
    id: 'custom',
    name: 'Custom Setup',
    description: 'Start from scratch and pick exactly the modules you need',
    icon: 'Puzzle',
    recommendedModules: ['crm', 'finance'], // minimal default
    optionalModules: ['hcm', 'scm', 'plm', 'commerce', 'ehs', 'fsm', 'manufacturing', 'quality', 'warehouse', 'planning', 'compliance', 'projects', 'documents', 'treasury', 'forge'],
    presets: {},
  },
];
```

### 2. `apps/web/app/onboarding/page.tsx` — MODIFY existing onboarding page

Add a multi-step onboarding wizard with these steps:

**Step 1: Company Info** (likely already exists — keep it)
- Company name, size, country

**Step 2: Industry Selection** (NEW)
- Grid of industry template cards (from `industryTemplates`)
- Each card shows: icon, name, description, module count badge
- Clicking a card pre-selects its `recommendedModules`

**Step 3: Module Selection** (NEW)
- Show ALL 18 modules as toggleable cards in a grid
- Pre-selected modules (from industry template) are checked and highlighted
- Each card shows: module name, description, "Included in trial" badge
- User can add/remove modules freely
- Show a counter: "X modules selected — all included in your 30-day free trial"
- The `core` module is always selected and cannot be deselected (greyed out toggle)

**Step 4: Confirmation** (NEW)
- Summary of selected modules
- "Start Free Trial" button
- Calls the backend to:
  1. Create the Tenant
  2. Create TenantSubscription (trial status)
  3. Activate selected TenantModules (all with isTrial: true)
  4. Generate TenantEntitlements

### 3. `backend/src/routes/onboarding.routes.ts` — MODIFY

Add a `POST /api/onboarding/complete` endpoint that:
1. Creates the Tenant record
2. Creates a TenantSubscription with `status: 'trialing'`
3. Loops through `selectedModules` and creates TenantModule records with `isTrial: true`
4. Generates TenantEntitlement records for each module's features
5. Creates TenantAIAgent records for each module's agent
6. Links the Organization to the Tenant (via the tenantId FK added in Sprint 5)
7. Returns the tenant ID and redirect URL

### 4. `apps/web/app/onboarding/components/industry-selector.tsx` — CREATE
The industry card grid component.

### 5. `apps/web/app/onboarding/components/module-selector.tsx` — CREATE
The module toggle grid component with descriptions and trial badges.

**VALIDATION:**
- New user signs up → sees onboarding wizard
- Picks "Manufacturing" industry → 7 modules pre-selected
- Removes "PLM", adds "HCM" → 7 modules selected (different mix)
- Clicks "Start Free Trial" → tenant created with 7 active modules
- Redirected to dashboard → sidebar shows only those 7 module sections + core
- Navigating to a module NOT in their selection shows the upsell page
```

---

## Summary: Sprint Execution Order

| Sprint | Name | Key Deliverables | Depends On |
|---|---|---|---|
| **1** | Seed Module Registry | 4 editions, 18 modules, demo tenant setup | — |
| **2** | Wire Backend Entitlements | `requireModule()` on all ~60 module route mounts | Sprint 1 |
| **3** | Rebuild Frontend Navigation | Module-aware sidebar, `ModuleGate` component, server-fetched entitlements | Sprint 1 |
| **4** | Add Module Gate Layouts | 31 `layout.tsx` files wrapping module routes | Sprint 3 |
| **5** | Unify Tenancy & Clean Up | Org→Tenant link, delete 19 orphaned routes, mark duplicates, delete stubs | Sprint 1 |
| **6** | Onboarding with Industry Templates | 8 industry templates, module selector wizard, trial activation | Sprints 1-5 |

### After All 6 Sprints

The platform will behave as originally intended:
1. **New client signs up** → picks industry → selects modules → starts trial
2. **Sidebar shows only their modules** — not everything
3. **API endpoints are gated** — 403 if module not active
4. **Frontend pages show upsell** — when navigating to inactive module
5. **AI agents are scoped** — only active agents respond
6. **Billing is per-module** — clear pricing at every tier
7. **Core platform (AI Brain, Auth, Notifications, Search) is always available**
