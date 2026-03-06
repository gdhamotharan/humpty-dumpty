# Daybooks Enterprise UI/UX Refactoring Audit Report

**Generated:** January 2026
**Platform:** apps/web/ (Next.js 14, React 18, TypeScript, shadcn/ui, Tailwind CSS)
**Total Pages Audited:** 273 page.tsx files across 6 route groups

---

## Executive Summary

### Overall Assessment: **B+ (Good Foundation, Needs Polish)**

The Daybooks platform has a strong foundation with many enterprise patterns already in place, but requires focused improvements to meet Fortune 500 standards. Key strengths include existing enterprise components (`PageHeader`, `StatsCard`, display utilities) and React Query integration for data fetching. However, significant portions of the codebase still use hardcoded mock data and lack consistent UI patterns.

### Key Findings

| Category | Status | Priority |
|----------|--------|----------|
| Enterprise Components | Exists (PageHeader, StatsCard, StatusBadge) | N/A |
| Display Utilities | Comprehensive (display-utils.ts) | N/A |
| Hardcoded Mock Data | **50+ pages with mock data** | Critical |
| Loading States | ~53 pages with proper loading | Medium |
| Empty States | ~16 pages with proper empty states | Medium |
| Breadcrumbs | ~30 pages with breadcrumbs | Medium |
| Accessibility (ARIA) | ~9 pages with ARIA labels | High |
| Dark Mode Support | ~45 pages with dark: classes | Low |
| Focus Indicators | ~115 occurrences (needs improvement) | Medium |

---

## Part 1: Critical Issues (Must Fix)

### 1.1 Hardcoded Mock Data

**Severity: Critical** - Enterprise buyers immediately notice fake data

#### Portal Module (6 files)
```
apps/web/app/(portal)/portal-settings/page.tsx:38-41
  - Hardcoded users: "John Smith", "Sarah Johnson", "Mike Chen", "Emily Davis"
  - Hardcoded emails: john@acmedist.com, sarah@acmedist.com, etc.
  - Company name: "Acme Distribution Inc."

apps/web/app/(portal)/support/page.tsx:54-190
  - Hardcoded ticket assignees and senders
  - Fixed timestamps and status

apps/web/app/(portal)/layout.tsx:39
  - Hardcoded company: "Acme Distribution Inc."
```

#### Commerce Module (2 files)
```
apps/web/app/(dashboard)/commerce/orders/page.tsx:21-77
  - Hardcoded orders array with fake customers
  - Static dates: "2024-01-15 14:32"
  - Sample emails: john@example.com, sarah@company.com

apps/web/app/(dashboard)/commerce/products/page.tsx
  - Product catalog with mock items
```

#### Admin Module (3 files)
```
apps/web/app/(dashboard)/admin/settings/page.tsx:87,122-124
  - Organization name: "Acme Foods Co"
  - Users: "John Doe", "Sarah Chen", "Mike Johnson"
  - Emails: john@acmefoods.com, etc.

apps/web/app/(dashboard)/admin/learning/page.tsx:48-49
  - Hardcoded learners: "John Smith", "Emily Chen"
```

#### HRM Module (4 files)
```
apps/web/app/(dashboard)/hrm/employees/[id]/page.tsx:29-43
  - Sample employee: "Sarah Johnson"
  - Manager: "John Johnson"

apps/web/app/(dashboard)/hrm/employees/page.tsx:26-27,54,116,126
  - Employee list with hardcoded names
  - Manager references

apps/web/app/(dashboard)/ehs/page.tsx:85-87
  - Training records: "John Smith", "Sarah Johnson", "Mike Brown"
```

#### Finance & Compliance (6 files)
```
apps/web/app/(dashboard)/finance/revenue-recognition/contracts/[id]/page.tsx:58-131
  - Customer: "Acme Corporation"
  - Audit trail: "John Doe", "Jane Smith"

apps/web/app/(dashboard)/finance/revenue-recognition/contracts/page.tsx:48
  - Customer: "Acme Corporation"

apps/web/app/(dashboard)/compliance/audit-log/page.tsx:68-119
  - Users: "John Smith", "Jane Doe", "Mike Johnson"

apps/web/app/(dashboard)/compliance/audits/page.tsx:62-125
  - Auditors: "Sarah Chen", "David Kim", "Emily Rodriguez", etc.

apps/web/app/(dashboard)/compliance/page.tsx:43-46
  - Activity feed with hardcoded users
```

