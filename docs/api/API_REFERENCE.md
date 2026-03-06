# Daybooks Enterprise Platform - API Reference

**Version**: 2.0  
**Base URL**: `https://api.daybooks.ai/api/v1`  
**Authentication**: Bearer Token (JWT)

---

## Table of Contents

1. [Authentication](#authentication)
2. [Core Modules](#core-modules)
3. [Operations](#operations)
4. [Finance & Treasury](#finance--treasury)
5. [Human Capital](#human-capital)
6. [Supply Chain](#supply-chain)
7. [Field Service](#field-service)
8. [QA & Compliance](#qa--compliance)
9. [AI Agents](#ai-agents)
10. [Webhooks](#webhooks)

---

## Authentication

### Login

```http
POST /auth/login
Content-Type: application/json

{
  "email": "user@company.com",
  "password": "secret",
  "mfaCode": "123456"  // Optional, required if MFA enabled
}
```

**Response** (200 OK):
```json
{
  "accessToken": "eyJhbGciOiJSUzI1NiIs...",
  "refreshToken": "dGhpcyBpcyBhIHJlZnJl...",
  "expiresIn": 900,
  "user": {
    "id": "usr_123",
    "email": "user@company.com",
    "name": "John Doe",
    "role": "admin"
  }
}
```

### Refresh Token

```http
POST /auth/refresh
Content-Type: application/json

{
  "refreshToken": "dGhpcyBpcyBhIHJlZnJl..."
}
```

### All Authenticated Requests

```http
Authorization: Bearer eyJhbGciOiJSUzI1NiIs...
X-Tenant-ID: tenant_123
X-Request-ID: req_abc123
```

---

## Core Modules

### Organizations

#### List Organizations
```http
GET /organizations?page=1&limit=20&search=Acme
```

#### Create Organization
```http
POST /organizations
Content-Type: application/json

{
  "name": "Acme Corporation",
  "domain": "acme.com",
  "tier": "enterprise",
  "settings": {
    "timezone": "America/New_York",
    "locale": "en-US",
    "currency": "USD"
  }
}
```

### Users

#### List Users
```http
GET /users?role=admin&status=active&page=1&limit=20
```

#### Create User
```http
POST /users
Content-Type: application/json

{
  "email": "newuser@company.com",
  "firstName": "Jane",
  "lastName": "Smith",
  "role": "manager",
  "department": "Operations"
}
```

#### Update User
```http
PATCH /users/:id
Content-Type: application/json

{
  "role": "admin",
  "status": "active"
}
```

---

## Operations

### Inventory

#### Get Inventory Balance
```http
GET /inventory/balances?locationId=loc_123&productId=prod_456
```

**Response**:
```json
{
  "data": [{
    "productId": "prod_456",
    "productName": "Widget A",
    "locationId": "loc_123",
    "locationName": "Warehouse 1",
    "quantityOnHand": 1500,
    "quantityReserved": 200,
    "quantityAvailable": 1300,
    "unitOfMeasure": "EA",
    "lastCountDate": "2025-01-10T08:00:00Z"
  }]
}
```

#### Record Inventory Transaction
```http
POST /inventory/transactions
Content-Type: application/json

{
  "type": "RECEIPT",
  "productId": "prod_456",
  "locationId": "loc_123",
  "quantity": 100,
  "unitCost": 25.50,
  "referenceType": "PO",
  "referenceId": "po_789",
  "lotNumber": "LOT2025-001",
  "expiryDate": "2026-01-15"
}
```

### Sales Orders

#### Create Sales Order
```http
POST /sales-orders
Content-Type: application/json

{
  "customerId": "cust_123",
  "orderDate": "2025-01-15",
  "requestedDeliveryDate": "2025-01-20",
  "shippingMethod": "GROUND",
  "lines": [
    {
      "productId": "prod_456",
      "quantity": 10,
      "unitPrice": 99.99,
      "discount": 5
    }
  ]
}
```

#### Update Order Status
```http
PATCH /sales-orders/:id/status
Content-Type: application/json

{
  "status": "CONFIRMED",
  "notes": "Order confirmed by customer"
}
```

### Purchase Orders

#### Create Purchase Order
```http
POST /purchase-orders
Content-Type: application/json

{
  "vendorId": "vend_123",
  "orderDate": "2025-01-15",
  "expectedDelivery": "2025-01-25",
  "lines": [
    {
      "productId": "prod_456",
      "quantity": 500,
      "unitPrice": 22.00
    }
  ]
}
```

#### Record Goods Receipt
```http
POST /purchase-orders/:id/receipts
Content-Type: application/json

{
  "receiptDate": "2025-01-25",
  "lines": [
    {
      "lineId": "line_123",
      "quantityReceived": 500,
      "lotNumber": "LOT2025-001"
    }
  ]
}
```

---

## Finance & Treasury

### General Ledger

#### Post Journal Entry
```http
POST /finance/journal-entries
Content-Type: application/json

{
  "entryDate": "2025-01-15",
  "reference": "INV-2025-001",
  "description": "Record customer invoice",
  "lines": [
    {
      "accountId": "1100",
      "debit": 1000.00,
      "credit": 0
    },
    {
      "accountId": "4000",
      "debit": 0,
      "credit": 1000.00
    }
  ]
}
```

### Accounts Payable

#### Create AP Invoice
```http
POST /finance/ap-invoices
Content-Type: application/json

{
  "vendorId": "vend_123",
  "invoiceNumber": "VINV-12345",
  "invoiceDate": "2025-01-15",
  "dueDate": "2025-02-14",
  "purchaseOrderId": "po_789",
  "amount": 11000.00,
  "currency": "USD"
}
```

#### Three-Way Match
```http
POST /finance/ap-invoices/:id/match
Content-Type: application/json

{
  "purchaseOrderId": "po_789",
  "goodsReceiptId": "gr_456"
}
```

### Treasury

#### Get Cash Position
```http
GET /treasury/cash-positions?date=2025-01-15
```

**Response**:
```json
{
  "data": {
    "date": "2025-01-15",
    "totalBalance": 5250000.00,
    "currency": "USD",
    "accounts": [
      {
        "accountId": "bank_001",
        "accountName": "Operating Account",
        "bank": "Chase",
        "balance": 3500000.00,
        "availableBalance": 3450000.00
      }
    ]
  }
}
```

#### Generate 13-Week Forecast
```http
POST /treasury/forecast/13-week
Content-Type: application/json

{
  "method": "ML",
  "scenario": "BASE",
  "startDate": "2025-01-20"
}
```

---

## Human Capital

### Employees

#### List Employees
```http
GET /hcm/employees?department=Engineering&status=active&page=1&limit=50
```

#### Create Employee
```http
POST /hcm/employees
Content-Type: application/json

{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@company.com",
  "department": "Engineering",
  "position": "Software Engineer",
  "hireDate": "2025-01-15",
  "salary": 120000,
  "currency": "USD"
}
```

### Time & Attendance

#### Submit Timesheet
```http
POST /hcm/timesheets
Content-Type: application/json

{
  "employeeId": "emp_123",
  "periodStart": "2025-01-06",
  "periodEnd": "2025-01-12",
  "entries": [
    {
      "date": "2025-01-06",
      "regularHours": 8,
      "overtimeHours": 0,
      "projectCode": "PRJ-001"
    }
  ]
}
```

### Recruiting

#### Create Job Requisition
```http
POST /hcm/requisitions
Content-Type: application/json

{
  "title": "Senior Software Engineer",
  "department": "Engineering",
  "location": "San Francisco",
  "salaryMin": 150000,
  "salaryMax": 200000,
  "description": "...",
  "requirements": ["5+ years experience", "Python", "React"]
}
```

---

## Supply Chain

### Demand Planning

#### Get Demand Forecast
```http
GET /scm/demand-forecasts?productId=prod_456&period=monthly&horizon=12
```

#### Generate AI Forecast
```http
POST /scm/demand-forecasts/generate
Content-Type: application/json

{
  "productIds": ["prod_456", "prod_789"],
  "method": "ML_ENSEMBLE",
  "horizon": 12,
  "granularity": "WEEKLY"
}
```

### Production Planning

#### Run MRP
```http
POST /scm/mrp/run
Content-Type: application/json

{
  "planningHorizon": 90,
  "products": ["prod_456"],
  "plants": ["plant_001"],
  "includeSubassemblies": true
}
```

**Response**:
```json
{
  "data": {
    "runId": "mrp_20250115_001",
    "status": "COMPLETED",
    "plannedOrders": [
      {
        "productId": "prod_456",
        "quantity": 500,
        "startDate": "2025-01-25",
        "dueDate": "2025-01-30",
        "type": "PRODUCTION"
      }
    ],
    "shortages": [],
    "recommendations": []
  }
}
```

### ATP/CTP Check

#### Check Available to Promise
```http
POST /scm/atp/check
Content-Type: application/json

{
  "productId": "prod_456",
  "quantity": 100,
  "requestedDate": "2025-01-25",
  "locationId": "loc_123"
}
```

**Response**:
```json
{
  "data": {
    "available": true,
    "confirmedDate": "2025-01-25",
    "confirmedQuantity": 100,
    "sources": [
      {
        "type": "INVENTORY",
        "locationId": "loc_123",
        "quantity": 75
      },
      {
        "type": "INCOMING_PO",
        "referenceId": "po_789",
        "quantity": 25,
        "arrivalDate": "2025-01-22"
      }
    ]
  }
}
```

---

## Field Service

### Work Orders

#### List Work Orders
```http
GET /field-service/work-orders?technicianId=tech_123&date=2025-01-15&status=ASSIGNED
```

#### Create Work Order
```http
POST /field-service/work-orders
Content-Type: application/json

{
  "customerId": "cust_123",
  "siteId": "site_456",
  "workType": "REPAIR",
  "priority": "HIGH",
  "scheduledStartTime": "2025-01-15T09:00:00Z",
  "scheduledEndTime": "2025-01-15T11:00:00Z",
  "description": "HVAC unit not cooling",
  "assetId": "asset_789"
}
```

#### Update Work Order Status
```http
PATCH /field-service/work-orders/:id/status
Content-Type: application/json

{
  "status": "EN_ROUTE",
  "location": {
    "latitude": 37.7749,
    "longitude": -122.4194
  }
}
```

#### Complete Work Order
```http
POST /field-service/work-orders/:id/complete
Content-Type: application/json

{
  "actualEndTime": "2025-01-15T10:45:00Z",
  "resolutionNotes": "Replaced compressor unit",
  "customerSignature": "base64_encoded_signature",
  "partsUsed": [
    {
      "partId": "part_123",
      "quantity": 1,
      "unitCost": 350.00
    }
  ],
  "laborTime": {
    "hours": 1.75,
    "type": "REGULAR"
  }
}
```

### Technician Tracking

#### Update Technician Location
```http
POST /field-service/technicians/:id/location
Content-Type: application/json

{
  "latitude": 37.7749,
  "longitude": -122.4194,
  "accuracy": 10,
  "timestamp": "2025-01-15T09:30:00Z",
  "heading": 180,
  "speed": 45
}
```

---

## QA & Compliance

### QA Inspections

#### Create Inspection
```http
POST /qa/inspections
Content-Type: application/json

{
  "type": "INCOMING",
  "materialId": "mat_123",
  "lotNumber": "LOT2025-001",
  "supplierId": "supp_456",
  "sampleSize": 50,
  "measurements": [
    {
      "parameterId": "param_001",
      "value": 10.5,
      "unit": "mm"
    }
  ]
}
```

#### Request AI Decision
```http
POST /qa/inspections/:id/ai-decision
```

**Response**:
```json
{
  "data": {
    "inspectionId": "insp_123",
    "recommendation": "APPROVE",
    "confidence": 0.97,
    "autoApproved": true,
    "reasoning": [
      "All measurements within specification",
      "Supplier has 99.2% pass rate",
      "No critical defects detected"
    ]
  }
}
```

### Audit Trail

#### Query Audit Log
```http
GET /audit/logs?entityType=SALES_ORDER&entityId=so_123&startDate=2025-01-01&endDate=2025-01-15
```

**Response**:
```json
{
  "data": [
    {
      "id": "audit_001",
      "timestamp": "2025-01-15T10:30:00Z",
      "userId": "usr_123",
      "userName": "John Doe",
      "action": "UPDATE",
      "entityType": "SALES_ORDER",
      "entityId": "so_123",
      "changes": {
        "status": {
          "from": "DRAFT",
          "to": "CONFIRMED"
        }
      },
      "ipAddress": "192.168.1.100"
    }
  ]
}
```

---

## AI Agents

### Invoke Agent

```http
POST /agents/:agentType/invoke
Content-Type: application/json

{
  "action": "analyze",
  "context": {
    "productId": "prod_456",
    "period": "2025-Q1"
  },
  "parameters": {
    "depth": "detailed",
    "includeRecommendations": true
  }
}
```

**Available Agents**:
- `inventory-agent` - Inventory optimization
- `demand-agent` - Demand forecasting
- `qa-agent` - Quality decisions
- `finance-agent` - Financial analysis
- `procurement-agent` - Sourcing recommendations

### Agent Status

```http
GET /agents/:agentType/status
```

**Response**:
```json
{
  "data": {
    "agentType": "qa-agent",
    "status": "HEALTHY",
    "version": "2.1.0",
    "lastInvocation": "2025-01-15T10:30:00Z",
    "metrics": {
      "invocationsToday": 1250,
      "avgResponseMs": 145,
      "successRate": 0.998
    }
  }
}
```

---

## Webhooks

### Register Webhook

```http
POST /webhooks
Content-Type: application/json

{
  "url": "https://your-server.com/webhook",
  "events": [
    "sales_order.created",
    "sales_order.confirmed",
    "inventory.low_stock"
  ],
  "secret": "your_webhook_secret"
}
```

### Webhook Payload Format

```json
{
  "id": "evt_123",
  "type": "sales_order.created",
  "timestamp": "2025-01-15T10:30:00Z",
  "data": {
    "id": "so_123",
    "orderNumber": "SO-2025-001",
    "customerId": "cust_123",
    "total": 999.99
  }
}
```

### Verify Webhook Signature

```javascript
const crypto = require('crypto');

function verifyWebhook(payload, signature, secret) {
  const expectedSignature = crypto
    .createHmac('sha256', secret)
    .update(payload)
    .digest('hex');
  
  return crypto.timingSafeEqual(
    Buffer.from(signature),
    Buffer.from(`sha256=${expectedSignature}`)
  );
}
```

---

## Error Responses

All errors follow this format:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": [
      {
        "field": "email",
        "message": "Invalid email format"
      }
    ],
    "requestId": "req_abc123"
  }
}
```

### HTTP Status Codes

| Code | Description |
|------|-------------|
| 200 | Success |
| 201 | Created |
| 400 | Bad Request |
| 401 | Unauthorized |
| 403 | Forbidden |
| 404 | Not Found |
| 409 | Conflict |
| 422 | Unprocessable Entity |
| 429 | Rate Limited |
| 500 | Internal Server Error |

---

## Rate Limits

| Endpoint Category | Limit |
|-------------------|-------|
| Authentication | 10 req/15 min |
| General API | 1000 req/min |
| File Upload | 50 req/hour |
| Webhooks | 100 req/min |

Rate limit headers:
```http
X-RateLimit-Limit: 1000
X-RateLimit-Remaining: 999
X-RateLimit-Reset: 1705319400
```

---

## SDKs & Libraries

- **JavaScript/TypeScript**: `npm install @daybooks/sdk`
- **Python**: `pip install daybooks-sdk`
- **Java**: Maven artifact `ai.daybooks:sdk:2.0.0`

---

*Last Updated: December 2025*
