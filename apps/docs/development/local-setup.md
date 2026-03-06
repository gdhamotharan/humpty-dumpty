---
id: local-setup
title: Local Development Setup
sidebar_position: 1
---

# Local Development Setup

This guide covers setting up a productive local development environment for the DAYBOOKS platform.

## Recommended Tools

| Tool | Purpose |
|------|---------|
| VS Code | Primary IDE |
| Docker Desktop | Infrastructure services |
| Postman / Bruno | API testing |
| pgAdmin / DBeaver | Database inspection |
| Python 3.11+ | AI agent development |

## VS Code Extensions

Install these for the best experience:

```
dbaeumer.vscode-eslint
esbenp.prettier-vscode
prisma.prisma
ms-python.python
bradlc.vscode-tailwindcss
```

## Environment Setup

### 1. Infrastructure Services

Start PostgreSQL, Redis, and other dependencies:

```bash
docker compose -f docker-compose.dev.yml up -d
```

### 2. Backend API

```bash
cd backend
pnpm prisma generate
pnpm dev
# Running on http://localhost:3001
```

### 3. Web Frontend

```bash
pnpm --filter web dev
# Running on http://localhost:3000
```

### 4. Python Services

```bash
source .venv/bin/activate  # or .venv\Scripts\Activate.ps1 on Windows

# Start a specific agent
cd services/inventory-agent
uvicorn app.main:app --reload --port 8081
```

## Hot Reload

| Service | How |
|---------|-----|
| Backend | `ts-node-dev` via `pnpm dev` |
| Frontend | Next.js Fast Refresh |
| Python | `uvicorn --reload` |
| Prisma | `pnpm prisma generate` after schema changes |

## Database Management

```bash
# Create a new migration after schema changes
cd backend
pnpm prisma migrate dev --name describe_your_change

# Reset database (destructive)
pnpm prisma migrate reset

# Open Prisma Studio
pnpm prisma studio
```

## Debugging

### Backend (Node.js)

Add to VS Code `launch.json`:

```json
{
  "type": "node",
  "request": "launch",
  "name": "Debug Backend",
  "runtimeExecutable": "pnpm",
  "runtimeArgs": ["dev"],
  "cwd": "${workspaceFolder}/backend",
  "console": "integratedTerminal"
}
```

### Python Agents

```json
{
  "type": "debugpy",
  "request": "launch",
  "name": "Debug Agent",
  "module": "uvicorn",
  "args": ["app.main:app", "--reload", "--port", "8081"],
  "cwd": "${workspaceFolder}/services/inventory-agent"
}
```