#### Master Data Module (3 files)
```
apps/web/app/(dashboard)/master-data/page.tsx:163,199,271-272
  - Companies: "Acme Fresh Foods", "Acme Foods Ltd"
  - External references: "Salesforce - ACME-23"

apps/web/app/(dashboard)/master-data/products/page.tsx:117,181,216
  - Updated by: "Sarah Chen", "Emily Johnson", "David Lee"

apps/web/app/(dashboard)/master-data/customers/page.tsx:84-257
  - Customer: "Acme Fresh Foods"
  - Contact: "Sarah Johnson"
```

#### Other Modules (10+ files)
```
apps/web/app/(dashboard)/sales/orders/page.tsx:257,1688
apps/web/app/(dashboard)/forge/workflows/[id]/page.tsx:143,150
apps/web/app/(platform)/crm/activities/page.tsx:47
apps/web/app/(platform)/crm/opportunities/page.tsx:33
apps/web/app/(platform)/operations/field-service/*.tsx (multiple)
apps/web/app/super-admin/components/*.tsx (4 files)
```

### 1.2 Minimal/Stub Pages

**Severity: High** - Incomplete features break user trust

```
MINIMAL PAGES (< 50 lines):
apps/web/app/(dashboard)/master-data/approvals/page.tsx (11 lines) - Just imports a component
apps/web/app/offline/page.tsx (28 lines) - Minimal offline state
apps/web/app/(auth)/reset-password/page.tsx (30 lines) - Basic form only

PAGES MISSING DATA FETCHING:
apps/web/app/(dashboard)/employee-self-service/org-chart/page.tsx (45 lines)
apps/web/app/(platform)/crm/pipeline/page.tsx (53 lines)
apps/web/app/(dashboard)/ai/production-intelligence/page.tsx (55 lines)
apps/web/app/(dashboard)/ai/workflow-automation/page.tsx (55 lines)
apps/web/app/(platform)/crm/opportunities/page.tsx (56 lines)
apps/web/app/(platform)/crm/activities/page.tsx (65 lines)
apps/web/app/(dashboard)/admin/roles/page.tsx (66 lines)
apps/web/app/(dashboard)/admin/users/page.tsx (67 lines)
```

---

## Part 2: High Priority Issues

### 2.1 Missing Loading States

**Severity: High** - Users need feedback during data fetching

Pages using data but missing loading skeletons:
```
apps/web/app/(dashboard)/commerce/orders/page.tsx
  - No loading state for orders list
  - No skeleton while filtering

apps/web/app/(dashboard)/admin/settings/page.tsx
  - No loading state for settings data
  - Form data appears instantly (no API)

apps/web/app/(portal)/support/page.tsx
  - Tickets load without skeleton

apps/web/app/(platform)/crm/*.tsx
  - CRM modules lack loading states
```

### 2.2 Missing Empty States

**Severity: High** - Empty data should have helpful messaging

Pages without empty state handling:
```
apps/web/app/(dashboard)/commerce/orders/page.tsx
  - No empty state when no orders match filter

apps/web/app/(dashboard)/compliance/audits/page.tsx
  - No "No audits scheduled" state

apps/web/app/(portal)/invoices/page.tsx
  - Missing "No invoices" empty state
```

### 2.3 Missing Breadcrumbs

**Severity: Medium** - Navigation hierarchy aids wayfinding

Only ~30 of 273 pages have breadcrumbs. Key missing areas:
```
Missing breadcrumbs (sample):
- /admin/settings
- /commerce/orders
- /commerce/products
- /portal/support
- /hrm/attendance
- Most /operations/* subpages
- Most /planning/* pages
```

---

## Part 3: Medium Priority Issues

### 3.1 Accessibility Issues

**9 of 273 pages have ARIA labels** - Needs improvement

#### Missing ARIA Labels
```
Icon-only buttons without aria-label:
apps/web/app/(dashboard)/commerce/orders/page.tsx:211
  <button className="p-2 hover:bg-gray-100 rounded">
    <MoreVertical className="h-4 w-4 text-gray-400" />
  </button>
  // Missing: aria-label="Order actions"

apps/web/app/(dashboard)/documents/page.tsx (multiple locations)
apps/web/app/(dashboard)/admin/settings/page.tsx
```

#### Missing Form Labels
```
apps/web/app/(dashboard)/admin/settings/page.tsx:87
  <input className="..." defaultValue="Acme Foods Co" />
  // Input without associated label or aria-label

apps/web/app/(dashboard)/commerce/orders/page.tsx:131-137
  <input placeholder="Search orders..." />
  // Missing: aria-label="Search orders"
```

