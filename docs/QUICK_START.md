# Daybooks AI Services - Quick Start Guide

## Getting Started in 5 Minutes

### Step 1: Get Your API Token

```bash
curl -X POST https://api.daybooks.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "your-email@company.com",
    "password": "your-password",
    "tenantId": "your-tenant-id"
  }'
```

Save the returned token:
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

### Step 2: Generate Your First Label

```bash
curl -X POST https://api.daybooks.com/ai/print-server/generate \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "template": "product_label",
    "format": "zpl",
    "data": {
      "sku": "WIDGET-001",
      "name": "Premium Widget",
      "barcode": "123456789012",
      "quantity": 50,
      "location": "A-12"
    }
  }'
```

### Step 3: Create a QA Inspection

```bash
curl -X POST https://api.daybooks.com/ai/qa-agent/inspection/create \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "batch_id": "BATCH-001",
    "product_sku": "WIDGET-001",
    "quantity": 100,
    "inspection_type": "incoming"
  }'
```

### Step 4: Get Inventory Forecast

```bash
curl -X GET "https://api.daybooks.com/ai/inventory-agent/forecast?sku=WIDGET-001&horizon=30" \
  -H "Authorization: Bearer YOUR_TOKEN"
```

## Common Use Cases

### 1. Print Labels for Incoming Shipment

```python
import requests

# Setup
API_BASE = "https://api.daybooks.com"
TOKEN = "your-token"
headers = {"Authorization": f"Bearer {TOKEN}", "Content-Type": "application/json"}

# Generate labels for each item
items = [
    {"sku": "WIDGET-001", "quantity": 100, "location": "A-12"},
    {"sku": "WIDGET-002", "quantity": 50, "location": "A-13"}
]

for item in items:
    response = requests.post(
        f"{API_BASE}/ai/print-server/generate",
        json={
            "template": "product_label",
            "format": "zpl",
            "data": {
                "sku": item["sku"],
                "name": f"Product {item['sku']}",
                "barcode": item["sku"],
                "quantity": item["quantity"],
                "location": item["location"]
            }
        },
        headers=headers
    )
    print(f"Label generated for {item['sku']}: {response.status_code}")
```

### 2. Complete QA Workflow

```python
# Create inspection
inspection_response = requests.post(
    f"{API_BASE}/ai/qa-agent/inspection/create",
    json={
        "batch_id": "BATCH-20260108-001",
        "product_sku": "WIDGET-001",
        "quantity": 100,
        "inspection_type": "incoming"
    },
    headers=headers
)

inspection_id = inspection_response.json()["inspection_id"]

# Perform inspection...
# Then submit results
results_response = requests.post(
    f"{API_BASE}/ai/qa-agent/inspection/{inspection_id}/submit",
    json={
        "results": {
            "passed": 98,
            "failed": 2,
            "defects": [{"type": "scratch", "severity": "minor", "count": 2}]
        },
        "notes": "Minor defects within tolerance",
        "inspector_id": "USER-123"
    },
    headers=headers
)
```

### 3. Production Scheduling

```python
# Schedule production order
schedule_response = requests.post(
    f"{API_BASE}/ai/production-agent/schedule",
    json={
        "order_id": "PO-20260108-001",
        "product_sku": "WIDGET-001",
        "quantity": 500,
        "due_date": "2026-01-15",
        "priority": "high"
    },
    headers=headers
)

schedule = schedule_response.json()
print(f"Scheduled: {schedule['scheduled_start']} to {schedule['scheduled_end']}")
```

### 4. Inventory Optimization

```python
# Get forecast
forecast_response = requests.get(
    f"{API_BASE}/ai/inventory-agent/forecast",
    params={"sku": "WIDGET-001", "horizon": 30},
    headers=headers
)

forecast = forecast_response.json()
print(f"Current stock: {forecast['current_stock']}")
print(f"Reorder point: {forecast['recommendations']['reorder_point']}")

# Get alerts
alerts_response = requests.get(
    f"{API_BASE}/ai/inventory-agent/alerts",
    headers=headers
)

for alert in alerts_response.json()["alerts"]:
    print(f"Alert: {alert['sku']} - {alert['alert_type']}")
```

## Environment Setup

### Python

```bash
pip install requests
```

```python
import requests
import os

# Store token in environment variable
TOKEN = os.getenv("DAYBOOKS_API_TOKEN")
API_BASE = "https://api.daybooks.com"

headers = {
    "Authorization": f"Bearer {TOKEN}",
    "Content-Type": "application/json"
}
```

### Node.js/TypeScript

```bash
npm install node-fetch
# or
npm install axios
```

```typescript
import fetch from 'node-fetch';

const TOKEN = process.env.DAYBOOKS_API_TOKEN;
const API_BASE = 'https://api.daybooks.com';

const headers = {
  'Authorization': `Bearer ${TOKEN}`,
  'Content-Type': 'application/json'
};

async function callAPI(endpoint: string, options: any = {}) {
  const response = await fetch(`${API_BASE}${endpoint}`, {
    ...options,
    headers
  });
  return response.json();
}
```

## Testing

### Health Check All Services

```bash
#!/bin/bash

TOKEN="your-token-here"
SERVICES=("print-server" "qa-agent" "production-agent" "inventory-agent" "orchestrator")

for service in "${SERVICES[@]}"; do
  echo "Checking $service..."
  curl -s "https://api.daybooks.com/ai/$service/health" \
    -H "Authorization: Bearer $TOKEN" | jq .
done
```

## Troubleshooting

### Issue: 401 Unauthorized

**Solution**: Token expired or invalid. Get a new token:
```bash
curl -X POST https://api.daybooks.com/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email": "...", "password": "...", "tenantId": "..."}'
```

### Issue: 429 Rate Limit Exceeded

**Solution**: Wait for rate limit reset (check `X-RateLimit-Reset` header) or:
- Batch requests together
- Implement exponential backoff
- Contact support for increased limits

### Issue: 500 Service Error

**Solution**: Check service health:
```bash
curl https://api.daybooks.com/ai/SERVICE_NAME/health \
  -H "Authorization: Bearer TOKEN"
```

If service is down, check status page: https://status.daybooks.com

## Next Steps

1. **Read Full Documentation**: [AI_SERVICES_GUIDE.md](./AI_SERVICES_GUIDE.md)
2. **Explore API Reference**: https://api.daybooks.com/docs
3. **Join Community**: https://community.daybooks.com
4. **Get Support**: support@daybooks.com

## Production Checklist

Before going live:

- [ ] Secure API tokens (use environment variables, never commit)
- [ ] Implement error handling and retries
- [ ] Set up monitoring and alerts
- [ ] Test rate limits under load
- [ ] Configure webhooks for async operations
- [ ] Review security best practices
- [ ] Set up backup authentication methods
- [ ] Configure logging and audit trails
