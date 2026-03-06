# TypeScript Strict Mode Fix Patterns

This guide provides common patterns for fixing TypeScript strict mode errors.
Use these patterns when migrating to strict mode or fixing type errors.

## Table of Contents

1. [TS7006: Parameter has implicit 'any' type](#ts7006-parameter-has-implicit-any-type)
2. [TS2531: Object is possibly 'null'](#ts2531-object-is-possibly-null)
3. [TS2532: Object is possibly 'undefined'](#ts2532-object-is-possibly-undefined)
4. [TS2339: Property does not exist on type](#ts2339-property-does-not-exist-on-type)
5. [TS2345: Argument type mismatch](#ts2345-argument-type-mismatch)
6. [TS18048: Value is possibly undefined](#ts18048-value-is-possibly-undefined)
7. [TS2322: Type is not assignable](#ts2322-type-is-not-assignable)
8. [TS1192: Module has no default export](#ts1192-module-has-no-default-export)
9. [General Best Practices](#general-best-practices)

---

## TS7006: Parameter has implicit 'any' type

**Error:** `Parameter 'data' implicitly has an 'any' type.`

### Solution 1: Add explicit type annotation

```typescript
// ❌ Before
function process(data) {
  return data.name;
}

// ✅ After
interface ProcessInput {
  name: string;
  value: number;
}

function process(data: ProcessInput): string {
  return data.name;
}
```

### Solution 2: Use generics for flexible functions

```typescript
// ❌ Before
function identity(value) {
  return value;
}

// ✅ After
function identity<T>(value: T): T {
  return value;
}
```

### Solution 3: Event handlers in React

```typescript
// ❌ Before
const handleClick = (e) => {
  e.preventDefault();
};

// ✅ After
const handleClick = (e: React.MouseEvent<HTMLButtonElement>): void => {
  e.preventDefault();
};

// Common event types:
// - React.MouseEvent<HTMLButtonElement>
// - React.ChangeEvent<HTMLInputElement>
// - React.FormEvent<HTMLFormElement>
// - React.KeyboardEvent<HTMLInputElement>
```

---

## TS2531: Object is possibly 'null'

**Error:** `Object is possibly 'null'.`

### Solution 1: Optional chaining with nullish coalescing

```typescript
// ❌ Before
const name = user.name.toUpperCase();

// ✅ After
const name = user?.name?.toUpperCase() ?? 'Unknown';
```

### Solution 2: Early return guard

```typescript
// ❌ Before
function processUser(user: User | null) {
  console.log(user.name);
}

// ✅ After
function processUser(user: User | null) {
  if (!user) {
    throw new Error('User is required');
  }
  // TypeScript now knows user is not null
  console.log(user.name);
}
```

### Solution 3: Type assertion (use sparingly)

```typescript
// ✅ Only when you're 100% certain
// Document WHY you're certain
const name = user!.name!.toUpperCase(); // user always exists from context
```

---

## TS2532: Object is possibly 'undefined'

**Error:** `Object is possibly 'undefined'.`

### Solution 1: Guard clause with throw

```typescript
// ❌ Before
const firstItem = items[0].id;

// ✅ After
const firstItem = items[0];
if (!firstItem) {
  throw new Error('No items found');
}
const id = firstItem.id;
```

### Solution 2: Optional chaining

```typescript
// ❌ Before
const id = items[0].id;

// ✅ After - returns undefined if no item
const id = items[0]?.id;

// ✅ After - with default value
const id = items[0]?.id ?? 'default-id';
```

### Solution 3: Use type utilities

```typescript
import { firstOrThrow } from '@daybooks/shared/types/utils';

// ❌ Before
const first = items[0];
process(first.id);

// ✅ After
const first = firstOrThrow(items, 'Expected at least one item');
process(first.id);
```

---

## TS2339: Property does not exist on type

**Error:** `Property 'customField' does not exist on type 'BaseResponse'.`

### Solution 1: Extend interface

```typescript
// ❌ Before
const value = response.data.customField;

// ✅ After
interface ExtendedResponse extends BaseResponse {
  data: BaseResponse['data'] & {
    customField: string;
  };
}
const value = (response as ExtendedResponse).data.customField;
```

### Solution 2: Type guard function

```typescript
// ❌ Before
if (response.data.customField) {
  // Type error here
}

// ✅ After
function hasCustomField(obj: unknown): obj is { customField: string } {
  return typeof obj === 'object' && obj !== null && 'customField' in obj;
}

if (hasCustomField(response.data)) {
  console.log(response.data.customField); // Now typed correctly
}
```

### Solution 3: Index signature for dynamic properties

```typescript
// ✅ For truly dynamic objects
interface DynamicData {
  [key: string]: unknown;
}

// Access with proper checking
const value = response.data['customField'];
if (typeof value === 'string') {
  // value is now typed as string
}
```

---

## TS2345: Argument type mismatch

**Error:** `Argument of type 'User | null' is not assignable to parameter of type 'User'.`

### Solution 1: Guard clause

```typescript
// ❌ Before
function processUser(user: User) { /* ... */ }
processUser(maybeUser); // maybeUser is User | null

// ✅ After
if (!maybeUser) {
  throw new Error('User is required');
}
processUser(maybeUser); // Now typed as User
```

### Solution 2: Filter nulls from arrays

```typescript
// ❌ Before
const users: (User | null)[] = await fetchUsers();
users.forEach(processUser); // Error: may be null

// ✅ After - with filter type guard
const users = await fetchUsers();
const validUsers = users.filter((u): u is User => u !== null);
validUsers.forEach(processUser);

// ✅ After - with utility
import { filterNulls } from '@daybooks/shared/types/utils';
const validUsers = filterNulls(users);
```

### Solution 3: Make function accept null

```typescript
// ✅ If null is valid, change the function signature
function processUser(user: User | null): void {
  if (!user) return; // Handle null case
  // Process user
}
```

---

## TS18048: Value is possibly undefined

**Error:** `'config' is possibly 'undefined'.`

### Solution 1: Assertion with error

```typescript
// ❌ Before
const config = getConfig();
console.log(config.apiUrl);

// ✅ After
const config = getConfig();
if (!config) {
  throw new Error('Config not initialized');
}
console.log(config.apiUrl);
```

### Solution 2: Default value

```typescript
// ❌ Before
const config = getConfig();

// ✅ After
const config = getConfig() ?? defaultConfig;
console.log(config.apiUrl);
```

### Solution 3: Using utility

```typescript
import { getOrThrow } from '@daybooks/shared/types/utils';

// ✅ Concise with good error message
const config = getOrThrow(getConfig(), 'Config must be initialized before use');
```

---

## TS2322: Type is not assignable

**Error:** `Type 'string | undefined' is not assignable to type 'string'.`

### Solution 1: Provide default value

```typescript
// ❌ Before
const name: string = user.name; // user.name is string | undefined

// ✅ After
const name: string = user.name ?? 'Unknown';
```

### Solution 2: Change target type

```typescript
// ❌ Before
interface Props {
  name: string;
}

// ✅ After - if undefined is valid
interface Props {
  name?: string; // or name: string | undefined
}
```

### Solution 3: Assert after validation

```typescript
// ❌ Before
function process(value: string | undefined) {
  const result: string = value; // Error
}

// ✅ After
function process(value: string | undefined) {
  if (value === undefined) {
    throw new Error('Value required');
  }
  const result: string = value; // Now OK
}
```

---

## TS1192: Module has no default export

**Error:** `Module '"crypto"' has no default export.`

### Solution: Use namespace import

```typescript
// ❌ Before
import crypto from 'crypto';
import fs from 'fs';
import path from 'path';

// ✅ After
import * as crypto from 'crypto';
import * as fs from 'fs';
import * as path from 'path';
```

---

## General Best Practices

### 1. Use `unknown` instead of `any`

```typescript
// ❌ Avoid
function process(data: any) {
  return data.something; // No type checking!
}

// ✅ Better
function process(data: unknown) {
  if (typeof data === 'object' && data !== null && 'something' in data) {
    return (data as { something: string }).something;
  }
  throw new Error('Invalid data');
}
```

### 2. Use Result type for error handling

```typescript
import { Result, ok, err, tryCatch } from '@daybooks/shared/types/utils';

// ❌ Avoid throwing in every function
async function fetchUser(id: string): Promise<User> {
  const response = await fetch(`/api/users/${id}`);
  if (!response.ok) throw new Error('Failed');
  return response.json();
}

// ✅ Better - explicit error handling
async function fetchUser(id: string): Promise<Result<User, Error>> {
  const result = await tryCatch(async () => {
    const response = await fetch(`/api/users/${id}`);
    if (!response.ok) throw new Error('Failed');
    return response.json() as User;
  });
  return result;
}

// Usage
const result = await fetchUser('123');
if (result.ok) {
  console.log(result.value.name);
} else {
  console.error(result.error.message);
}
```

### 3. Use branded types for domain entities

```typescript
import { Brand } from '@daybooks/shared/types/utils';

// ❌ Easy to mix up
function getUser(id: string) { /* ... */ }
function getOrder(id: string) { /* ... */ }

const userId = '123';
const orderId = '456';
getUser(orderId); // Oops! Wrong ID, but no error

// ✅ Type-safe with brands
type UserId = Brand<string, 'UserId'>;
type OrderId = Brand<string, 'OrderId'>;

function getUser(id: UserId) { /* ... */ }
function getOrder(id: OrderId) { /* ... */ }

const userId = '123' as UserId;
const orderId = '456' as OrderId;
getUser(orderId); // TypeScript error!
```

### 4. Use exhaustive switch statements

```typescript
import { assertNever } from '@daybooks/shared/types/utils';

type Status = 'pending' | 'approved' | 'rejected';

function handleStatus(status: Status): string {
  switch (status) {
    case 'pending':
      return 'Waiting for review';
    case 'approved':
      return 'Approved!';
    case 'rejected':
      return 'Rejected';
    default:
      // If someone adds a new status, TypeScript will error here
      return assertNever(status);
  }
}
```

### 5. Prefer `const` assertions for literal types

```typescript
// ❌ Type is string[]
const STATUSES = ['active', 'pending', 'archived'];

// ✅ Type is readonly ['active', 'pending', 'archived']
const STATUSES = ['active', 'pending', 'archived'] as const;

// Now you can derive types from it
type Status = typeof STATUSES[number]; // 'active' | 'pending' | 'archived'
```

---

## Running Type Checks

```bash
# Check a specific project
npx tsc --noEmit -p apps/api/tsconfig.json
npx tsc --noEmit -p apps/web/tsconfig.json
npx tsc --noEmit -p backend/tsconfig.json

# Check with strict mode (even if not enabled in tsconfig)
npx tsc --noEmit --strict -p tsconfig.json

# Check all projects
pnpm -r exec tsc --noEmit

# Run analysis script
npx ts-node scripts/enable-strict-mode.ts

# Run auto-fixer
npx ts-node scripts/fix-type-errors.ts --dry-run  # Preview changes
npx ts-node scripts/fix-type-errors.ts            # Apply changes
```

---

## Resources

- [TypeScript Handbook - Narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html)
- [TypeScript Handbook - Type Guards](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#using-type-predicates)
- [Type Utilities Library](../packages/shared/src/types/utils.ts)
