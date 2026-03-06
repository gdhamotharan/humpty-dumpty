# Daybooks UI/UX Fix Prompts

This document contains targeted prompts to fix each category of UI/UX issues identified in the audit.

---

## Prompt 1: Design System Color Consistency

### Fix: Replace Hardcoded Colors with CSS Variables

```markdown
# Fix: Establish Consistent Color System

## Context
Daybooks uses shadcn/ui + Tailwind CSS but has hardcoded hex colors in visualization components.

## Files to Modify
Focus on these high-priority files:
- `apps/web/components/launchpad/tiles/TileChart.tsx`
- `apps/web/components/launchpad/tiles/TileKPI.tsx`
- `apps/web/components/forge/workflow-nodes.tsx`
- `apps/web/components/forge/connection-layer.tsx`
- `apps/web/components/forge/builder-canvas.tsx`
- `apps/web/app/(platform)/manufacturing/page.tsx`

## Current Issues Found
```tsx
// TileChart.tsx - hardcoded chart colors
colors = ['#3b82f6', '#10b981', '#f59e0b', '#ef4444', '#8b5cf6']

// TileKPI.tsx - hardcoded status colors
return '#10b981'; // positive
return '#ef4444'; // negative
return '#f59e0b'; // warning

// workflow-nodes.tsx - hardcoded node colors
return '#22c55e'; // success
return '#3b82f6'; // action
return '#f59e0b'; // condition
```

## Required Changes

### 1. Add chart color tokens to tailwind.config.ts
```ts
theme: {
  extend: {
    colors: {
      chart: {
        1: 'hsl(var(--chart-1))',
        2: 'hsl(var(--chart-2))',
        3: 'hsl(var(--chart-3))',
        4: 'hsl(var(--chart-4))',
        5: 'hsl(var(--chart-5))',
      },
      status: {
        success: 'hsl(var(--status-success))',
        warning: 'hsl(var(--status-warning))',
        error: 'hsl(var(--status-error))',
        info: 'hsl(var(--status-info))',
      }
    }
  }
}
```

### 2. Add CSS variables to globals.css
```css
:root {
  --chart-1: 221 83% 53%;  /* blue */
  --chart-2: 142 71% 45%;  /* green */
  --chart-3: 38 92% 50%;   /* amber */
  --chart-4: 0 84% 60%;    /* red */
  --chart-5: 262 83% 58%;  /* purple */

  --status-success: 142 76% 36%;
  --status-warning: 38 92% 50%;
  --status-error: 0 84% 60%;
  --status-info: 199 89% 48%;
}

.dark {
  --chart-1: 217 91% 60%;
  --chart-2: 142 69% 58%;
  --chart-3: 45 93% 47%;
  --chart-4: 0 91% 71%;
  --chart-5: 270 95% 75%;

  --status-success: 142 69% 58%;
  --status-warning: 45 93% 47%;
  --status-error: 0 91% 71%;
  --status-info: 199 89% 63%;
}
```

### 3. Create color utility for components
```tsx
// lib/colors.ts
export const chartColors = [
  'hsl(var(--chart-1))',
  'hsl(var(--chart-2))',
  'hsl(var(--chart-3))',
  'hsl(var(--chart-4))',
  'hsl(var(--chart-5))',
];

export const statusColors = {
  success: 'hsl(var(--status-success))',
  warning: 'hsl(var(--status-warning))',
  error: 'hsl(var(--status-error))',
  info: 'hsl(var(--status-info))',
};
```

## Task
1. Create the color utility file
2. Update tailwind.config.ts with new color tokens
3. Update globals.css with CSS variables (including dark mode)
4. Replace hardcoded colors in each file with CSS variables
5. Test that charts and visualizations work in both light and dark mode

## Output
Show diff for each modified file.
```

---

## Prompt 2: Accessibility - Icon Button Labels

### Fix: Add aria-labels to Icon-Only Buttons

```markdown
# Fix: Icon-Only Button Accessibility

## Context
Many buttons in Daybooks contain only icons without accessible names, making them unusable for screen reader users.

## Files to Audit
Search the codebase for patterns like:
- `<Button size="icon">` without aria-label
- `<Button variant="ghost" size="sm">` with only Icon children
- Icon buttons in toolbars, actions columns, and navigation

## Current Issues
```tsx
// Common patterns that need fixing:
<Button size="icon"><Trash /></Button>
<Button variant="ghost"><Edit className="h-4 w-4" /></Button>
<Button size="sm"><MoreVertical /></Button>
```

## Required Pattern
```tsx
// Correct implementation:
<Button size="icon" aria-label="Delete item">
  <Trash className="h-4 w-4" aria-hidden="true" />