### 3.2 Action Buttons Without Handlers

**Severity: Medium** - Buttons should do something

```
apps/web/app/(dashboard)/commerce/orders/page.tsx:113-115
  <button className="flex items-center gap-2 px-4 py-2 border rounded-lg hover:bg-gray-50">
    <Download className="h-4 w-4" />
    Export
  </button>
  // No onClick handler

apps/web/app/(dashboard)/admin/settings/page.tsx:113-115
  <button className="...">Save Changes</button>
  // No form submission or onClick

apps/web/app/(dashboard)/admin/settings/page.tsx:131,144,165-170,188,253,258,281-283,315
  Multiple "Configure", "Edit", "Manage" buttons without handlers
```

### 3.3 Visual Consistency Issues

#### Inconsistent Page Headers
Some pages use PageHeader component, others have custom headers:
```
Uses PageHeader:
- /finance/page.tsx
- /operations/inventory/page.tsx
- /operations/procurement/page.tsx
- /hrm/employees/page.tsx

Custom headers (should migrate):
- /admin/settings/page.tsx
- /commerce/orders/page.tsx
- /admin/users/page.tsx
- /admin/roles/page.tsx
```

#### Hardcoded Colors
```
apps/web/app/(dashboard)/commerce/orders/page.tsx:147
  'bg-primary-600 text-white' - Should use design tokens

apps/web/app/(dashboard)/admin/settings/page.tsx
  Multiple hardcoded bg-blue-600, text-blue-600
```

---

## Part 4: Module-by-Module Status

### Dashboard Modules Status Matrix

| Module | Pages | API Connected | Loading States | Empty States | Breadcrumbs | Status |
|--------|-------|--------------|----------------|--------------|-------------|--------|
| **Finance** | 8 | Yes | Yes | Partial | Yes | Good |
| **Operations** | 20 | Yes | Yes | Partial | Partial | Good |
| **Admin** | 18 | Partial | Partial | No | No | Needs Work |
| **Commerce** | 5 | No (mock) | No | No | No | Critical |
| **HRM** | 7 | Partial | Partial | Partial | Partial | Needs Work |
| **Compliance** | 5 | Partial | No | No | No | Needs Work |
| **Planning** | 8 | Yes | Yes | Partial | Yes | Good |
| **PLM** | 9 | Yes | Yes | Partial | Partial | Good |
| **Treasury** | 8 | Yes | Yes | Partial | Yes | Good |
| **Master Data** | 8 | Partial | Partial | Partial | Partial | Needs Work |
| **Portal** | 4 | No (mock) | No | No | N/A | Critical |
| **Platform CRM** | 4 | No (mock) | No | No | No | Critical |

### Critical Modules Requiring Immediate Attention

1. **Commerce** - All pages use hardcoded data
2. **Portal** - Customer-facing with mock data
3. **Platform CRM** - Mock data throughout
4. **Admin Settings** - Uses inline mock data

---

## Part 5: Existing Enterprise Patterns (Leverage These)

### Available Components to Use

#### 1. PageHeader Component
Location: `apps/web/components/layout/PageHeader.tsx`
```tsx
<PageHeader
  title="Page Title"
  description="Page description"
  breadcrumbs={[
    { label: 'Home', href: '/' },
    { label: 'Module', href: '/module' },
  ]}
  actions={{
    label: 'Create New',
    icon: Plus,
    onClick: () => handleCreate(),
  }}
  showBackButton
  isLoading={isLoading}
/>
```

#### 2. StatsCard Component
Location: `apps/web/components/enterprise/StatsCard.tsx`
```tsx
<StatsCard
  title="Revenue"
  value={metrics.revenue}
  previousValue={metrics.previousRevenue}
  format="currency"
  isLoading={isLoading}
/>
```

#### 3. Display Utilities
Location: `apps/web/lib/display-utils.ts`
```tsx
import {
  safeFormatCurrency,
  safeFormatNumber,
  safeFormatPercentage,
  safeFormatDate,
  safeDisplayValue,
} from '@/lib/display-utils';

// Use instead of direct value display
<span>{safeFormatCurrency(order.total)}</span>
<span>{safeFormatDate(order.createdAt)}</span>
<span>{safeFormatNumber(item.quantity)}</span>
```

#### 4. StatusBadge Component
Location: `apps/web/components/enterprise/StatusBadge.tsx`

---

## Part 6: Recommended Fix Order

