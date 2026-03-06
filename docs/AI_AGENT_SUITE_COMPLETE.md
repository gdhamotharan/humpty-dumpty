# AI Agent Suite - Complete Implementation Guide

## Overview

The Daybooks AI Agent Suite provides a complete set of intelligent automation agents for enterprise operations. This document describes the implementation of 7 AI agents plus a central orchestrator for multi-agent coordination.

**Business Value**: $2M-4M/year combined savings across all agents

## Agent Portfolio

| Agent | Port | Business Value | Key Capabilities |
|-------|------|----------------|------------------|
| Logistics Copilot | 8010 | $400K-800K/year | Route optimization, carrier selection, delivery prediction |
| Demand Planning | 8011 | $500K-1M/year | Prophet forecasting, promotion impact, new product forecasting |
| Field Service | 8006 | $300K-600K/year | Dispatch optimization, route planning, predictive maintenance |
| Decision Noise | 8015 | $600K-1.2M/year | Bias detection, automation opportunities, pattern analysis |
| QA Copilot | 8007 | $150K-300K/year | Inspection decisions, quality scoring, supplier metrics |
| Procurement | 8012 | $200K-400K/year | Supplier selection, spend analysis, contract optimization |
| Treasury | 8013 | $300K-600K/year | Cash forecasting, payment optimization, FX hedging |
| **Orchestrator** | 8020 | Enables all above | Multi-agent workflows, task routing, health monitoring |

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Agent Orchestrator (8020)                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │  Workflow   │  │   Health    │  │    Task     │              │
│  │   Engine    │  │   Monitor   │  │   Router    │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└────────────────────────┬────────────────────────────────────────┘
                         │ HTTP/REST
        ┌────────────────┼────────────────┬──────────────┐
        ▼                ▼                ▼              ▼
┌───────────┐    ┌───────────┐    ┌───────────┐    ┌───────────┐
│ Logistics │    │  Demand   │    │  Field    │    │ Decision  │
│   8010    │    │   8011    │    │  Service  │    │   Noise   │
│           │    │           │    │   8006    │    │   8015    │
└───────────┘    └───────────┘    └───────────┘    └───────────┘
```

## 1. Logistics Copilot Agent

### Features
- **Route Optimization**: Clarke-Wright Savings Algorithm for VRP
- **Carrier Selection**: Multi-criteria decision analysis (cost, speed, reliability, quality)
- **Delivery Prediction**: Historical performance + seasonal adjustments
- **Load Consolidation**: Regional grouping with bin packing
- **Real-time Replanning**: Traffic, weather, breakdown handling

### API Endpoints

```
POST /optimize-routes      - Optimize delivery routes
POST /select-carrier       - Select optimal carrier
POST /predict-delivery     - Predict delivery time
POST /consolidate-loads    - Consolidate shipments
POST /replan-route         - Handle disruptions
GET  /health              - Health check
GET  /metrics             - Performance metrics
```

### Example: Route Optimization

```bash
curl -X POST http://localhost:8010/optimize-routes \
  -H "Content-Type: application/json" \
  -d '{
    "depot": {
      "id": "DEPOT-1",
      "name": "Main Warehouse",
      "latitude": 40.7128,
      "longitude": -74.0060
    },
    "shipments": [
      {
        "id": "SHIP-001",
        "destination": {"latitude": 40.7580, "longitude": -73.9855},
        "weight": 500,
        "packages": 5
      }
    ],
    "vehicle_type": "TRUCK",
    "max_route_duration_hours": 8
  }'
```

**Response**:
```json
{
  "routes": [
    {
      "route_id": "ROUTE-001",
      "stops": [...],
      "total_distance": 45.2,
      "total_duration": 180,
      "utilization": 0.75
    }
  ],
  "total_routes": 1,
  "savings_vs_naive": 28.5
}
```

## 2. Demand Planning Agent

### Features
- **Prophet Forecasting**: Time-series with seasonality detection
- **Promotion Impact**: Lift estimation, cannibalization, ROI prediction
- **New Product Forecasting**: Analog-based with launch curves
- **Accuracy Evaluation**: MAPE, MAE, RMSE metrics

### API Endpoints

```
POST /train               - Train forecast model
POST /forecast            - Generate demand forecast
POST /promotions/analyze  - Analyze historical promotion
POST /promotions/predict  - Predict future promotion impact
POST /promotions/timing   - Recommend promotion timing
POST /new-product/forecast - Forecast new product demand
POST /evaluate-accuracy   - Evaluate forecast accuracy
GET  /health             - Health check
GET  /metrics            - Performance metrics
```

### Example: Demand Forecast

```bash
curl -X POST http://localhost:8011/forecast \
  -H "Content-Type: application/json" \
  -d '{
    "tenant_id": "TENANT-001",
    "sku_id": "SKU-12345",
    "horizon_weeks": 13,
    "include_scenarios": true
  }'
