# Treasury & Cash Management API Reference

Complete API documentation for the Treasury module endpoints.

**Base URL**: `http://localhost:3001/api/treasury`  
**Authentication**: Bearer JWT token required

---

## Bank Accounts

### List Bank Accounts
```http
GET /api/treasury/bank-accounts
```

**Query Parameters**:
- `status` (optional): Filter by status (Active, Closed, Frozen)
- `currency` (optional): Filter by currency (USD, EUR, GBP, etc.)
- `accountType` (optional): Filter by type (Checking, Savings, etc.)

**Response**:
```json
{
  "success": true,
  "data": [
    {
      "id": "acc_123",
      "tenantId": "tenant_456",
      "bankName": "Wells Fargo",
      "accountNumber": "••••7890",
      "accountType": "Checking",
      "currency": "USD",
      "country": "US",
      "balance": 1000000,
      "availableBalance": 950000,
      "status": "Active",
      "createdAt": "2024-01-01T00:00:00Z"
    }
  ],
  "count": 1
}
```

### Create Bank Account
```http
POST /api/treasury/bank-accounts
```

**Request Body**:
```json
{
  "bankName": "Wells Fargo",
  "accountNumber": "1234567890",
  "accountType": "Checking",
  "currency": "USD",
  "country": "US",
  "balance": 1000000,
  "swiftCode": "WFBIUS6S",
  "routingNumber": "121000248"
}
```

**Response**:
```json
{
  "success": true,
  "data": { "id": "acc_123", ... },
  "message": "Bank account created"
}
```

### Sync Bank Account
```http
POST /api/treasury/bank-accounts/:id/sync
```

Synchronize transactions from Plaid or DirectAPI.

**Response**:
```json
{
  "success": true,
  "data": {
    "success": true,
    "transactionCount": 45
  }
}
```

### Reconcile Bank Account
```http
POST /api/treasury/bank-accounts/:id/reconcile
```

**Request Body**:
```json
{
  "statement": {
    "startDate": "2024-01-01",
    "endDate": "2024-01-31",
    "openingBalance": 1000000,
    "closingBalance": 1050000,
    "transactions": [
      {
        "date": "2024-01-15",
        "amount": 50000,
        "description": "Customer payment",
        "type": "Credit"
      }
    ]
  }
}
```

**Response**:
```json
{
  "success": true,
  "data": {
    "matched": 42,
    "unmatched": 3,
    "discrepancies": [...]
  }
}
```

---

## Cash Position & Forecasting

### Get Current Cash Position
```http
GET /api/treasury/cash-position
```

**Response**:
```json
{
  "success": true,
  "data": {
    "id": "pos_123",
    "tenantId": "tenant_456",
    "date": "2024-12-22",
    "totalCash": 5000000,
    "byCurrency": {
      "USD": 3000000,
      "EUR": 2000000
    },
    "byAccount": {
      "acc_1": 3000000,
      "acc_2": 2000000
    },
    "inflows": 500000,
    "outflows": 450000,
    "netPosition": 5000000
  }
}
```

### Get Historical Cash Position
```http
GET /api/treasury/cash-position/history?startDate=2024-01-01&endDate=2024-12-31
```

**Response**: Array of cash positions

### Generate Cash Forecast
```http
POST /api/treasury/cash-forecast
```

**Request Body**:
```json
{
  "horizon": 90,
  "method": "AI"
}
```

**Methods**: `AI`, `Linear`, `Historical`, `Manual`

**Response**:
```json
{
  "success": true,
  "data": {
    "id": "forecast_123",
    "forecastDate": "2024-12-22",
    "horizon": 90,
    "method": "AI",
    "dailyForecast": [
      {
        "date": "2024-12-23",
        "openingBalance": 5000000,
        "inflows": 100000,
        "outflows": 90000,
        "closingBalance": 5010000,
        "confidence": 85
      }
    ],
    "scenarios": {
      "bestCase": 5500000,
      "mostLikely": 5250000,
      "worstCase": 4800000
    },
    "insights": [
      "📈 Cash position trending upward by 5% over next 90 days",
      "💰 Opportunity to invest $500K in short-term instruments"
    ],
    "confidence": 85
  }
}
```

### Get Liquidity Metrics
```http
GET /api/treasury/liquidity-metrics
```

**Response**:
```json
{
  "success": true,
  "data": {
    "currentCash": 5000000,
    "availableCash": 4750000,
    "accountCount": 5,
    "currencies": ["USD", "EUR", "GBP"],
    "liquidityRatio": 1.5,
    "quickRatio": 1.2
  }
}
```

### Convert Currency
```http
POST /api/treasury/currency/convert
```