### Phase 1: Critical Fixes (Week 1)

1. **Replace mock data in customer-facing pages**
   - Portal module (invoices, orders, support, settings)
   - Commerce orders page

2. **Add loading states to high-traffic pages**
   - Admin users/roles
   - Commerce orders
   - HRM employees

3. **Wire up action buttons**
   - Export functionality
   - Save/Edit handlers
   - Delete confirmations

### Phase 2: High Priority (Week 2)

1. **Migrate to PageHeader component**
   - Admin settings
   - Commerce orders
   - Portal pages

2. **Add empty states**
   - All list/table views
   - Search results
   - Filtered views

3. **Implement breadcrumbs**
   - All detail pages (/[id]/)
   - All edit pages
   - Nested routes

### Phase 3: Medium Priority (Week 3-4)

1. **Accessibility improvements**
   - Add ARIA labels to icon buttons
   - Ensure form inputs have labels
   - Add skip links

2. **Visual consistency**
   - Remove hardcoded colors
   - Use design tokens
   - Standardize spacing

3. **Dark mode support**
   - Add dark: variants
   - Test contrast ratios

---

## Part 7: Implementation Templates

### Template 1: Converting Mock Data Page to API-Connected

```tsx
// BEFORE (mock data)
const orders = [
  { id: 'ORD-001', customer: 'John Smith', ... },
];

// AFTER (API connected)
import { useOrders, useCreateOrder } from '@/hooks/use-commerce';
import { PageHeader } from '@/components/layout';
import { Skeleton } from '@/components/ui/skeleton';

export default function OrdersPage() {
  const { data: orders, isLoading, error, refetch } = useOrders();

  if (error) {
    return <ErrorState error={error} onRetry={refetch} />;
  }

  return (
    <>
      <PageHeader
        title="Orders"
        description="Manage and track customer orders"
        breadcrumbs={[
          { label: 'Commerce', href: '/commerce' },
          { label: 'Orders', href: '/commerce/orders' },
        ]}
        actions={{ label: 'Create Order', href: '/commerce/orders/new' }}
      />

      {isLoading ? (
        <TableSkeleton rows={5} columns={6} />
      ) : orders?.length === 0 ? (
        <EmptyState
          title="No orders yet"
          description="Create your first order to get started"
          action={{ label: 'Create Order', href: '/commerce/orders/new' }}
        />
      ) : (
        <OrdersTable orders={orders} />
      )}
    </>
  );
}
```

### Template 2: Adding Proper Empty State

```tsx
import { PackageOpen } from 'lucide-react';

function EmptyState({
  icon: Icon = PackageOpen,
  title,
  description,
  action
}) {
  return (
    <div className="flex flex-col items-center justify-center py-12 text-center">
      <div className="rounded-full bg-muted p-3 mb-4">
        <Icon className="h-6 w-6 text-muted-foreground" />
      </div>
      <h3 className="font-medium">{title}</h3>
      <p className="text-sm text-muted-foreground mt-1 max-w-sm">
        {description}
      </p>
      {action && (
        <Button className="mt-4" asChild>
          <Link href={action.href}>{action.label}</Link>
        </Button>
      )}
    </div>
  );
}
```

### Template 3: Adding Accessibility to Icon Buttons

```tsx
// BEFORE
<button className="p-2 hover:bg-gray-100 rounded">
  <MoreVertical className="h-4 w-4" />
</button>

// AFTER
<button
  className="p-2 hover:bg-gray-100 rounded"
  aria-label="More actions"
>
  <MoreVertical className="h-4 w-4" aria-hidden="true" />
</button>

// Or with tooltip
<Tooltip>
  <TooltipTrigger asChild>
    <button
      className="p-2 hover:bg-gray-100 rounded"
      aria-label="More actions"
    >
      <MoreVertical className="h-4 w-4" aria-hidden="true" />
    </button>
  </TooltipTrigger>
  <TooltipContent>More actions</TooltipContent>
</Tooltip>
```

---

## Part 8: Verification Checklist

Use this checklist for each module after refactoring:

