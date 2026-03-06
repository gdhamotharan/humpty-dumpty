# Daybooks Platform API Documentation

**Version**: 1.0  
**Base URL**: `https://api.daybooks-platform.com`  
**Last Updated**: December 2025

---

## Table of Contents

1. [Authentication](#authentication)
2. [Error Handling](#error-handling)
3. [Rate Limiting](#rate-limiting)
4. [Core Modules](#core-modules)
   - [Warehouse Management](#warehouse-management)
   - [Procurement](#procurement)
   - [Sales & Distribution](#sales--distribution)
   - [Manufacturing](#manufacturing)
   - [Field Service](#field-service)
   - [Finance & Treasury](#finance--treasury)
5. [AI Agents](#ai-agents)
6. [Webhooks](#webhooks)
7. [WebSocket Events](#websocket-events)

---

## Authentication

All API requests require authentication using JWT tokens.

### Get Access Token

```http
POST /api/auth/login
Content-Type: application/json

{
  "email": "user@company.com",
  "password": "SecurePassword123!"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "refresh_token_here",
    "expiresIn": 86400,
    "user": {
      "id": "user_id",
      "email": "user@company.com",
      "tenantId": "tenant_id",
      "roles": ["ADMIN", "WAREHOUSE_MANAGER"]
    }
  }
}
```

### Using the Token

Include the token in the Authorization header:

```http
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
X-Tenant-ID: your_tenant_id
```

### Refresh Token

```http
POST /api/auth/refresh
Content-Type: application/json

{
  "refreshToken": "current_refresh_token"
}
```

---

## Error Handling

All errors follow a consistent format:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "quantity",
        "message": "Quantity must be greater than 0"
      }
    ],
    "requestId": "req_abc123"
  }
}
```

### Error Codes

| Code | HTTP Status | Description |
|------|-------------|-------------|
| `UNAUTHORIZED` | 401 | Invalid or expired token |
| `FORBIDDEN` | 403 | Insufficient permissions |
| `NOT_FOUND` | 404 | Resource not found |
| `VALIDATION_ERROR` | 400 | Invalid input data |
| `CONFLICT` | 409 | Resource already exists |
| `RATE_LIMITED` | 429 | Too many requests |
| `INTERNAL_ERROR` | 500 | Server error |

---

## Rate Limiting

- **Standard endpoints**: 100 requests per 15 minutes
- **Auth endpoints**: 5 requests per 15 minutes
- **Bulk operations**: 10 requests per hour

Rate limit headers are included in all responses:

```
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 95
X-RateLimit-Reset: 1640000000
```

---

## Core Modules

### Warehouse Management

#### Create Goods Receipt

```http
POST /api/receiving/receipts
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}
Content-Type: application/json

{
  "purchaseOrderId": "po_abc123",
  "receivingDock": "DOCK-01",
  "items": [
    {
      "materialId": "MAT-001",
      "quantityReceived": 100,
      "locationId": "LOC-A-01-01",
      "batchNumber": "BATCH-2025-001",
      "expiryDate": "2026-12-31"
    }
  ],
  "notes": "Received in good condition"
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "data": {
    "id": "gr_abc123",
    "grNumber": "GR-2025-00001",
    "purchaseOrderId": "po_abc123",
    "status": "COMPLETED",
    "receivedAt": "2025-12-25T10:30:00Z",
    "items": [
      {
        "materialId": "MAT-001",
        "quantityReceived": 100,
        "locationId": "LOC-A-01-01"
      }
    ]
  }
}
```

#### Create Pick List

```http
POST /api/picking/lists
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "salesOrderId": "so_abc123",
  "priority": "HIGH",
  "waveId": "wave_001"
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "data": {
    "id": "pl_abc123",
    "pickListNumber": "PL-2025-00001",
    "salesOrderId": "so_abc123",
    "status": "PENDING",
    "priority": "HIGH",
    "items": [
      {
        "lineItemId": "line_001",
        "productId": "PROD-001",
        "productName": "Widget A",
        "quantityToPick": 50,
        "locationId": "LOC-A-01-01",
        "zone": "A",
        "aisle": "01",
        "shelf": "01"
      }
    ],
    "estimatedPickTime": 15
  }
}
```

#### Complete Pick List

```http
POST /api/picking/lists/{pickListId}/complete
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "items": [
    {
      "lineItemId": "line_001",
      "quantityPicked": 50,
      "locationId": "LOC-A-01-01",
      "scannedBarcode": "1234567890123"
    }
  ],
  "completedBy": "user_001"
}
```

#### Cycle Count

```http
POST /api/cycle-count/counts
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "locationId": "LOC-A-01-01",
  "counts": [
    {
      "productId": "PROD-001",
      "systemQuantity": 100,
      "countedQuantity": 98,
      "varianceReason": "DAMAGE"
    }
  ]
}
```

---

### Procurement

#### Create Purchase Order

```http
POST /api/procurement/purchase-orders
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "vendorId": "vendor_001",
  "deliveryDate": "2026-01-15",
  "deliveryAddress": {
    "warehouseId": "wh_001"
  },
  "items": [
    {
      "materialId": "MAT-001",
      "quantity": 500,
      "unitPrice": 10.50,
      "uom": "EA"
    }
  ],
  "paymentTerms": "NET30",
  "notes": "Rush order for production"
}
```

**Response (201 Created):**
```json
{
  "success": true,
  "data": {
    "id": "po_abc123",
    "poNumber": "PO-2025-00001",
    "vendorId": "vendor_001",
    "vendorName": "Acme Supplies",
    "status": "DRAFT",
    "totalAmount": 5250.00,
    "currency": "USD",
    "items": [...],
    "createdAt": "2025-12-25T10:30:00Z"
  }
}
```

#### Approve Purchase Order

```http
POST /api/procurement/purchase-orders/{poId}/approve
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "approvalNotes": "Approved for Q1 inventory build"
}
```

---

### Sales & Distribution

#### Create Sales Order

```http
POST /api/sales/orders
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "customerId": "cust_001",
  "orderDate": "2025-12-25",
  "requestedDeliveryDate": "2025-12-28",
  "shippingAddress": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "postalCode": "94102",
    "country": "US"
  },
  "items": [
    {
      "productId": "PROD-001",
      "quantity": 50,
      "unitPrice": 25.00,
      "discount": 0
    }
  ],
  "paymentTerms": "NET30"
}
```

#### Check ATP (Available to Promise)

```http
GET /api/sales/atp?productId=PROD-001&quantity=50&requestedDate=2025-12-28
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "productId": "PROD-001",
    "requestedQuantity": 50,
    "availableQuantity": 200,
    "canFulfill": true,
    "earliestAvailableDate": "2025-12-26",
    "locations": [
      {
        "locationId": "LOC-A-01",
        "available": 150
      },
      {
        "locationId": "LOC-B-02",
        "available": 50
      }
    ]
  }
}
```

#### Create Shipment

```http
POST /api/warehouse/shipments
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "salesOrderId": "so_001",
  "carrierId": "FEDEX",
  "serviceCode": "GROUND",
  "packages": [
    {
      "weight": 25.5,
      "weightUnit": "LB",
      "dimensions": {
        "length": 20,
        "width": 15,
        "height": 10,
        "unit": "IN"
      },
      "items": [
        {
          "productId": "PROD-001",
          "quantity": 50
        }
      ]
    }
  ]
}
```

---

### Manufacturing

#### Create Work Order

```http
POST /api/mes/work-orders
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "productCode": "PROD-001",
  "productDescription": "Widget Assembly A",
  "quantity": 100,
  "plannedStartDate": "2025-12-26T08:00:00Z",
  "plannedEndDate": "2025-12-27T17:00:00Z",
  "priority": "HIGH",
  "bomId": "bom_001",
  "routingId": "routing_001"
}
```

#### Start Work Order

```http
POST /api/mes/work-orders/{workOrderId}/start
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "operatorId": "operator_001",
  "workCenterId": "WC-001"
}
```

#### Report Production Progress

```http
POST /api/mes/progress
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "workOrderId": "wo_001",
  "operatorId": "operator_001",
  "quantityProduced": 25,
  "quantityScrapped": 2,
  "scrapReason": "Material defect",
  "machineId": "MACHINE-01",
  "laborHours": 2.5
}
```

#### Report Downtime

```http
POST /api/mes/downtime
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "workCenterId": "WC-001",
  "workOrderId": "wo_001",
  "operatorId": "operator_001",
  "category": "BREAKDOWN",
  "reason": "Hydraulic pump failure",
  "startTime": "2025-12-25T14:30:00Z"
}
```

#### Get Shop Floor Dashboard

```http
GET /api/mes/dashboard
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "summary": {
      "totalWorkOrders": 24,
      "inProgressOrders": 8,
      "completedToday": 12,
      "behindSchedule": 2,
      "onTimeRate": 91.7
    },
    "workCenters": [
      {
        "workCenterId": "WC-001",
        "workCenterName": "CNC Mill 01",
        "status": "RUNNING",
        "currentWorkOrder": {
          "id": "wo_001",
          "workOrderNumber": "WO-2025-001",
          "productName": "Bracket A",
          "progress": 67
        },
        "oee": {
          "availability": 92,
          "performance": 88,
          "quality": 98,
          "overall": 79.4
        }
      }
    ],
    "alerts": [...],
    "kpis": {
      "overallOEE": 76.5,
      "productionYield": 94.2,
      "scrapRate": 3.1
    }
  }
}
```

---

### Field Service

#### Create Work Order

```http
POST /api/field-service/work-orders
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "customerId": "cust_001",
  "siteId": "site_001",
  "assetId": "asset_001",
  "problemDescription": "HVAC unit not cooling properly",
  "priority": "HIGH",
  "scheduledStart": "2025-12-26T09:00:00Z",
  "estimatedDuration": 120,
  "skillsRequired": ["HVAC", "ELECTRICAL"]
}
```

#### AI Dispatch Recommendation

```http
POST /api/field-service-ai/dispatch
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "workOrderId": "fswo_001",
  "constraints": {
    "maxTravelTime": 60,
    "preferredTimeWindow": {
      "start": "2025-12-26T09:00:00Z",
      "end": "2025-12-26T12:00:00Z"
    }
  }
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "recommendation": {
      "technicianId": "tech_001",
      "technicianName": "John Smith",
      "matchScore": 95,
      "reasoning": [
        "Required skills: HVAC (certified), ELECTRICAL (certified)",
        "Travel time: 25 minutes (under 60 min limit)",
        "Available in requested time window",
        "5+ years experience with this asset type"
      ],
      "estimatedArrival": "2025-12-26T09:25:00Z",
      "estimatedCompletion": "2025-12-26T11:25:00Z"
    },
    "alternatives": [
      {
        "technicianId": "tech_002",
        "technicianName": "Jane Doe",
        "matchScore": 82,
        "reasoning": ["Skills match", "Further travel distance"]
      }
    ]
  }
}
```

---

### Finance & Treasury

#### Create AP Invoice

```http
POST /api/finance/ap-invoices
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "vendorId": "vendor_001",
  "invoiceNumber": "VINV-12345",
  "invoiceDate": "2025-12-20",
  "dueDate": "2026-01-19",
  "purchaseOrderId": "po_001",
  "totalAmount": 5250.00,
  "currency": "USD",
  "lineItems": [
    {
      "description": "Raw Materials",
      "quantity": 500,
      "unitPrice": 10.50,
      "amount": 5250.00,
      "glAccount": "5000-100"
    }
  ]
}
```

#### Get 13-Week Cash Forecast

```http
GET /api/treasury/forecast/13-week
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "forecastId": "fc_001",
    "generatedAt": "2025-12-25T10:00:00Z",
    "method": "ML",
    "weeks": [
      {
        "weekNumber": 1,
        "weekStart": "2025-12-30",
        "openingBalance": 1500000,
        "projectedReceipts": 450000,
        "projectedDisbursements": 380000,
        "netCashFlow": 70000,
        "closingBalance": 1570000,
        "confidenceLow": 1520000,
        "confidenceHigh": 1620000
      },
      ...
    ],
    "summary": {
      "lowestBalance": 1200000,
      "lowestBalanceWeek": 8,
      "highestBalance": 1800000,
      "averageBalance": 1500000
    }
  }
}
```

#### Process Payment Batch (ACH)

```http
POST /api/treasury/payment-batches/{batchId}/submit
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "batchId": "batch_001",
    "status": "SUBMITTED",
    "submittedAt": "2025-12-25T15:00:00Z",
    "totalAmount": 125000.00,
    "paymentCount": 15,
    "achFileUrl": "/api/treasury/payment-batches/batch_001/ach-file"
  }
}
```

---

## AI Agents

### QA Auto-Approval

```http
POST /api/qa/ai-decision
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "inspectionId": "insp_001",
  "materialId": "MAT-001",
  "vendorId": "vendor_001",
  "measurements": [
    {
      "parameter": "Weight",
      "measured": 10.1,
      "specification": 10.0,
      "tolerancePlus": 0.5,
      "toleranceMinus": 0.5,
      "result": "PASS"
    }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "recommendation": "APPROVE",
    "confidence": 0.97,
    "autoApproved": true,
    "reasoning": [
      "All 5 measurements within specification",
      "Supplier pass rate: 98% (150 inspections)",
      "No critical parameters out of tolerance",
      "Material risk level: LOW"
    ],
    "mlFeatures": {
      "withinSpecRatio": 1.0,
      "supplierPassRate": 0.98,
      "avgDeviation": 0.02
    }
  }
}
```

### Route Optimization

```http
POST /api/field-service-ai/optimize-routes
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "depotLocation": {
    "latitude": 37.7749,
    "longitude": -122.4194
  },
  "deliveries": [
    {
      "id": "del_001",
      "destination": {
        "latitude": 37.8044,
        "longitude": -122.2712
      },
      "serviceTime": 30,
      "timeWindow": {
        "start": "2025-12-26T09:00:00Z",
        "end": "2025-12-26T12:00:00Z"
      }
    }
  ],
  "vehicles": [
    {
      "id": "vehicle_001",
      "capacity": 5000,
      "maxDrivingTime": 480
    }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "routes": [
      {
        "vehicleId": "vehicle_001",
        "stops": [
          {
            "deliveryId": "del_001",
            "arrivalTime": "2025-12-26T09:35:00Z",
            "departureTime": "2025-12-26T10:05:00Z",
            "sequence": 1
          }
        ],
        "totalDistance": 45.2,
        "totalDuration": 125,
        "totalCost": 85.50
      }
    ],
    "optimization": {
      "distanceSaved": 28.5,
      "timeSaved": 45,
      "costSaved": 42.75,
      "savingsPercent": 33.4
    }
  }
}
```

### Demand Forecast

```http
POST /api/demand-planning-ai/forecast
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "sku": "PROD-001",
  "historicalPeriods": 52,
  "forecastHorizon": 13,
  "method": "AUTO"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "sku": "PROD-001",
    "method": "HOLT_WINTERS",
    "accuracy": {
      "mape": 8.5,
      "rmse": 125
    },
    "forecast": [
      {
        "period": "2025-W52",
        "predicted": 1250,
        "lower": 1100,
        "upper": 1400,
        "confidence": 0.95
      },
      ...
    ],
    "seasonalityDetected": true,
    "trendDirection": "INCREASING"
  }
}
```

---

## Webhooks

### Register Webhook

```http
POST /api/webhooks
Authorization: Bearer {token}
X-Tenant-ID: {tenant_id}

