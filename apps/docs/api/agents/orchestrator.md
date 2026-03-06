---
id: orchestrator
title: Agent Orchestrator API
sidebar_position: 1
---

# Agent Orchestrator API

The Agent Orchestrator coordinates multi-agent workflows across the DAYBOOKS platform.

## Endpoint

```
http://localhost:8080
```

## Execute Task

```bash
POST /orchestrate
Content-Type: application/json

{
  "task": "Optimize inventory for warehouse WH-001",
  "agents": ["inventory", "demand-planning"],
  "context": {
    "warehouseId": "WH-001",
    "horizon": "30d"
  }
}
```

Response:

```json
{
  "taskId": "task-abc-123",
  "status": "completed",
  "results": [
    {
      "agent": "inventory",
      "action": "reorder_recommendation",
      "data": { "sku": "SKU-001", "quantity": 500 }
    },
    {
      "agent": "demand-planning",
      "action": "forecast_adjustment",
      "data": { "sku": "SKU-001", "forecast_delta": "+12%" }
    }
  ],
  "executionTime": 2340
}
```

## Agent Registry

```bash
GET /agents
```

Returns the list of registered agents with their capabilities and health status.

## Task Status

```bash
GET /tasks/:taskId
```

## Health

```bash
GET /health
```
