---
id: ai-agents
title: AI Agents
sidebar_position: 4
---

# AI Agents

DAYBOOKS includes 27+ specialized AI agents built as Python FastAPI microservices. Each agent handles a specific domain and can be deployed independently.

## Agent Catalog

| Agent | Port | Domain |
|-------|------|--------|
| `inventory-agent` | 8081 | Inventory optimization, demand sensing |
| `production-agent` | 8082 | Production scheduling, OEE analysis |
| `qa-agent` | 8083 | Quality inspection, auto-approval |
| `supply-chain-agent` | 8084 | Demand forecasting, MRP optimization |
| `finance-agent` | 8085 | Invoice matching, anomaly detection |
| `crm-agent` | 8086 | Lead scoring, customer segmentation |
| `plm-agent` | 8087 | Innovation scoring, change impact |
| `hrm-agent` | 8088 | Resume parsing, performance prediction |
| `field-service-agent` | 8089 | Dispatch optimization, route planning |
| `procurement-agent` | 8090 | Supplier risk, sourcing recommendations |
| `logistics-agent` | 8091 | Route optimization, delivery ETA |
| `warehouse-agent` | 8092 | Slotting optimization, pick routing |
| `treasury-agent` | 8093 | Cash forecasting, FX risk |
| `daybooksiq` | 8094 | Planning forecasting, anomaly detection |

## Architecture

Each agent follows a standard structure:

```
services/<agent>/
├── app/
│   ├── main.py          # FastAPI entry point
│   ├── routes/          # API endpoints
│   ├── services/        # Business logic
│   └── models/          # Pydantic models
├── tests/
├── Dockerfile
├── requirements.txt
└── pyproject.toml
```

## Common Pattern

```python
from fastapi import FastAPI

app = FastAPI(title="My Agent", version="0.1.0")

@app.get("/health")
async def health():
    return {"status": "ok"}

@app.post("/predict")
async def predict(data: PredictionRequest):
    result = model.predict(data.features)
    return {"prediction": result, "confidence": 0.95}
```

## Agent Orchestrator

The Agent Orchestrator (`apps/agent-orchestrator/`) coordinates multi-agent workflows, routing requests to the appropriate agent based on intent.

## Adding a New Agent

See the [Create Your First Module](../getting-started/first-module) tutorial and the [New Module Checklist](/docs/NEW_MODULE_CHECKLIST.md).
