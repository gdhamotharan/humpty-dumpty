# Daybooks AI Services - Complete Guide

## Overview

The Daybooks platform includes 5 specialized AI microservices for manufacturing operations:

1. **Print Server** - Label and document generation with multiple format support (ZPL, PDF, PNG)
2. **QA Agent** - Quality assurance automation and inspection workflows
3. **Production Agent** - Production scheduling and order management
4. **Inventory Agent** - Intelligent inventory optimization with demand forecasting
5. **Agent Orchestrator** - Multi-agent coordination and workflow orchestration

## Service Architecture

### Deployment Details

All AI services are deployed in the `daybooks` Kubernetes namespace:

| Service | Internal Endpoint | Port | Replicas | Status |
|---------|------------------|------|----------|--------|
| Print Server | `print-server.daybooks.svc.cluster.local` | 8085 | 1 | ✅ Running |
| QA Agent | `qa-agent.daybooks.svc.cluster.local` | 8090 | 2 | ✅ Running |
| Production Agent | `production-agent.daybooks.svc.cluster.local` | 8087 | 2 | ✅ Running |
| Inventory Agent | `inventory-agent.daybooks.svc.cluster.local` | 8086 | 2 | ✅ Running |
| Agent Orchestrator | `agent-orchestrator.daybooks.svc.cluster.local` | 8088 | 2 | 🔧 Deploying |

### External Access

All AI services are accessible via the API gateway:

**Base URL**: `https://api.daybooks.com/ai/`

**Authentication**: All requests require a valid JWT token in the Authorization header.

---

## 1. Print Server API

**Base Path**: `/ai/print-server`

### Endpoints

#### Generate Label
```http
POST /ai/print-server/generate
Content-Type: application/json
Authorization: Bearer <token>

{
  "template": "product_label",
  "format": "zpl",
  "data": {
    "sku": "PROD-12345",
    "name": "Widget A",
    "barcode": "123456789012",
    "quantity": 100,
    "location": "A-01-03"
  }
}
```

**Response**:
```json
{
  "status": "success",
  "format": "zpl",
  "content": "^XA^FO50,50^A0N,50,50^FDWidget A^FS...",
  "template": "product_label"
}
```

#### Supported Formats

- `zpl` - Zebra Programming Language (for Zebra printers)
- `pdf` - PDF document
- `png` - PNG image
- `json` - Structured data output

#### Available Templates

1. **product_label** - Standard product identification label
   - Fields: sku, name, barcode, quantity, location

2. **shipping_label** - Shipping/logistics label
   - Fields: tracking_number, destination, weight, carrier, ship_date

3. **qr_code** - QR code generation
   - Fields: data, size (optional)

4. **batch_label** - Manufacturing batch label
   - Fields: batch_id, product, quantity, production_date, expiry_date

### Example Usage

#### Python Client
```python
import requests

API_BASE = "https://api.daybooks.com/ai/print-server"
TOKEN = "your-jwt-token"

headers = {
    "Authorization": f"Bearer {TOKEN}",
    "Content-Type": "application/json"
}

# Generate ZPL label
payload = {
    "template": "product_label",
    "format": "zpl",
    "data": {
        "sku": "WIDGET-001",
        "name": "Premium Widget",
        "barcode": "123456789012",
        "quantity": 50,
        "location": "WAREHOUSE-A-12"
    }
}

response = requests.post(
    f"{API_BASE}/generate",
    json=payload,
    headers=headers
)

if response.status_code == 200:
    zpl_output = response.json()["content"]
    # Send to printer or save to file
    print(zpl_output)
```

#### JavaScript/TypeScript Client
```typescript
const API_BASE = 'https://api.daybooks.com/ai/print-server';
const TOKEN = 'your-jwt-token';

async function generateLabel(data: any) {
  const response = await fetch(`${API_BASE}/generate`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${TOKEN}`,
      'Content-Type': 'application/json'
    },
    body: JSON.stringify({
      template: 'product_label',
      format: 'pdf',
      data: data
    })
  });

  return await response.json();
}