```

**Response**:
```json
{
  "forecast_periods": [
    {"period": 1, "week_start": "2025-01-06", "forecast": 1250, "lower_bound": 1100, "upper_bound": 1400}
  ],
  "total_forecast": 16250,
  "method": "prophet_simplified",
  "scenarios": {
    "base": 16250,
    "optimistic": 19500,
    "pessimistic": 13000
  }
}
```

## 3. Field Service Agent

### Features
- **Smart Scheduling**: Constraint programming for optimal assignments
- **Route Optimization**: VRP for technician daily routes
- **Predictive Maintenance**: ML-based failure prediction
- **Capacity Planning**: Workforce demand analysis
- **SLA Monitoring**: Real-time compliance tracking

### API Endpoints

```
POST /api/v1/schedule           - Optimize schedule
POST /api/v1/dispatch           - Dispatch work orders
POST /api/v1/routes/optimize    - Optimize technician routes
POST /api/v1/routes/reoptimize  - Dynamic route adjustment
POST /api/v1/maintenance/predict - Predict maintenance needs
POST /api/v1/capacity/analyze   - Analyze workforce capacity
POST /api/v1/sla/monitor        - Monitor SLA compliance
GET  /api/v1/insights           - Get AI recommendations
GET  /health                    - Health check
```

## 4. Decision Noise Agent

### Features
- **Bias Detection**: 8 cognitive bias types detected
  - Anchoring, Confirmation, Recency, Availability
  - Overconfidence, Sunk Cost, Bandwagon, Status Quo
- **Automation Analysis**: Identify automatable decisions
- **Pattern Analysis**: Decision clustering and outliers

### API Endpoints

```
POST /detect-bias          - Detect cognitive biases
POST /analyze-automation   - Find automation opportunities
POST /analyze-patterns     - Analyze decision patterns
GET  /health              - Health check
GET  /metrics             - Performance metrics
```

### Example: Bias Detection

```bash
curl -X POST http://localhost:8015/detect-bias \
  -H "Content-Type: application/json" \
  -d '{
    "decisions": [
      {
        "id": "DEC-001",
        "category": "PRICING",
        "userId": "user-123",
        "timestamp": "2025-01-01T10:00:00Z",
        "inputData": {"listPrice": 100},
        "outcome": 95,
        "confidence": 0.9,
        "timeToDecide": 15
      }
    ],
    "sensitivityLevel": 0.7
  }'
```

**Response**:
```json
{
  "alerts": [
    {
      "biasType": "ANCHORING",
      "severity": 0.75,
      "evidence": "PRICING clusters 8.2% around anchor $95.00",
      "recommendation": "Review PRICING independently",
      "estimatedImpact": 5000
    }
  ],
  "overallNoiseScore": 0.35,
  "consistencyScore": 0.65,
  "recommendations": ["Use structured frameworks with independent evaluations"]
}
```

## 5. Agent Orchestrator

### Features
- **Workflow Engine**: DAG-based task execution
- **Task Routing**: Smart routing to available agents
- **Health Monitoring**: Continuous agent health checks
- **Context Propagation**: Cross-agent data sharing
- **Failure Handling**: Automatic retries with exponential backoff

### Pre-built Workflows

| Workflow | Description | Agents Involved |
|----------|-------------|-----------------|
| `order_to_delivery` | End-to-end fulfillment | Demand → Inventory → Procurement → Logistics |
| `service_dispatch` | Field service dispatch | Field Service (schedule, route, predict) |
| `quality_release` | AI quality release | QA → Decision Noise |
| `demand_plan` | Demand planning cycle | Demand (train, forecast, promotion) |

### API Endpoints

```
GET  /agents                       - List all agents
GET  /agents/{type}                - Get agent details
POST /agents/toggle                - Enable/disable agent
POST /tasks/execute                - Execute single task
GET  /workflows/templates          - List workflow templates
POST /workflows/execute            - Execute workflow
GET  /workflows/executions         - List executions
GET  /workflows/executions/{id}    - Get execution details
POST /query                        - Cross-agent query
GET  /health                       - Health check
GET  /metrics                      - Orchestrator metrics
```

### Example: Execute Workflow

```bash
curl -X POST http://localhost:8020/workflows/execute \
  -H "Content-Type: application/json" \
  -d '{
    "tenant_id": "TENANT-001",
    "workflow_name": "demand_plan",
    "context": {
      "sku_id": "SKU-12345",
      "historical_data": [...]
    }
  }'
