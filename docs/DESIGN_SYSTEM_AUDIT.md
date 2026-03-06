# Design System Audit — Sprint 17

> Generated: Sprint 17 – Component Library Polish  
> Palette: **Indigo** primary (`#6366F1`), Navy neutral, Teal accent

---

## 1. Summary

| Area | Files audited | Issues found | Fixed |
|------|--------------|------------|-------|
| `packages/ui/src/theme/palette.ts` | 1 | Primary was blue-600 | ✅ Migrated to indigo-500 |
| `packages/ui/src/components/bulk-operations/` | 1 | 28 × `blue-*` classes | ✅ → `indigo-*` |
| `packages/ui/src/components/notifications/` | 1 | 3 × `blue-*` classes | ✅ → `indigo-*` |
| `apps/web/components/charts/` | 8 | Hardcoded hex colors | ✅ Sprint 15 — chart-theme.ts |
| `apps/web/components/data-table/` | 1 | Missing header/hover styles | ✅ Sprint 15 — indigo accents |
| `apps/commerce/tailwind.config.ts` | 1 | Primary was blue scale | ✅ Sprint 16 — indigo scale |
| `apps/web/app/portal/` | 1 | 11 × `blue-*` classes | ✅ Sprint 16 — `indigo-*` |
| `apps/web/app/vendor-portal/` | 1 | 2 × `blue-*` classes | ✅ Sprint 16 — `indigo-*` |
| `apps/web/app/customer-portal/` | 1 | 3 × `blue-*` classes | ✅ Sprint 16 — `indigo-*` |

## 2. Accepted `blue-*` Usage

The following `blue-*` references are **intentional** and not migrated:

- `landing-theme.ts` — gradient end `blue-600` for hero text/background (visual design choice)
- Status badges using `blue-100/blue-700` for "info" semantic state (distinct from indigo "primary")
- Any `blue-*` inside Tailwind class strings that match shadcn `--info` semantics

## 3. CSS Variable Coverage

| Token Layer | File | Status |
|------------|------|--------|
| daybooks-tokens.css | `apps/web/styles/daybooks-tokens.css` | ✅ Complete |
| shadcn vars (--primary, etc.) | `apps/web/app/globals.css` | ✅ Complete |
| Chart theme constants | `apps/web/lib/chart-theme.ts` | ✅ New in Sprint 15 |
| Palette constants | `packages/ui/src/theme/palette.ts` | ✅ Updated Sprint 17 |
| Landing theme | `packages/ui/src/theme/landing-theme.ts` | ✅ Already indigo |

## 4. Deprecated Class Patterns

The ESLint `no-restricted-syntax` rule (see `eslint.config.mjs`) warns on:

| Pattern | Replacement |
|---------|-------------|
| `bg-teal-600` | `bg-primary` or indigo class |
| `text-teal-*` | `text-primary` or indigo class |
| `border-teal-*` | `border-primary` or indigo class |
| `bg-blue-600` (in non-landing/info contexts) | `bg-indigo-600` or `bg-primary` |

## 5. Component Inventory (shadcn)

All shadcn components in `apps/web/components/ui/` use
`--primary` / `--border` / `--muted` CSS variables — no hardcoded
hex colors found. No changes needed.

## 6. Remaining Work

- **Visual regression snapshots**: Recommend adding Chromatic or
  Percy to CI once Storybook is set up.
- **Storybook stories**: Not yet authored for chart or data-table
  components (deferred to a future sprint).