{
  "url": "https://your-server.com/webhooks/daybooks",
  "events": [
    "order.created",
    "order.shipped",
    "inventory.low",
    "workorder.completed"
  ],
  "secret": "your_webhook_secret"
}
```

### Webhook Payload Example

```json
{
  "id": "evt_abc123",
  "event": "order.shipped",
  "timestamp": "2025-12-25T15:30:00Z",
  "tenantId": "tenant_001",
  "data": {
    "orderId": "so_001",
    "orderNumber": "SO-2025-00001",
    "shipmentId": "ship_001",
    "trackingNumber": "1Z999AA10123456784",
    "carrier": "UPS"
  }
}
```

### Webhook Events

| Event | Description |
|-------|-------------|
| `order.created` | Sales order created |
| `order.confirmed` | Sales order confirmed |
| `order.shipped` | Shipment created for order |
| `order.delivered` | Order marked as delivered |
| `inventory.low` | Stock below reorder point |
| `inventory.out` | Stock reached zero |
| `workorder.created` | Manufacturing work order created |
| `workorder.started` | Production started |
| `workorder.completed` | Work order completed |
| `payment.received` | Customer payment received |
| `payment.sent` | Vendor payment sent |

---

## WebSocket Events

### Connection

```javascript
const socket = io('wss://api.daybooks-platform.com', {
  auth: {
    token: 'your_jwt_token',
    tenantId: 'your_tenant_id'
  }
});
```

### Real-time Events

| Event | Description | Payload |
|-------|-------------|---------|
| `shopfloor:update` | Work center status change | `{ workCenterId, status, workOrderId }` |
| `inventory:change` | Inventory level change | `{ productId, locationId, quantity, change }` |
| `alert:new` | New alert created | `{ alertId, type, severity, message }` |
| `workorder:progress` | Production progress | `{ workOrderId, produced, total, percent }` |

---

## SDK Examples

### JavaScript/TypeScript

```typescript
import { DaybooksClient } from '@daybooks/sdk';

const client = new DaybooksClient({
  apiKey: 'your_api_key',
  tenantId: 'your_tenant_id',
  baseUrl: 'https://api.daybooks-platform.com'
});

// Create sales order
const order = await client.sales.createOrder({
  customerId: 'cust_001',
  items: [
    { productId: 'PROD-001', quantity: 50, unitPrice: 25.00 }
  ]
});

// Get AI recommendation
const dispatch = await client.ai.fieldService.recommend({
  workOrderId: 'fswo_001'
});
```

### Python

```python
from daybooks import DaybooksClient

client = DaybooksClient(
    api_key='your_api_key',
    tenant_id='your_tenant_id'
)

# Create work order
work_order = client.manufacturing.create_work_order(
    product_code='PROD-001',
    quantity=100,
    planned_start_date='2025-12-26T08:00:00Z'
)

# Get demand forecast
forecast = client.ai.demand.forecast(
    sku='PROD-001',
    horizon_weeks=13
)
```

---

## Support

- **Documentation Portal**: https://docs.daybooks-platform.com
- **API Status**: https://status.daybooks-platform.com
- **Support Email**: support@daybooks-platform.com
- **Developer Discord**: https://discord.gg/daybooks-dev