```

**Response**:
```json
{
  "execution_id": "exec-abc123",
  "workflow_name": "Demand Planning",
  "status": "completed",
  "tasks": [
    {"task_id": "train", "name": "Train Forecast Model", "status": "completed"},
    {"task_id": "forecast", "name": "Generate Forecast", "status": "completed"},
    {"task_id": "promo", "name": "Analyze Promotion Impact", "status": "completed"}
  ]
}
```

## Deployment

### Docker Compose

```yaml
version: '3.8'

services:
  logistics-agent:
    build: ./services/logistics-agent
    ports:
      - "8010:8010"
    environment:
      - LOG_LEVEL=INFO
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8010/health"]
      interval: 30s
      timeout: 10s
      retries: 3

  demand-agent:
    build: ./services/demand-agent
    ports:
      - "8011:8011"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8011/health"]

  field-service-agent:
    build: ./services/field-service-agent
    ports:
      - "8006:8006"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8006/health"]

  decision-noise-agent:
    build: ./services/decision-noise-agent
    ports:
      - "8015:8015"
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8015/health"]

  agent-orchestrator:
    build: ./apps/agent-orchestrator
    ports:
      - "8020:8020"
    depends_on:
      - logistics-agent
      - demand-agent
      - field-service-agent
      - decision-noise-agent
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8020/health"]
```

### Kubernetes

See [k8s/deployments/](../k8s/deployments/) for Kubernetes manifests.

## TypeScript Integration

### Backend Services

| Service | File | Description |
|---------|------|-------------|
| Logistics | `logisticsAgentService.ts` | Route optimization, carrier selection |
| Demand | `demandPlanningAgentService.ts` | Forecasting, promotion analysis |
| Field Service | `fieldServiceDispatchService.ts` | Dispatch optimization |
| Decision Noise | `decisionNoiseAgentService.ts` | Bias detection, automation |
| Orchestrator | `agentOrchestrator.ts` | Agent management, workflows |

### Example Usage

```typescript
import { LogisticsAgentService } from './services/logisticsAgentService';

const logistics = new LogisticsAgentService('http://localhost:8010');

// Optimize routes
const result = await logistics.optimizeRoutes({
  depot: { id: 'DEPOT-1', latitude: 40.7128, longitude: -74.0060 },
  shipments: [...],
  vehicleType: 'TRUCK'
});

console.log(`Optimized ${result.total_routes} routes, ${result.savings_vs_naive}% savings`);
```

## Monitoring

### Health Endpoints

Each agent exposes `/health` and `/metrics` endpoints:

```bash
# Check all agents
for port in 8006 8010 8011 8015 8020; do
  echo "Agent on port $port:"
  curl -s http://localhost:$port/health | jq
done
```

### Orchestrator Dashboard

The orchestrator provides aggregated metrics:

```bash
curl http://localhost:8020/metrics | jq
```

**Response**:
```json
{
  "agents": {
    "total": 10,
    "healthy": 8,
    "by_status": {"healthy": 8, "unhealthy": 2}
  },
  "workflows": {
    "total_executions": 156,
    "completed": 142,
    "failed": 14,
    "success_rate": 91.0
  }
}
```

## Performance Targets

| Agent | Metric | Target |
|-------|--------|--------|
| Logistics | Route optimization time | < 5s for 100 stops |
| Logistics | Cost savings | 30% reduction |
| Demand | Forecast MAPE | < 15% |
| Field Service | Dispatch decision | < 1s |
| Decision Noise | Bias detection | < 3s per 100 decisions |
| Orchestrator | Workflow latency | < 10s end-to-end |

## Troubleshooting

### Common Issues

1. **Agent Unhealthy**
   - Check agent logs: `docker logs <container>`
   - Verify port availability
   - Check dependencies (Redis, databases)

2. **Workflow Timeout**
   - Increase task timeout in workflow definition
   - Check agent health via orchestrator

3. **Low Forecast Accuracy**
   - Ensure sufficient historical data (min 2 years)
   - Retrain model with recent data
   - Check for data quality issues

### Logging

All agents use structured JSON logging:

```bash
# View logs
docker logs -f logistics-agent 2>&1 | jq

# Filter errors
docker logs logistics-agent 2>&1 | grep -i error
```

## Contributing

See [CONTRIBUTING.md](../CONTRIBUTING.md) for development guidelines.

## License

Proprietary - Daybooks Technologies Inc.
