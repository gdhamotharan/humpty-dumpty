---
id: first-module
title: Create Your First Module
sidebar_position: 4
---

# Create Your First Module

This tutorial walks you through building a simple DAYBOOKS module from scratch using the Platform SDK and golden-path CI/CD.

## What You'll Build

A **task tracker** module with:
- REST API endpoints
- AI agent integration
- CI/CD pipeline
- Unit tests

## Step 1: Scaffold the Module

```bash
mkdir -p services/task-tracker/app
cd services/task-tracker
```

Create the project files:

```bash
# pyproject.toml
cat > pyproject.toml << 'EOF'
[project]
name = "task-tracker"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "fastapi>=0.104.0",
    "uvicorn>=0.24.0",
    "httpx>=0.25.0",
]

[project.optional-dependencies]
dev = ["pytest", "pytest-asyncio", "pytest-cov", "ruff", "mypy"]
EOF
```

## Step 2: Write the Service

```python title="app/main.py"
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
from datetime import datetime
from uuid import uuid4

app = FastAPI(title="Task Tracker", version="0.1.0")

# In-memory store (use Prisma/DB in production)
tasks: dict[str, dict] = {}


class TaskCreate(BaseModel):
    title: str
    description: str = ""
    priority: str = "medium"


class TaskUpdate(BaseModel):
    title: str | None = None
    description: str | None = None
    status: str | None = None
    priority: str | None = None


@app.get("/health")
async def health():
    return {"status": "ok", "service": "task-tracker"}


@app.post("/tasks")
async def create_task(data: TaskCreate):
    task_id = str(uuid4())
    task = {
        "id": task_id,
        "title": data.title,
        "description": data.description,
        "priority": data.priority,
        "status": "open",
        "created_at": datetime.utcnow().isoformat(),
    }
    tasks[task_id] = task
    return task


@app.get("/tasks")
async def list_tasks(status: str | None = None):
    result = list(tasks.values())
    if status:
        result = [t for t in result if t["status"] == status]
    return {"tasks": result, "total": len(result)}


@app.get("/tasks/{task_id}")
async def get_task(task_id: str):
    if task_id not in tasks:
        raise HTTPException(404, "Task not found")
    return tasks[task_id]


@app.patch("/tasks/{task_id}")
async def update_task(task_id: str, data: TaskUpdate):
    if task_id not in tasks:
        raise HTTPException(404, "Task not found")
    for field, value in data.model_dump(exclude_none=True).items():
        tasks[task_id][field] = value
    return tasks[task_id]
```

## Step 3: Add Tests

```python title="tests/test_main.py"
import pytest
from httpx import AsyncClient, ASGITransport
from app.main import app


@pytest.fixture
async def client():
    transport = ASGITransport(app=app)
    async with AsyncClient(transport=transport, base_url="http://test") as c:
        yield c


@pytest.mark.asyncio
async def test_health(client):
    resp = await client.get("/health")
    assert resp.status_code == 200
    assert resp.json()["status"] == "ok"


@pytest.mark.asyncio
async def test_create_and_list_tasks(client):
    resp = await client.post("/tasks", json={"title": "Test task"})
    assert resp.status_code == 200
    task_id = resp.json()["id"]

    resp = await client.get("/tasks")
    assert resp.json()["total"] >= 1

    resp = await client.get(f"/tasks/{task_id}")
    assert resp.json()["title"] == "Test task"
```

## Step 4: Create a Dockerfile

```dockerfile title="Dockerfile"
FROM python:3.11-slim

WORKDIR /app

COPY pyproject.toml .
RUN pip install --no-cache-dir .

COPY app/ app/

EXPOSE 8080

HEALTHCHECK CMD curl -f http://localhost:8080/health || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8080"]
```

## Step 5: Add CI/CD (Golden Path)

Create the CI workflow using the platform template:

```yaml title=".github/workflows/task-tracker-ci.yml"
name: Task Tracker CI

on:
  push:
    branches: [main, develop]
    paths: ['services/task-tracker/**']
  pull_request:
    paths: ['services/task-tracker/**']

jobs:
  ci:
    uses: ./.github/workflows/templates/module-ci.yml
    with:
      module_name: task-tracker
      module_path: services/task-tracker
      language: python
    secrets: inherit
```

## Step 6: Run It

```bash
# Install dependencies
pip install -e ".[dev]"

# Run tests
pytest --cov=app -v

# Start the service
uvicorn app.main:app --port 8080 --reload
```

Visit http://localhost:8080/docs for the interactive API docs.

## What's Next?

- [Platform SDK](../development/platform-sdk) — Integrate with UoM, Data Fabric
- [CI/CD Guide](../development/ci-cd) — Golden path details
- [Testing Guide](../development/testing) — Testing best practices
- [New Module Checklist](/docs/NEW_MODULE_CHECKLIST.md) — Full go-live checklist