</Button>

<Button variant="ghost" aria-label="Edit record">
  <Edit className="h-4 w-4" aria-hidden="true" />
</Button>

<Button size="sm" aria-label="More options">
  <MoreVertical className="h-4 w-4" aria-hidden="true" />
</Button>
```

## High-Priority Files to Fix
1. `apps/web/components/data-table/BulkActionBar.tsx` - Bulk action buttons
2. `apps/web/components/data-table/SelectableTable.tsx` - Row action buttons
3. `apps/web/components/navigation/MobileHeader.tsx` - Menu toggle
4. `apps/web/components/navigation/UserMenuMobile.tsx` - User menu trigger
5. `apps/web/components/notifications/NotificationBell.tsx` - Bell icon
6. `apps/web/components/forge/builder-canvas.tsx` - Canvas action buttons
7. All page-level action buttons in table headers

## Naming Conventions
Use descriptive, action-oriented labels:
- "Delete" → "Delete item" or "Delete [entity name]"
- "Edit" → "Edit item" or "Edit [entity name]"
- "More" → "More options" or "More actions"
- "Close" → "Close dialog" or "Close panel"
- "Menu" → "Open menu" or "Toggle navigation"
- "Expand" → "Expand row" or "Show details"

## Task
1. Search for all icon-only buttons: `<Button.*size="icon"` and `<Button.*><.*Icon`
2. Add appropriate aria-label to each
3. Add aria-hidden="true" to decorative icons inside buttons
4. Ensure tooltips match aria-labels for consistency

## Output
List each file with the specific buttons that were fixed.
```

---

## Prompt 3: Focus State Enhancement

### Fix: Improve Focus Visibility for Keyboard Navigation

```markdown
# Fix: Focus State Accessibility (WCAG 2.4.7)

## Context
Only 33 focus-visible occurrences vs 2,101 hover states indicates a significant gap in keyboard navigation support.

## Files to Modify
1. `apps/web/app/globals.css` - Global focus styles
2. `apps/web/components/ui/button.tsx` - Button focus states
3. `apps/web/components/ui/input.tsx` - Input focus states
4. `apps/web/components/ui/*.tsx` - All interactive components

## Required Changes

### 1. Global Focus Style (globals.css)
```css
@layer base {
  /* Universal focus-visible style */
  *:focus-visible {
    @apply outline-none ring-2 ring-ring ring-offset-2 ring-offset-background;
  }

  /* Remove default focus outline since we're using ring */
  *:focus {
    @apply outline-none;
  }
}
```

### 2. Button Component Enhancement
```tsx
// components/ui/button.tsx
const buttonVariants = cva(
  "inline-flex items-center justify-center ... focus-visible:outline-none focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2",
  // ...
);
```

### 3. Interactive Element Pattern
Every interactive element should have:
```tsx
// Links
<Link
  href="/path"
  className="... focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2"
>

// Custom clickable elements
<div
  role="button"
  tabIndex={0}
  className="... focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2"
  onClick={handleClick}
  onKeyDown={(e) => e.key === 'Enter' && handleClick()}
>
```

### 4. Cards and Selectable Items
```tsx
// Selectable card pattern
<Card
  className={cn(
    "cursor-pointer transition-colors",
    "hover:bg-muted/50",
    "focus-visible:ring-2 focus-visible:ring-ring focus-visible:ring-offset-2",
    selected && "ring-2 ring-primary"
  )}
  tabIndex={0}
  role="button"
  onClick={onSelect}
