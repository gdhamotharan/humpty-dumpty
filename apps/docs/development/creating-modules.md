---
id: creating-modules
title: Creating Modules
sidebar_position: 3
---

# Creating Modules

DAYBOOKS modules are self-contained services that plug into the platform. Follow these conventions for consistency.

## Module Types

| Type | Location | Language | Example |
|------|----------|----------|---------|
| AI Agent | `services/<name>/` | Python | `inventory-agent` |
| Backend Extension | `backend/src/routes/` | TypeScript | `plm.routes.ts` |
| Shared Package | `packages/<name>/` | TypeScript | `@daybooks/plm` |
| Frontend Feature | `apps/web/app/` | TypeScript/React | `(dashboard)/plm/` |

## Python Agent Module

### Directory Structure

```
services/my-agent/
├── app/
│   ├── __init__.py
│   ├── main.py           # FastAPI entry point
│   ├── routes/
│   ├── services/
│   └── models/
├── tests/
│   ├── __init__.py
│   └── test_main.py
├── Dockerfile
├── requirements.txt
├── pyproject.toml
└── README.md
```

### Standard FastAPI Entry Point

```python title="app/main.py"
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI(
    title="My Agent",
    version="0.1.0",
    docs_url="/docs",
)

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_methods=["*"],
    allow_headers=["*"],
)

@app.get("/health")
async def health():
    return {"status": "ok", "service": "my-agent"}
```

## TypeScript Backend Route

Add a route file to the Express backend:

```typescript title="backend/src/routes/my-feature.routes.ts"
import { Router } from 'express';
import { z } from 'zod';
import { asyncHandler } from '../utils/asyncHandler';
import { getTenantId, getUserId } from '../utils/auth-helpers';

const router: ReturnType<typeof Router> = Router();

const createSchema = z.object({
  name: z.string().min(1),
  description: z.string().optional(),
});

router.post('/', asyncHandler(async (req, res) => {
  const tenantId = getTenantId(req);
  const data = createSchema.parse(req.body);

  const result = await req.prisma.myModel.create({
    data: { ...data, tenantId },
  });

  res.status(201).json(result);
}));

export default router;
```

Then mount it in `backend/src/app.ts`:

```typescript
import myFeatureRouter from './routes/my-feature.routes';
app.use('/api/my-feature', authMiddleware({ required: true }), requireTenantAccess, myFeatureRouter);
```

## CI/CD Setup

Every module should use the golden-path templates:

```yaml title=".github/workflows/my-agent-ci.yml"
name: My Agent CI

on:
  push:
    paths: ['services/my-agent/**']
  pull_request:
    paths: ['services/my-agent/**']

jobs:
  ci:
    uses: ./.github/workflows/templates/module-ci.yml
    with:
      module_name: my-agent
      module_path: services/my-agent
      language: python
    secrets: inherit
```

## Checklist

See the full [New Module Checklist](/docs/NEW_MODULE_CHECKLIST.md) for a comprehensive go-live guide.