// Usage
const label = await generateLabel({
  sku: 'WIDGET-001',
  name: 'Premium Widget',
  barcode: '123456789012',
  quantity: 50,
  location: 'WAREHOUSE-A-12'
});
```

---

## 2. QA Agent API

**Base Path**: `/ai/qa-agent`

### Endpoints

#### Create Inspection
```http
POST /ai/qa-agent/inspection/create
Content-Type: application/json
Authorization: Bearer <token>

{
  "batch_id": "BATCH-20260108-001",
  "product_sku": "WIDGET-001",
  "quantity": 100,
  "inspection_type": "incoming",
  "criteria": {
    "visual": true,
    "dimensional": true,
    "functional": false
  }
}
```

**Response**:
```json
{
  "inspection_id": "INS-20260108-001",
  "status": "pending",
  "batch_id": "BATCH-20260108-001",
  "created_at": "2026-01-08T14:30:00Z",
  "checklist": [
    {
      "item": "Visual inspection for defects",
      "required": true,
      "status": "pending"
    },
    {
      "item": "Dimensional accuracy check",
      "required": true,
      "status": "pending"
    }
  ]
}
```

#### Submit Inspection Results
```http
POST /ai/qa-agent/inspection/{inspection_id}/submit
Content-Type: application/json
Authorization: Bearer <token>

{
  "results": {
    "passed": 98,
    "failed": 2,
    "defects": [
      {
        "type": "scratch",
        "severity": "minor",
        "count": 2
      }
    ]
  },
  "notes": "Minor surface defects within tolerance",
  "inspector_id": "USER-123"
}
```

#### Get Inspection Status
```http
GET /ai/qa-agent/inspection/{inspection_id}
Authorization: Bearer <token>
```

### Inspection Types

- `incoming` - Incoming material inspection
- `in_process` - In-process quality check
- `final` - Final product inspection
- `random` - Random sampling inspection

---

## 3. Production Agent API

**Base Path**: `/ai/production-agent`

### Endpoints

#### Schedule Production Order
```http
POST /ai/production-agent/schedule
Content-Type: application/json
Authorization: Bearer <token>

{
  "order_id": "PO-20260108-001",
  "product_sku": "WIDGET-001",
  "quantity": 500,
  "due_date": "2026-01-15",
  "priority": "high"
}
```

**Response**:
```json
{
  "schedule_id": "SCH-20260108-001",
  "order_id": "PO-20260108-001",
  "scheduled_start": "2026-01-09T08:00:00Z",
  "scheduled_end": "2026-01-12T17:00:00Z",
  "resource_allocation": {
    "workstation": "WS-A-01",
    "operators": 2,
    "estimated_hours": 32
  },
  "status": "scheduled"
}
```

#### Get Production Status
```http
GET /ai/production-agent/order/{order_id}/status
Authorization: Bearer <token>
```

#### Update Production Progress
```http
POST /ai/production-agent/order/{order_id}/progress
Content-Type: application/json
Authorization: Bearer <token>

{
  "completed_quantity": 250,
  "in_progress_quantity": 50,
  "rejected_quantity": 5,
  "notes": "Production running smoothly"
}
```

---

## 4. Inventory Agent API

**Base Path**: `/ai/inventory-agent`

### Endpoints

#### Get Inventory Forecast
```http
GET /ai/inventory-agent/forecast
Authorization: Bearer <token>
Query Parameters:
  - sku: Product SKU (required)
  - horizon: Forecast days (default: 30)
  - confidence: Confidence level (default: 0.95)
```

**Response**:
```json
{
  "sku": "WIDGET-001",
  "current_stock": 450,
  "forecast": [
    {
      "date": "2026-01-09",
      "predicted_demand": 25,
      "confidence_interval": {
        "lower": 20,
        "upper": 30
      }
    },
    {
      "date": "2026-01-10",
      "predicted_demand": 28,
      "confidence_interval": {
        "lower": 23,
        "upper": 33
      }
    }
  ],
  "recommendations": {
    "reorder_point": 200,
    "optimal_order_quantity": 300,
    "suggested_reorder_date": "2026-01-15"
  }
}
```

#### Optimize Stock Levels
```http
POST /ai/inventory-agent/optimize
Content-Type: application/json
Authorization: Bearer <token>