**Request Body**:
```json
{
  "amount": 1000000,
  "from": "USD",
  "to": "EUR",
  "date": "2024-12-22"
}
```

**Response**:
```json
{
  "success": true,
  "data": {
    "amount": 1000000,
    "from": "USD",
    "to": "EUR",
    "converted": 850000,
    "rate": 0.85
  }
}
```

---

## Payments

### List Payments
```http
GET /api/treasury/payments?status=Pending Approval&startDate=2024-01-01
```

**Query Parameters**:
- `status`: Draft, Pending Approval, Approved, Sent, Cleared, Failed, Cancelled
- `paymentType`: Wire, ACH, Check, SEPA, International
- `startDate`, `endDate`: Filter by payment date
- `fromAccountId`: Filter by source account

### Create Payment
```http
POST /api/treasury/payments
```

**Request Body**:
```json
{
  "paymentType": "Wire",
  "amount": 50000,
  "currency": "USD",
  "fromAccountId": "acc_123",
  "toAccount": {
    "name": "Acme Corp",
    "bankName": "Chase",
    "accountNumber": "9876543210",
    "routingNumber": "021000021"
  },
  "paymentDate": "2024-12-23",
  "reference": "INV-2024-001",
  "description": "Invoice payment",
  "urgency": "Standard"
}
```

**Response**: Payment object

### Approve Payment
```http
POST /api/treasury/payments/:id/approve
```

**Request Body**:
```json
{
  "comments": "Approved by CFO"
}
```

### Execute Payment
```http
POST /api/treasury/payments/:id/execute
```

Executes an approved payment.

**Response**:
```json
{
  "success": true,
  "data": {
    "success": true,
    "transactionId": "tx_789"
  }
}
```

### Batch Payment Actions
```http
POST /api/treasury/payments/batch
```

**Request Body**:
```json
{
  "paymentIds": ["pay_1", "pay_2", "pay_3"],
  "action": "approve"
}
```

**Actions**: `approve`, `execute`, `cancel`

---

## Investments

### List Investments
```http
GET /api/treasury/investments?status=Active
```

### Create Investment
```http
POST /api/treasury/investments
```

**Request Body**:
```json
{
  "bankAccountId": "acc_123",
  "investmentType": "Money Market",
  "amount": 500000,
  "currency": "USD",
  "startDate": "2024-12-22",
  "maturityDate": "2025-03-22",
  "interestRate": 4.5,
  "frequency": "At Maturity",
  "autoReinvest": false
}
```

### Get Investment Portfolio
```http
GET /api/treasury/investments/portfolio
```

**Response**:
```json
{
  "success": true,
  "data": {
    "totalInvested": 2000000,
    "totalCurrentValue": 2050000,
    "totalAccruedInterest": 50000,
    "totalReturn": 100000,
    "investmentCount": 5,
    "byType": {
      "Money Market": 1000000,
      "Treasury Bill": 500000,
      "Certificate of Deposit": 500000
    }
  }
}
```

### Get Upcoming Maturities
```http
GET /api/treasury/investments/maturities?daysAhead=30
```

### Calculate Accrued Interest
```http
GET /api/treasury/investments/:id/accrued-interest
```

---

## Liquidity Planning

### List Liquidity Plans
```http
GET /api/treasury/liquidity-plans
```

### Create Liquidity Plan
```http
POST /api/treasury/liquidity-plans
```

**Request Body**:
```json
{
  "name": "Q1 2025 Liquidity Plan",
  "startDate": "2025-01-01",
  "endDate": "2025-03-31",
  "targetCashBalance": 5000000,
  "minimumCashBalance": 2000000,
  "bufferPercentage": 10,
  "rules": [
    {
      "type": "Alert",
      "condition": {
        "operator": "below",
        "threshold": 2500000
      },
      "action": {
        "type": "email_notification",
        "params": { "recipients": ["cfo@company.com"] }
      }
    }
  ]
}
```

### Evaluate Liquidity Rules
```http
POST /api/treasury/liquidity-plans/:id/evaluate
```

### Get Working Capital Metrics
```http
GET /api/treasury/working-capital
```

**Response**:
```json
{
  "success": true,
  "data": {
    "dso": 45,
    "dpo": 30,
    "dio": 60,
    "cashConversionCycle": 75,
    "workingCapital": 5000000,
    "currentRatio": 2.5
  }
}
```

---

## Bank Fee Analysis

### List Bank Fees
```http
GET /api/treasury/bank-fees?startDate=2024-01-01&endDate=2024-12-31
```

### Record Bank Fee
```http
POST /api/treasury/bank-fees
```