>
```

## Files Needing Focus State Updates
1. `apps/web/components/ui/card.tsx` - Clickable cards
2. `apps/web/components/launchpad/tiles/*.tsx` - Tile components
3. `apps/web/components/navigation/*.tsx` - Nav items
4. `apps/web/components/data-table/SelectableTable.tsx` - Row selection

## Task
1. Add global focus-visible styles to globals.css
2. Audit each interactive component in components/ui/
3. Add focus-visible ring classes to all interactive elements
4. Ensure focus order is logical (tabIndex usage)
5. Test keyboard navigation through main flows

## Output
Show before/after for each component modified.
```

---

## Prompt 4: Typography Scale Standardization

### Fix: Replace Arbitrary Text Sizes

```markdown
# Fix: Typography Scale Consistency

## Context
Multiple components use arbitrary text sizes like `text-[10px]`, `text-[11px]` which break the design system.

## Current Issues Found
```tsx
// Files with arbitrary text sizes:
apps/web/app/customer-portal/page.tsx - text-[11px]
apps/web/components/planning/VersionSelector.tsx - text-[10px]
apps/web/components/planning/CellAuditTrail.tsx - text-[10px]
apps/web/app/portal/page.tsx - text-[10px]
apps/web/components/planning/DimensionSelector.tsx - text-[10px]
apps/web/app/(platform)/field-service/dispatch/page.tsx - text-[10px]
```

## Tailwind Typography Scale (Use Only These)
| Class | Size | Use Case |
|-------|------|----------|
| `text-[10px]` or `text-xs` | 12px | Captions, badges, timestamps |
| `text-xs` | 12px | Small labels, badges |
| `text-sm` | 14px | Secondary text, table cells |
| `text-base` | 16px | Body text |
| `text-lg` | 18px | Subheadings |
| `text-xl` | 20px | Section headers |
| `text-2xl` | 24px | Page titles |

## Mapping Rules
- `text-[10px]` → `text-[10px]` (keep for badges/dense UI) or `text-xs`
- `text-[11px]` → `text-xs` (12px)
- `text-[13px]` → `text-sm` (14px)
- `text-[15px]` → `text-base` (16px)

## Task
1. Search for all `text-\[.*px\]` patterns
2. Map each to the nearest standard size
3. For truly small text (badges in dense tables), `text-[10px]` is acceptable
4. Add comments explaining why small text is necessary where used
5. Consider if the dense UI could use standard sizes with better layout

## Output
List each file with the text size changes made.
```

---

## Prompt 5: Form Validation Standardization

### Fix: Consistent Form Error Handling

```markdown
# Fix: Form Validation and Feedback

## Context
Forms need consistent validation feedback patterns across the application.

## Files to Audit
All files containing:
- `<form` or `<Form`
- `useForm` from react-hook-form
- `onSubmit` handlers

## Required Pattern for Every Form

### 1. Form Field with Validation
```tsx
import { Form, FormField, FormItem, FormLabel, FormControl, FormMessage, FormDescription } from "@/components/ui/form";

<FormField
  control={form.control}
  name="email"
  render={({ field, fieldState }) => (
    <FormItem>
      <FormLabel>
        Email <span className="text-destructive">*</span>
      </FormLabel>
      <FormControl>
        <Input
          {...field}
          placeholder="you@company.com"
          aria-invalid={!!fieldState.error}
          aria-describedby={fieldState.error ? "email-error" : undefined}
        />
      </FormControl>
      {fieldState.error && (
        <FormMessage id="email-error">{fieldState.error.message}</FormMessage>
      )}
      <FormDescription>
        We'll never share your email.
      </FormDescription>
    </FormItem>
  )}
/>
```

### 2. Form Submission with Feedback
```tsx
import { useToast } from "@/components/ui/use-toast";

const { toast } = useToast();

const onSubmit = async (data: FormData) => {
  try {
    await mutation.mutateAsync(data);
    toast({
      title: "Success",
      description: "Your changes have been saved.",
      variant: "default",
    });
    form.reset();
  } catch (error) {
    toast({
      title: "Error",
      description: error instanceof Error ? error.message : "Something went wrong",
      variant: "destructive",
    });
  }
};
```

### 3. Submit Button with Loading State
```tsx
<Button
  type="submit"
  disabled={form.formState.isSubmitting || !form.formState.isValid}
>
  {form.formState.isSubmitting ? (
    <>
      <Loader2 className="mr-2 h-4 w-4 animate-spin" />
      Saving...
    </>
  ) : (
    'Save Changes'
  )}
</Button>
```

### 4. Form-Level Error Summary (Optional for Complex Forms)
```tsx
import { FormErrorSummary } from "@/components/ui/form-error-summary";

{Object.keys(form.formState.errors).length > 0 && (
  <FormErrorSummary errors={form.formState.errors} />
)}
```

## High-Priority Forms to Fix
1. `apps/web/app/(auth)/login/page.tsx`
2. `apps/web/app/(marketing)/signup/page.tsx`
3. `apps/web/app/(marketing)/contact/page.tsx`
4. `apps/web/app/(dashboard)/profile/components/*.tsx`
5. All modal forms in `apps/web/components/*-modals.tsx`

## Task
1. Audit all forms for missing labels
2. Add FormMessage components for validation errors
3. Wire up toast notifications for all submissions
4. Add loading states to submit buttons
5. Ensure required fields are marked

## Output
List each form and the specific improvements made.
```

---

## Prompt 6: Loading State Standardization

### Fix: Consistent Loading Patterns

```markdown
# Fix: Loading States and Error Handling

## Context
Async operations need consistent loading indicators and error feedback.

## Required Patterns

### 1. Page-Level Loading
```tsx
export default function DataPage() {
  const { data, isLoading, isError, error, refetch } = useQuery({
    queryKey: ['data'],
    queryFn: fetchData,
  });

  if (isLoading) {
    return (
      <div className="flex h-[50vh] items-center justify-center">
        <div className="flex flex-col items-center gap-4">
          <Loader2 className="h-8 w-8 animate-spin text-muted-foreground" />
          <p className="text-sm text-muted-foreground">Loading data...</p>
        </div>
      </div>
    );
  }

  if (isError) {
    return (
      <div className="flex h-[50vh] items-center justify-center">
        <div className="flex flex-col items-center gap-4 text-center">
          <AlertCircle className="h-8 w-8 text-destructive" />
          <div>
            <p className="font-medium">Failed to load data</p>
            <p className="text-sm text-muted-foreground">{error.message}</p>
          </div>
          <Button variant="outline" onClick={() => refetch()}>
            <RefreshCw className="mr-2 h-4 w-4" />
            Try again
          </Button>
        </div>
      </div>
    );
  }

  return <DataContent data={data} />;
}
```

### 2. Table Loading Skeleton
```tsx
function TableSkeleton() {
  return (
    <div className="rounded-md border">
      <div className="border-b p-4">
        <Skeleton className="h-8 w-[200px]" />
      </div>
      {Array.from({ length: 5 }).map((_, i) => (
        <div key={i} className="flex items-center gap-4 p-4 border-b">
          <Skeleton className="h-4 w-4" />
          <Skeleton className="h-4 w-[200px]" />
          <Skeleton className="h-4 w-[100px]" />
          <Skeleton className="h-4 w-[80px]" />
        </div>
      ))}
    </div>
  );
}
```

### 3. Button Loading State
```tsx
<Button
  onClick={handleAction}
  disabled={isPending}
>
  {isPending ? (
    <>
      <Loader2 className="mr-2 h-4 w-4 animate-spin" />
      Processing...
    </>
  ) : (
    'Submit'
  )}
</Button>
```

### 4. Mutation with Toast Feedback
```tsx
const mutation = useMutation({
  mutationFn: createItem,
  onSuccess: () => {
    toast({ title: "Item created", description: "Your item has been saved." });
    queryClient.invalidateQueries({ queryKey: ['items'] });
  },
  onError: (error) => {
    toast({
      title: "Failed to create item",
      description: error.message,
      variant: "destructive"
    });
  },
});
```

## Task
1. Find all useQuery hooks and add loading/error states
2. Find all useMutation hooks and add success/error toasts
3. Add skeleton components for data tables
4. Wire up loading states to action buttons

## Output
Show the loading/error handling additions for each file.
```

---

## Prompt 7: Table Empty States

### Fix: Add Empty States to Data Tables

```markdown
# Fix: Table Empty States and Loading

## Context
Tables need proper empty states to guide users when no data exists.

## Required Pattern
```tsx
<Table>
  <TableHeader>...</TableHeader>

  {isLoading ? (
    <TableBody>
      {Array.from({ length: 5 }).map((_, i) => (
        <TableRow key={i}>
          <TableCell><Skeleton className="h-4 w-[200px]" /></TableCell>
          <TableCell><Skeleton className="h-4 w-[100px]" /></TableCell>
          <TableCell><Skeleton className="h-4 w-[80px]" /></TableCell>
        </TableRow>
      ))}
    </TableBody>
  ) : data?.length === 0 ? (
    <TableBody>
      <TableRow>
        <TableCell colSpan={columns.length} className="h-24 text-center">
          <div className="flex flex-col items-center gap-2 py-8">
            <PackageOpen className="h-12 w-12 text-muted-foreground/50" />
            <div className="space-y-1">
              <p className="font-medium">No items found</p>
              <p className="text-sm text-muted-foreground">
                Get started by creating your first item.
              </p>
            </div>
            <Button variant="outline" size="sm" onClick={onCreateNew} className="mt-2">
              <Plus className="mr-2 h-4 w-4" />
              Create Item
            </Button>
          </div>
        </TableCell>
      </TableRow>
    </TableBody>
  ) : (
    <TableBody>
      {data.map((row) => (
        <TableRow key={row.id}>...</TableRow>
      ))}
    </TableBody>
  )}
</Table>
```

## Empty State Component (Reusable)
```tsx
// components/feedback/EmptyState.tsx
interface EmptyStateProps {
  icon?: React.ComponentType<{ className?: string }>;
  title: string;
  description?: string;
  action?: {
    label: string;
    onClick: () => void;
  };
}

export function EmptyState({
  icon: Icon = PackageOpen,
  title,
  description,
  action
}: EmptyStateProps) {
  return (
    <div className="flex flex-col items-center gap-2 py-8">
      <Icon className="h-12 w-12 text-muted-foreground/50" />
      <div className="space-y-1 text-center">
        <p className="font-medium">{title}</p>
        {description && (
          <p className="text-sm text-muted-foreground">{description}</p>
        )}
      </div>
      {action && (
        <Button variant="outline" size="sm" onClick={action.onClick} className="mt-2">
          <Plus className="mr-2 h-4 w-4" />
          {action.label}
        </Button>
      )}
    </div>
  );
}
```

## Task
1. Identify all tables without empty states
2. Add EmptyState component with contextual messaging
3. Include helpful CTAs where appropriate
4. Ensure consistent empty state design across all tables
```

---

## Prompt 8: ARIA Roles and Landmarks

### Fix: Add ARIA Roles for Screen Readers

```markdown
# Fix: ARIA Roles and Landmarks

## Context
Only 33 ARIA role attributes found - needs improvement for assistive technology.

## Required Landmark Roles

### 1. Main Layout (layout.tsx)
```tsx
<body>
  <SkipLink href="#main-content">Skip to main content</SkipLink>

  <header role="banner">
    <nav role="navigation" aria-label="Main navigation">
      {/* Nav content */}
    </nav>
  </header>

  <aside role="complementary" aria-label="Sidebar">
    {/* Sidebar content */}
  </aside>

  <main id="main-content" role="main" tabIndex={-1}>
    {children}
  </main>

  <footer role="contentinfo">
    {/* Footer content */}
  </footer>