```markdown
## Module: [NAME]

### Data Integrity
- [ ] All data fetched from API (no hardcoded arrays)
- [ ] Numbers use safeFormatNumber/safeFormatCurrency
- [ ] Dates use safeFormatDate
- [ ] Empty values display "—" not blank/undefined

### Loading & Error States
- [ ] Loading skeleton on initial fetch
- [ ] Error state with retry option
- [ ] Empty state with helpful CTA
- [ ] Button loading states for async actions

### Navigation
- [ ] PageHeader component used
- [ ] Breadcrumbs on detail/edit pages
- [ ] Back button works correctly
- [ ] Links resolve to valid routes

### Accessibility
- [ ] Icon-only buttons have aria-label
- [ ] Form inputs have labels
- [ ] Focus indicators visible
- [ ] Keyboard navigation works

### Visual Polish
- [ ] No placeholder text visible
- [ ] No hardcoded names/emails
- [ ] Consistent spacing (design tokens)
- [ ] Responsive on 1024px+
```

---

## Appendix A: File Reference

### Files with Hardcoded Data (Priority Fix List)

```
CRITICAL (Customer-Facing):
1. apps/web/app/(portal)/portal-settings/page.tsx
2. apps/web/app/(portal)/support/page.tsx
3. apps/web/app/(portal)/layout.tsx
4. apps/web/app/(dashboard)/commerce/orders/page.tsx

HIGH (Frequently Used):
5. apps/web/app/(dashboard)/admin/settings/page.tsx
6. apps/web/app/(dashboard)/admin/learning/page.tsx
7. apps/web/app/(dashboard)/compliance/audit-log/page.tsx
8. apps/web/app/(dashboard)/compliance/audits/page.tsx
9. apps/web/app/(dashboard)/compliance/page.tsx

MEDIUM (Internal):
10. apps/web/app/(dashboard)/hrm/employees/page.tsx
11. apps/web/app/(dashboard)/hrm/employees/[id]/page.tsx
12. apps/web/app/(dashboard)/ehs/page.tsx
13. apps/web/app/(dashboard)/master-data/page.tsx
14. apps/web/app/(dashboard)/master-data/products/page.tsx
15. apps/web/app/(dashboard)/master-data/customers/page.tsx
16. apps/web/app/(dashboard)/finance/revenue-recognition/contracts/[id]/page.tsx
17. apps/web/app/(dashboard)/finance/revenue-recognition/contracts/page.tsx
18. apps/web/app/(dashboard)/sales/orders/page.tsx
19. apps/web/app/(dashboard)/forge/workflows/[id]/page.tsx
20. apps/web/app/(platform)/crm/activities/page.tsx
21. apps/web/app/(platform)/crm/opportunities/page.tsx
22. apps/web/app/(platform)/operations/field-service/schedule/page.tsx
23. apps/web/app/(platform)/operations/field-service/work-orders/page.tsx
24. apps/web/app/super-admin/components/BillingManagement.tsx
25. apps/web/app/super-admin/components/SupportCenter.tsx
26. apps/web/app/super-admin/components/SecurityCenter.tsx
27. apps/web/app/super-admin/components/TenantManagement.tsx
```

### Files with Good Patterns (Reference Examples)

```
EXCELLENT EXAMPLES:
1. apps/web/app/(dashboard)/finance/page.tsx
   - Uses PageHeader, StatsCard, React Query
   - Proper loading states
   - Modal management

2. apps/web/app/(dashboard)/operations/inventory/page.tsx
   - Complete data fetching
   - Filter state management
   - Error handling

3. apps/web/app/(dashboard)/operations/procurement/page.tsx
   - Full breadcrumb implementation
   - Export functionality
   - Empty states

4. apps/web/components/layout/PageHeader.tsx
   - Complete enterprise header
   - Mobile responsive actions
   - Loading skeleton
```

---

## Appendix B: Quick Commands

### Find remaining hardcoded data:
```bash
grep -rn "John\|Jane\|Acme\|@example.com" apps/web/app --include="*.tsx" | grep -v node_modules
```

### Find pages without PageHeader:
```bash
for f in $(find apps/web/app -name "page.tsx"); do
  if ! grep -q "PageHeader" "$f"; then
    echo "$f"
  fi
done
```

### Find pages without loading states:
```bash
grep -rL "isLoading\|Skeleton\|loading" apps/web/app/\(dashboard\)/**/page.tsx
```

### Count enterprise pattern adoption:
```bash
echo "Pages with PageHeader: $(grep -rl 'PageHeader' apps/web/app --include='page.tsx' | wc -l)"
echo "Pages with StatsCard: $(grep -rl 'StatsCard' apps/web/app --include='page.tsx' | wc -l)"
echo "Pages with React Query: $(grep -rl 'useQuery\|useMutation' apps/web/app --include='page.tsx' | wc -l)"
```

---

*Report generated by Enterprise UI Audit System*
*Next review scheduled: After Phase 1 completion*
