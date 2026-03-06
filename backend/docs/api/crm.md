# CRM API Documentation

## Overview

The CRM module provides comprehensive REST API endpoints for managing customer relationships, sales pipeline, and activities. All endpoints use tenant isolation and JWT authentication.

## Base URL

```
/api/crm
```

## Authentication

All endpoints require:
- `x-tenant-id` header
- `x-user-id` header (or JWT token with userId claim)

## Lead Management

### List Leads

```http
GET /api/crm/leads
```

**Query Parameters:**
- `page` (number, default: 1)
- `pageSize` (number, default: 50, max: 200)
- `status` (string): New, Contacted, Qualified, Nurturing, Converted, Disqualified
- `rating` (string): Hot, Warm, Cold
- `ownerId` (string)
- `source` (string)
- `search` (string): Search across name, email, company
- `sortBy` (string): createdAt, updatedAt, lastName, company, score
- `sortOrder` (string): asc, desc

**Response:**
```json
{
  "success": true,
  "data": [...],
  "pagination": {
    "page": 1,
    "pageSize": 50,
    "total": 150,
    "totalPages": 3,
    "hasNext": true,
    "hasPrev": false
  }
}
```

### Create Lead

```http
POST /api/crm/leads
```

**Body:**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "phone": "+1-555-0100",
  "company": "Acme Inc",
  "title": "CTO",
  "industry": "Technology",
  "source": "Website",
  "rating": "Hot",
  "notes": "Interested in enterprise plan",
  "tags": ["enterprise", "high-value"],
  "customFields": {}
}
```

### Get Lead

```http
GET /api/crm/leads/:id
```

### Update Lead

```http
PUT /api/crm/leads/:id
```

### Delete Lead

```http
DELETE /api/crm/leads/:id
```

### Convert Lead

```http
POST /api/crm/leads/:id/convert
```

**Body:**
```json
{
  "accountName": "Acme Inc",
  "createOpportunity": true,
  "opportunityName": "Acme - Enterprise Deal",
  "opportunityAmount": 50000,
  "opportunityPipelineId": "pipeline-id",
  "expectedCloseDate": "2025-03-31T00:00:00Z"
}
```

## Account Management

### List Accounts

```http
GET /api/crm/accounts
```

**Query Parameters:**
- `page`, `pageSize`, `search`, `sortBy`, `sortOrder` (same as leads)
- `type` (string): Customer, Prospect, Partner, Competitor
- `industry` (string)
- `ownerId` (string)

### Create Account

```http
POST /api/crm/accounts
```

**Body:**
```json
{
  "name": "Acme Corporation",
  "type": "Customer",
  "industry": "Technology",
  "annualRevenue": 5000000,
  "employees": 250,
  "website": "https://acme.com",
  "phone": "+1-555-0100",
  "billingAddress": {
    "street": "123 Main St",
    "city": "San Francisco",
    "state": "CA",
    "postalCode": "94102",
    "country": "USA"
  },
  "shippingAddress": {},
  "parentAccountId": null,
  "tags": ["enterprise"],
  "customFields": {}
}
```

### Get Account

```http
GET /api/crm/accounts/:id
```

### Update Account

```http
PUT /api/crm/accounts/:id
```

### Delete Account

```http
DELETE /api/crm/accounts/:id
```

### Get Account Hierarchy

```http
GET /api/crm/accounts/:id/hierarchy
```

## Contact Management

### List Contacts

```http
GET /api/crm/contacts
```

**Query Parameters:**
- `page`, `pageSize`, `search`, `sortBy`, `sortOrder`
- `accountId` (string)
- `ownerId` (string)

### Create Contact

```http
POST /api/crm/contacts
```

**Body:**
```json
{
  "accountId": "account-id",
  "firstName": "Jane",
  "lastName": "Smith",
  "email": "jane.smith@example.com",
  "phone": "+1-555-0101",
  "mobile": "+1-555-0102",
  "title": "VP of Engineering",
  "department": "Engineering",
  "isPrimary": true,
  "linkedInUrl": "https://linkedin.com/in/janesmith",
  "doNotCall": false,
  "doNotEmail": false,
  "tags": ["decision-maker"],
  "customFields": {}
}
```

### Get Contact

```http
GET /api/crm/contacts/:id
```

### Update Contact

```http
PUT /api/crm/contacts/:id
```

### Delete Contact

```http
DELETE /api/crm/contacts/:id
```

### Merge Contacts

```http
POST /api/crm/contacts/:id/merge
```

## Opportunity Management

### List Opportunities

```http
GET /api/crm/opportunities
```

**Query Parameters:**
- `page`, `pageSize`, `search`, `sortBy`, `sortOrder`
- `stage` (string)
- `accountId` (string)
- `ownerId` (string)
- `pipelineId` (string)
- `forecastCategory` (string)
- `minAmount`, `maxAmount` (number)

### Create Opportunity

```http
POST /api/crm/opportunities
```

**Body:**
```json
{
  "accountId": "account-id",
  "contactId": "contact-id",
  "name": "Enterprise License Deal",
  "amount": 100000,
  "currency": "USD",
  "stage": "Prospecting",
  "probability": 20,
  "expectedCloseDate": "2025-06-30T00:00:00Z",
  "pipelineId": "pipeline-id",
  "type": "New Business",
  "nextStep": "Schedule discovery call",
  "products": [
    {
      "productId": "prod-1",
      "productName": "Enterprise License",
      "quantity": 100,
      "unitPrice": 1000,
      "totalPrice": 100000
    }
  ],
  "tags": ["enterprise"],
  "customFields": {}
}
```

### Get Opportunity

```http
GET /api/crm/opportunities/:id
```

### Update Opportunity

```http
PUT /api/crm/opportunities/:id
```

### Delete Opportunity

```http
DELETE /api/crm/opportunities/:id
```

### Update Opportunity Stage

```http
PATCH /api/crm/opportunities/:id/stage
```

**Body:**
```json
{
  "stage": "Proposal",
  "probability": 50,
  "notes": "Sent proposal to decision committee"
}
```

### Mark Opportunity as Won

```http
POST /api/crm/opportunities/:id/win
```

**Body:**
```json
{
  "outcome": "won",
  "actualCloseDate": "2025-03-15T00:00:00Z",
  "wonReason": "Superior product features",
  "notes": "Signed contract for 3 years"
}
```

### Mark Opportunity as Lost

```http
POST /api/crm/opportunities/:id/lose
```

**Body:**
```json
{
  "outcome": "lost",
  "actualCloseDate": "2025-03-15T00:00:00Z",
  "lostReason": "Price too high",
  "competitorName": "Competitor Inc",
  "notes": "Went with cheaper alternative"
}
```

## Pipeline & Analytics

### List Pipelines

```http
GET /api/crm/pipelines
```

### Create Pipeline

```http
POST /api/crm/pipelines
```

**Body:**
```json
{
  "name": "Enterprise Sales",
  "isDefault": false,
  "stages": [
    { "name": "Prospecting", "probability": 10, "order": 1 },
    { "name": "Qualification", "probability": 20, "order": 2 },
    { "name": "Discovery", "probability": 30, "order": 3 },
    { "name": "Proposal", "probability": 50, "order": 4 },
    { "name": "Negotiation", "probability": 75, "order": 5 },
    { "name": "Closed Won", "probability": 100, "order": 6 },
    { "name": "Closed Lost", "probability": 0, "order": 7 }
  ]
}
```

### Get Pipeline

```http
GET /api/crm/pipelines/:id
```

### Update Pipeline

```http
PUT /api/crm/pipelines/:id
```

### Get Pipeline Metrics

```http
GET /api/crm/pipeline-metrics?pipelineId=optional
```

**Response:**
```json
{
  "success": true,
  "data": {
    "totalOpportunities": 45,
    "totalValue": 2500000,
    "weightedValue": 1250000,
    "winRate": 35,
    "avgSalesCycle": 65,
    "stageBreakdown": {
      "Prospecting": { "count": 10, "value": 500000 },
      "Qualification": { "count": 8, "value": 400000 },
      "Proposal": { "count": 5, "value": 750000 },
      "Negotiation": { "count": 3, "value": 450000 },
      "Closed Won": { "count": 12, "value": 1200000 },
      "Closed Lost": { "count": 7, "value": 200000 }
    },
    "wonCount": 12,
    "lostCount": 7
  }
}
```

### Get Sales Forecast

```http
GET /api/crm/forecast
```

**Response:**
```json
{
  "success": true,
  "data": {
    "bestCase": 2500000,
    "mostLikely": 1250000,
    "worstCase": 625000,
    "winRate": 35,
    "avgSalesCycle": 65,
    "byStage": {},
    "generatedAt": "2025-12-22T10:30:00Z"
  }
}
```

## Customer 360 View

### Get Customer 360

```http
GET /api/crm/customer360/:accountId
```

**Response:**
```json
{
  "success": true,
  "data": {
    "account": {
      "id": "account-id",
      "name": "Acme Inc",
      "...": "...",
      "contacts": [...],
      "opportunities": [...],
      "activities": [...],
      "quotes": [...]
    },
    "summary": {
      "totalOpportunities": 8,
      "totalOpportunityValue": 500000,
      "wonOpportunities": 3,
      "activeContacts": 5,
      "recentActivities": 15
    }
  }
}
```

## Activity Management

### List Activities

```http
GET /api/crm/activities
```

**Query Parameters:**
- `page`, `pageSize`, `sortBy`, `sortOrder`
- `type` (string): Call, Meeting, Email, Task, Note, Demo, Proposal
- `status` (string): Planned, Completed, Cancelled
- `accountId`, `contactId`, `opportunityId`, `ownerId` (string)

### Create Activity

```http
POST /api/crm/activities
```

**Body:**
```json
{
  "type": "Meeting",
  "subject": "Discovery Call",
  "description": "Discuss requirements and timeline",
  "status": "Planned",
  "priority": "High",
  "dueDate": "2025-12-23T14:00:00Z",
  "duration": 60,
  "accountId": "account-id",
  "contactId": "contact-id",
  "opportunityId": "opportunity-id",
  "attendees": ["user-1", "user-2"],
  "outcome": null,
  "customFields": {}
}
```

### Get Activity

```http
GET /api/crm/activities/:id
```

### Update Activity

```http
PUT /api/crm/activities/:id
```

### Delete Activity

```http
DELETE /api/crm/activities/:id
```

### Complete Activity

```http
PATCH /api/crm/activities/:id/complete
```

**Body:**
```json
{
  "completedDate": "2025-12-23T15:00:00Z",
  "outcome": "Positive - scheduled demo for next week",
  "notes": "Customer very interested in enterprise features"
}
```

## Quote Management

### List Quotes

```http
GET /api/crm/quotes?opportunityId=optional
```

### Create Quote

```http
POST /api/crm/quotes
```

**Body:**
```json
{
  "opportunityId": "opportunity-id",
  "accountId": "account-id",
  "validUntil": "2025-12-31T00:00:00Z",
  "lineItems": [
    {
      "productId": "prod-1",
      "description": "Enterprise License - 100 users",
      "quantity": 100,
      "unitPrice": 1000,
      "discount": 10
    }
  ],
  "terms": "Net 30 payment terms",
  "notes": "Volume discount applied"
}
```

### Get Quote

```http
GET /api/crm/quotes/:id
```

### Update Quote

```http
PUT /api/crm/quotes/:id
```

### Generate Quote PDF

```http
GET /api/crm/quotes/:id/pdf
```

## Campaign Management

### List Campaigns

```http
GET /api/crm/campaigns?status=optional
```

### Create Campaign

```http
POST /api/crm/campaigns
```

**Body:**
```json
{
  "name": "Q1 2025 Webinar Series",
  "type": "Webinar",
  "status": "Planning",
  "startDate": "2025-01-15T00:00:00Z",
  "endDate": "2025-03-31T00:00:00Z",
  "budget": 50000,
  "targetAudience": "Enterprise IT decision makers",
  "description": "Series of 4 webinars on digital transformation"
}
```

### Get Campaign

```http
GET /api/crm/campaigns/:id
```

### Update Campaign

```http
PUT /api/crm/campaigns/:id
```

### Get Campaign Performance

```http
GET /api/crm/campaigns/:id/performance
```

**Response:**
```json
{
  "success": true,
  "data": {
    "campaign": {...},
    "performance": {
      "roi": 150.5,
      "costPerLead": 125.5,
      "conversionRate": 15.3,
      "revenueGenerated": 75250,
      "totalCost": 30000
    }
  }
}
```

## Error Responses

All endpoints return standard error responses:

**400 Bad Request:**
```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid input data",
    "details": {}
  }
}
```

**404 Not Found:**
```json
{
  "success": false,
  "error": {
    "code": "LEAD_NOT_FOUND",
    "message": "Lead not found",
    "details": { "leadId": "abc123" }
  }
}
```

**409 Conflict:**
```json
{
  "success": false,
  "error": {
    "code": "DUPLICATE_LEAD",
    "message": "Lead with this email already exists",
    "details": {}
  }
}
```

**422 Unprocessable Entity:**
```json
{
  "success": false,
  "error": {
    "code": "LEAD_ALREADY_CONVERTED",
    "message": "Lead already converted",
    "details": {}
  }
}
```

## Migration Instructions

To apply the CRM database schema:

```bash
# Generate Prisma client
cd backend
npm run prisma:generate

# Create migration
npm run prisma:migrate dev --name add_crm_models

# Apply migration to production
npm run prisma:migrate deploy
```

## Testing

Run CRM tests:

```bash
cd backend
npm test -- crm.test.ts
```

## Performance

- List endpoints: < 200ms (p95)
- Single record endpoints: < 100ms (p95)
- Redis caching: 5 minutes for lists, 15 minutes for single records
- Database indexes on: tenantId, email, ownerId, deletedAt

## Security

- Tenant isolation enforced on all queries
- Soft deletes (deletedAt) instead of hard deletes
- Audit logging for all CRM operations
- Rate limiting: 100 requests per minute per user