</body>
```

### 2. Navigation Regions
```tsx
// Primary nav
<nav role="navigation" aria-label="Main">

// Breadcrumbs
<nav role="navigation" aria-label="Breadcrumb">

// Pagination
<nav role="navigation" aria-label="Pagination">
```

### 3. Interactive Components
```tsx
// Search
<div role="search">
  <Input aria-label="Search" />
</div>

// Tabs
<div role="tablist" aria-label="Settings tabs">
  <button role="tab" aria-selected={selected} aria-controls="panel-1">
    Tab 1
  </button>
</div>
<div role="tabpanel" id="panel-1" aria-labelledby="tab-1">
  {/* Content */}
</div>

// Alert/Notification
<div role="alert" aria-live="polite">
  {message}
</div>

// Dialog (already handled by shadcn/ui Dialog)
<Dialog>
  <DialogContent role="dialog" aria-modal="true" aria-labelledby="dialog-title">
    <DialogTitle id="dialog-title">...</DialogTitle>
  </DialogContent>
</Dialog>
```

### 4. Status/Live Regions
```tsx
// Loading status
<div role="status" aria-live="polite">
  {isLoading && "Loading..."}
</div>

// Form submission status
<div role="alert" aria-live="assertive">
  {error && error.message}
</div>
```

## Files to Update
1. `apps/web/app/(dashboard)/layout.tsx` - Main landmarks
2. `apps/web/components/navigation/*.tsx` - Nav roles
3. `apps/web/components/ui/tabs.tsx` - Tab roles (if not using Radix)
4. `apps/web/components/command-palette/CommandPalette.tsx` - Search role

## Task
1. Add landmark roles to main layout
2. Add navigation aria-labels to distinguish nav regions
3. Add status roles for loading/error states
4. Ensure all dialogs have proper modal attributes
```

---

## Execution Priority

### Week 1: Critical Accessibility
1. Prompt 2: Icon Button Labels
2. Prompt 3: Focus State Enhancement
3. Prompt 8: ARIA Roles

### Week 2: Design Consistency
4. Prompt 1: Color System
5. Prompt 4: Typography Scale

### Week 3: UX Polish
6. Prompt 5: Form Validation
7. Prompt 6: Loading States
8. Prompt 7: Empty States

---

## Quick Commands for Common Fixes

```bash
# Find all icon-only buttons needing aria-labels
grep -rn "<Button.*size=\"icon\"" apps/web --include="*.tsx" | grep -v "aria-label"

# Find all hardcoded hex colors
grep -rn "#[0-9a-fA-F]\{3,6\}" apps/web --include="*.tsx" | grep -v "node_modules"

# Find arbitrary text sizes
grep -rn "text-\[" apps/web --include="*.tsx"

# Find forms without error handling
grep -rn "<form\|<Form" apps/web --include="*.tsx" -A 10 | grep -v "FormMessage\|error"

# Find useQuery without loading states
grep -rn "useQuery" apps/web --include="*.tsx" -A 5 | grep -v "isLoading\|isPending"
```