{
  "sku": "WIDGET-001",
  "constraints": {
    "max_storage_capacity": 1000,
    "service_level": 0.95,
    "lead_time_days": 7
  }
}
```

#### Get Stock Alerts
```http
GET /ai/inventory-agent/alerts
Authorization: Bearer <token>
```

**Response**:
```json
{
  "alerts": [
    {
      "sku": "WIDGET-001",
      "alert_type": "low_stock",
      "current_stock": 45,
      "threshold": 100,
      "severity": "high",
      "recommendation": "Immediate reorder required"
    },
    {
      "sku": "WIDGET-002",
      "alert_type": "overstock",
      "current_stock": 850,
      "optimal_stock": 500,
      "severity": "medium",
      "recommendation": "Consider reducing next order"
    }
  ]
}
```

---

## 5. Agent Orchestrator API

**Base Path**: `/ai/orchestrator`

The Agent Orchestrator coordinates multiple AI agents for complex workflows.

### Endpoints

#### Create Workflow
```http
POST /ai/orchestrator/workflow/create
Content-Type: application/json
Authorization: Bearer <token>

{
  "workflow_type": "order_fulfillment",
  "parameters": {
    "order_id": "ORD-20260108-001",
    "items": [
      {
        "sku": "WIDGET-001",
        "quantity": 100
      }
    ]
  }
}
```

**Response**:
```json
{
  "workflow_id": "WF-20260108-001",
  "status": "running",
  "agents_involved": [
    "inventory-agent-01",
    "production-agent-01",
    "qa-agent-01"
  ],
  "created_at": "2026-01-08T14:30:00Z"
}
```

#### Get Workflow Status
```http
GET /ai/orchestrator/workflow/{workflow_id}
Authorization: Bearer <token>
```

#### Available Workflow Types

1. **order_fulfillment** - Complete order processing workflow
2. **production_planning** - Production scheduling and resource allocation
3. **inventory_optimization** - Multi-product inventory optimization
4. **quality_assurance** - End-to-end quality workflow

---

## Authentication

All AI service endpoints require JWT authentication.

### Get Access Token

```http
POST https://api.daybooks.com/api/auth/login
Content-Type: application/json

{
  "email": "user@company.com",
  "password": "your-password",
  "tenantId": "your-tenant-id"
}
```

**Response**:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
  "user": {
    "id": "user-123",
    "email": "user@company.com",
    "role": "operator"
  }
}
```

### Using the Token

Include the token in all AI service requests:

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
```

---

## Error Handling

All services return standardized error responses:

```json
{
  "error": {
    "code": "INVALID_REQUEST",
    "message": "Missing required field: sku",
    "details": {
      "field": "sku",
      "requirement": "required"
    }
  }
}
```

### Common Error Codes

- `INVALID_REQUEST` - Malformed request or missing required fields
- `UNAUTHORIZED` - Invalid or expired token
- `FORBIDDEN` - Insufficient permissions
- `NOT_FOUND` - Resource not found
- `SERVICE_ERROR` - Internal service error
- `RATE_LIMIT_EXCEEDED` - Too many requests

---

## Rate Limits

AI services have the following rate limits:

| Service | Requests per Minute | Burst Limit |
|---------|-------------------|-------------|
| Print Server | 100 | 150 |
| QA Agent | 50 | 75 |
| Production Agent | 50 | 75 |
| Inventory Agent | 30 | 50 |
| Agent Orchestrator | 20 | 30 |

Rate limit headers are included in responses:
```http
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1641654000
```

---

## Monitoring and Health

### Health Check Endpoints

Each service provides a health endpoint:

```http
GET /ai/{service}/health
```

**Response**:
```json
{
  "status": "healthy",
  "service": "print-server",
  "timestamp": "2026-01-08T14:30:00Z",
  "version": "1.0.0"
}
```

### Metrics

Prometheus metrics are exposed at `/metrics` on each service for monitoring:

- Request rate and latency
- Error rates
- Agent performance metrics
- Resource utilization

### Grafana Dashboards

Access monitoring dashboards:
- **URL**: `http://grafana.monitoring.svc.cluster.local:3000`
- **Username**: `admin`
- **Password**: `admin123`