**Request Body**:
```json
{
  "bankAccountId": "acc_123",
  "feeType": "Wire Transfer",
  "amount": 25,
  "currency": "USD",
  "date": "2024-12-22",
  "description": "Domestic wire fee",
  "isRecurring": false
}
```

### Analyze Bank Fees
```http
GET /api/treasury/bank-fees/analysis?period=last-12-months
```

**Response**:
```json
{
  "success": true,
  "data": {
    "totalFees": 12500,
    "byType": {
      "Wire Transfer": 5000,
      "ACH": 2500,
      "Monthly Maintenance": 3000,
      "FX": 2000
    },
    "byBank": {
      "Wells Fargo": 7000,
      "Chase": 5500
    },
    "avgMonthlyFees": 1042,
    "trend": "Stable",
    "savingsOpportunities": 1875
  }
}
```

---

## FX Risk Management

### Calculate FX Exposure
```http
GET /api/treasury/fx-exposure
```

**Response**:
```json
{
  "success": true,
  "data": {
    "id": "exp_123",
    "tenantId": "tenant_456",
    "baseCurrency": "USD",
    "calculationDate": "2024-12-22",
    "exposureByCurrency": {
      "EUR": {
        "amount": 2000000,
        "unrealizedGainLoss": 50000,
        "hedgedAmount": 1000000,
        "unhedgedAmount": 1000000
      }
    },
    "totalExposure": 2000000,
    "riskLevel": "Medium"
  }
}
```

### List FX Hedges
```http
GET /api/treasury/fx-hedges?status=Active
```

### Create FX Hedge
```http
POST /api/treasury/fx-hedges
```

**Request Body**:
```json
{
  "exposureCurrency": "EUR",
  "hedgeCurrency": "USD",
  "notionalAmount": 1000000,
  "hedgeRate": 1.18,
  "startDate": "2024-12-22",
  "maturityDate": "2025-06-22",
  "hedgeType": "Forward Contract"
}
```

---

## Reporting

### Cash Flow Report
```http
GET /api/treasury/reports/cash-flow?startDate=2024-01-01&endDate=2024-12-31&groupBy=month
```

**Query Parameters**:
- `groupBy`: day, week, month

**Response**: Array of cash flow data grouped by period

### Treasury Snapshot
```http
GET /api/treasury/reports/treasury-snapshot
```

**Response**:
```json
{
  "success": true,
  "data": {
    "asOfDate": "2024-12-22",
    "cashPosition": { ... },
    "accountCount": 5,
    "pendingPayments": 12,
    "pendingPaymentsValue": 500000,
    "activeInvestments": 5,
    "investmentValue": 2050000,
    "latestForecast": { ... }
  }
}
```

---

## Health Check

### Module Health
```http
GET /api/treasury/health
```

**Response**:
```json
{
  "success": true,
  "module": "treasury",
  "status": "operational",
  "timestamp": "2024-12-22T12:00:00Z"
}
```

---

## Error Responses

All endpoints return consistent error responses:

```json
{
  "success": false,
  "error": "Error message",
  "details": "Additional error details"
}
```

**HTTP Status Codes**:
- `200` - Success
- `201` - Created
- `400` - Bad Request (validation error)
- `401` - Unauthorized
- `403` - Forbidden
- `404` - Not Found
- `500` - Internal Server Error

---

## Rate Limiting

- 1000 requests per hour per tenant
- 100 requests per minute per endpoint

---

## Pagination

List endpoints support pagination:

**Query Parameters**:
- `page`: Page number (default: 1)
- `limit`: Items per page (default: 20, max: 100)

**Response**:
```json
{
  "success": true,
  "data": [...],
  "count": 20,
  "total": 150,
  "page": 1,
  "pages": 8
}
```

---

## Authentication

All endpoints require JWT authentication:

```http
Authorization: Bearer <your_jwt_token>
```

JWT should include:
- `tenantId`: Tenant identifier
- `userId`: User identifier
- `role`: User role

---

## Testing

Use Postman collection: `docs/treasury-api.postman_collection.json`

Or test with curl:

```bash
# Set token
TOKEN="your_jwt_token"

# Get cash position
curl -H "Authorization: Bearer $TOKEN" \
  http://localhost:3001/api/treasury/cash-position

# Create bank account
curl -X POST \
  -H "Authorization: Bearer $TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"bankName":"Wells Fargo","accountNumber":"1234567890","accountType":"Checking","currency":"USD","country":"US","balance":1000000}' \
  http://localhost:3001/api/treasury/bank-accounts
```

---

**For more information**, see [TREASURY_IMPLEMENTATION_COMPLETE.md](./TREASURY_IMPLEMENTATION_COMPLETE.md)