---

## SDK Examples

### Python SDK

```python
from typing import Dict, Any
import requests

class DaybooksAIClient:
    def __init__(self, base_url: str, token: str):
        self.base_url = base_url
        self.headers = {
            "Authorization": f"Bearer {token}",
            "Content-Type": "application/json"
        }

    def generate_label(self, template: str, format: str, data: Dict[str, Any]) -> Dict[str, Any]:
        """Generate a label using Print Server"""
        response = requests.post(
            f"{self.base_url}/ai/print-server/generate",
            json={
                "template": template,
                "format": format,
                "data": data
            },
            headers=self.headers
        )
        response.raise_for_status()
        return response.json()

    def create_inspection(self, batch_id: str, product_sku: str, quantity: int) -> Dict[str, Any]:
        """Create QA inspection"""
        response = requests.post(
            f"{self.base_url}/ai/qa-agent/inspection/create",
            json={
                "batch_id": batch_id,
                "product_sku": product_sku,
                "quantity": quantity,
                "inspection_type": "incoming"
            },
            headers=self.headers
        )
        response.raise_for_status()
        return response.json()

    def get_inventory_forecast(self, sku: str, horizon: int = 30) -> Dict[str, Any]:
        """Get inventory demand forecast"""
        response = requests.get(
            f"{self.base_url}/ai/inventory-agent/forecast",
            params={"sku": sku, "horizon": horizon},
            headers=self.headers
        )
        response.raise_for_status()
        return response.json()

# Usage
client = DaybooksAIClient(
    base_url="https://api.daybooks.com",
    token="your-jwt-token"
)

# Generate label
label = client.generate_label(
    template="product_label",
    format="zpl",
    data={
        "sku": "WIDGET-001",
        "name": "Premium Widget",
        "barcode": "123456789012",
        "quantity": 50,
        "location": "A-12"
    }
)

# Create inspection
inspection = client.create_inspection(
    batch_id="BATCH-001",
    product_sku="WIDGET-001",
    quantity=100
)

# Get forecast
forecast = client.get_inventory_forecast(
    sku="WIDGET-001",
    horizon=30
)
```

### TypeScript SDK

```typescript
interface LabelData {
  sku: string;
  name: string;
  barcode: string;
  quantity: number;
  location: string;
}

class DaybooksAIClient {
  private baseUrl: string;
  private token: string;

  constructor(baseUrl: string, token: string) {
    this.baseUrl = baseUrl;
    this.token = token;
  }

  private async request(endpoint: string, options: RequestInit = {}) {
    const response = await fetch(`${this.baseUrl}${endpoint}`, {
      ...options,
      headers: {
        'Authorization': `Bearer ${this.token}`,
        'Content-Type': 'application/json',
        ...options.headers
      }
    });

    if (!response.ok) {
      throw new Error(`API error: ${response.statusText}`);
    }

    return response.json();
  }

  async generateLabel(template: string, format: string, data: LabelData) {
    return this.request('/ai/print-server/generate', {
      method: 'POST',
      body: JSON.stringify({ template, format, data })
    });
  }

  async createInspection(batchId: string, productSku: string, quantity: number) {
    return this.request('/ai/qa-agent/inspection/create', {
      method: 'POST',
      body: JSON.stringify({
        batch_id: batchId,
        product_sku: productSku,
        quantity,
        inspection_type: 'incoming'
      })
    });
  }

  async getInventoryForecast(sku: string, horizon: number = 30) {
    return this.request(`/ai/inventory-agent/forecast?sku=${sku}&horizon=${horizon}`);
  }
}

// Usage
const client = new DaybooksAIClient(
  'https://api.daybooks.com',
  'your-jwt-token'
);

const label = await client.generateLabel('product_label', 'zpl', {
  sku: 'WIDGET-001',
  name: 'Premium Widget',
  barcode: '123456789012',
  quantity: 50,
  location: 'A-12'
});
```

---

## Support

For issues or questions:
- **Documentation**: https://docs.daybooks.com
- **API Status**: https://status.daybooks.com
- **Support Email**: support@daybooks.com
- **GitHub Issues**: https://github.com/daybooks/platform/issues
