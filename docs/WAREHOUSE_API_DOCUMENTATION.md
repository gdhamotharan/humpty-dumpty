# Warehouse Workflows API Documentation
## Sprint 1 Week 2: Mobile Scanning Foundation

**Version:** 1.0.0  
**Base URL:** `/api/v1`  
**Content-Type:** `application/json`  
**Authentication:** Bearer Token (JWT)

---

## Table of Contents

1. [Receiving API](#receiving-api)
2. [Picking API](#picking-api)
3. [Cycle Count API](#cycle-count-api)
4. [Common Types](#common-types)
5. [Error Handling](#error-handling)
6. [WebSocket Events](#websocket-events)

---

## Receiving API

Base path: `/api/receiving`

### Purchase Orders

#### List Open Purchase Orders

```http
GET /api/receiving/purchase-orders
```

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| warehouseId | string | Yes | Filter by warehouse |
| status | string | No | Filter by status (open, partial, closed) |
| supplierId | string | No | Filter by supplier |
| page | number | No | Page number (default: 1) |
| limit | number | No | Items per page (default: 20) |

**Response:**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "po-uuid-001",
        "poNumber": "PO-2024-001234",
        "supplierId": "supp-001",
        "supplierName": "Acme Foods Inc.",
        "status": "open",
        "expectedDeliveryDate": "2025-01-15T00:00:00Z",
        "warehouseId": "wh-001",
        "warehouseName": "Main Warehouse",
        "totalLines": 5,
        "receivedLines": 0,
        "createdAt": "2025-01-10T10:00:00Z"
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 45,
      "totalPages": 3
    }
  }
}
```

#### Get Purchase Order Details

```http
GET /api/receiving/purchase-orders/:poId
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "po-uuid-001",
    "poNumber": "PO-2024-001234",
    "supplierId": "supp-001",
    "supplierName": "Acme Foods Inc.",
    "status": "open",
    "expectedDeliveryDate": "2025-01-15T00:00:00Z",
    "warehouseId": "wh-001",
    "warehouseName": "Main Warehouse",
    "items": [
      {
        "id": "line-001",
        "lineNumber": 1,
        "sku": "SKU-001",
        "productName": "Organic Flour 25kg",
        "orderedQty": 100.0,
        "receivedQty": 0.0,
        "remainingQty": 100.0,
        "uom": "BAG",
        "barcode": "1234567890123",
        "requiresLotTracking": true,
        "requiresExpiryDate": true
      }
    ],
    "totalLines": 1,
    "receivedLines": 0
  }
}
```

### Receiving Operations

#### Start Receiving Session

```http
POST /api/receiving/sessions
```

**Request Body:**
```json
{
  "poId": "po-uuid-001",
  "warehouseId": "wh-001",
  "dockDoor": "DOCK-A"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "sessionId": "session-uuid-001",
    "poId": "po-uuid-001",
    "status": "active",
    "startedAt": "2025-01-15T09:00:00Z",
    "startedBy": "user-001"
  }
}
```

#### Record Received Item

```http
POST /api/receiving/sessions/:sessionId/items
```

**Request Body:**
```json
{
  "lineItemId": "line-001",
  "sku": "SKU-001",
  "quantity": 50.0,
  "uom": "BAG",
  "lotNumber": "LOT-2024-001",
  "expiryDate": "2026-12-24",
  "locationCode": "A-01-02-03",
  "temperature": 4.5,
  "notes": "Good condition",
  "scannedBarcode": "(01)00012345678905(10)LOT-2024-001(17)261224"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "received-item-001",
    "lineItemId": "line-001",
    "sku": "SKU-001",
    "quantity": 50.0,
    "uom": "BAG",
    "lotNumber": "LOT-2024-001",
    "expiryDate": "2026-12-24T00:00:00Z",
    "locationCode": "A-01-02-03",
    "scannedAt": "2025-01-15T09:05:00Z",
    "scannedBy": "user-001"
  }
}
```

#### Complete Receiving Session (Create GRN)

```http
POST /api/receiving/sessions/:sessionId/complete
```

**Request Body:**
```json
{
  "notes": "Receiving completed - all items in good condition",
  "attachments": ["photo-uuid-001", "photo-uuid-002"]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "grnId": "grn-uuid-001",
    "grnNumber": "GRN-2024-001234",
    "poId": "po-uuid-001",
    "poNumber": "PO-2024-001234",
    "totalItemsReceived": 50.0,
    "totalLines": 1,
    "status": "completed",
    "completedAt": "2025-01-15T09:30:00Z",
    "completedBy": "user-001"
  }
}
```

#### Report Quality Issue

```http
POST /api/receiving/sessions/:sessionId/quality-issues
```

**Request Body:**
```json
{
  "lineItemId": "line-001",
  "issueType": "damaged",
  "quantity": 5.0,
  "description": "5 bags torn during transport",
  "severity": "medium",
  "photos": ["base64-encoded-image"]
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "issue-uuid-001",
    "issueNumber": "QI-2024-001234",
    "status": "open",
    "createdAt": "2025-01-15T09:15:00Z"
  }
}
```

---

## Picking API

Base path: `/api/picking`

### Pick Lists

#### List Assigned Pick Lists

```http
GET /api/picking/pick-lists
```

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| warehouseId | string | Yes | Filter by warehouse |
| assignedTo | string | No | Filter by assigned user (default: current user) |
| status | string | No | Filter by status (assigned, in_progress, completed) |
| priority | string | No | Filter by priority (low, normal, high, urgent) |
| page | number | No | Page number (default: 1) |
| limit | number | No | Items per page (default: 20) |

**Response:**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "pl-uuid-001",
        "pickListNumber": "PL-2024-001234",
        "salesOrderNumber": "SO-2024-001234",
        "customerId": "cust-001",
        "customerName": "Fresh Foods Grocery",
        "warehouseId": "wh-001",
        "warehouseName": "Main Warehouse",
        "status": "assigned",
        "priority": "high",
        "dueDate": "2025-01-15T14:00:00Z",
        "totalItems": 5,
        "pickedItems": 0,
        "totalLocations": 4,
        "estimatedTime": 25
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 12,
      "totalPages": 1
    }
  }
}
```

#### Get Pick List Details

```http
GET /api/picking/pick-lists/:pickListId
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "pl-uuid-001",
    "pickListNumber": "PL-2024-001234",
    "salesOrderNumber": "SO-2024-001234",
    "customerId": "cust-001",
    "customerName": "Fresh Foods Grocery",
    "warehouseId": "wh-001",
    "warehouseName": "Main Warehouse",
    "status": "assigned",
    "priority": "high",
    "dueDate": "2025-01-15T14:00:00Z",
    "items": [
      {
        "id": "item-001",
        "lineNumber": 1,
        "sku": "SKU-001",
        "productName": "Organic Flour 25kg",
        "requestedQty": 10.0,
        "pickedQty": null,
        "uom": "BAG",
        "locationCode": "A-01-02-03",
        "barcode": "1234567890123",
        "availableQty": 100.0,
        "status": "pending",
        "lotNumber": "LOT-2024-001",
        "expiryDate": "2026-12-24T00:00:00Z"
      }
    ],
    "totalItems": 1,
    "pickedItems": 0,
    "totalLocations": 1,
    "pickRoute": [
      {
        "sequence": 1,
        "locationCode": "A-01-02-03",
        "aisle": "A",
        "rack": "01",
        "level": "02",
        "bin": "03"
      }
    ]
  }
}
```

### Picking Operations

#### Start Pick List

```http
POST /api/picking/pick-lists/:pickListId/start
```

**Response:**
```json
{
  "success": true,
  "data": {
    "pickListId": "pl-uuid-001",
    "status": "in_progress",
    "startedAt": "2025-01-15T10:00:00Z",
    "startedBy": "user-001"
  }
}
```

#### Confirm Pick

```http
POST /api/picking/pick-lists/:pickListId/items/:itemId/pick
```

**Request Body:**
```json
{
  "pickedQty": 10.0,
  "locationCode": "A-01-02-03",
  "scannedBarcode": "1234567890123",
  "lotNumber": "LOT-2024-001"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "itemId": "item-001",
    "status": "picked",
    "pickedQty": 10.0,
    "pickedAt": "2025-01-15T10:05:00Z",
    "pickedBy": "user-001",
    "nextItem": {
      "id": "item-002",
      "locationCode": "A-02-01-01",
      "sku": "SKU-002",
      "productName": "Brown Sugar 10kg",
      "requestedQty": 5.0
    }
  }
}
```

#### Record Short Pick

```http
POST /api/picking/pick-lists/:pickListId/items/:itemId/short-pick
```

**Request Body:**
```json
{
  "pickedQty": 7.0,
  "reason": "out_of_stock",
  "notes": "Only 7 units available at location"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "itemId": "item-001",
    "status": "short_picked",
    "requestedQty": 10.0,
    "pickedQty": 7.0,
    "shortQty": 3.0,
    "reason": "out_of_stock",
    "pickedAt": "2025-01-15T10:05:00Z"
  }
}
```

#### Skip Item

```http
POST /api/picking/pick-lists/:pickListId/items/:itemId/skip
```

**Request Body:**
```json
{
  "reason": "location_blocked"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "itemId": "item-001",
    "status": "skipped",
    "skippedAt": "2025-01-15T10:05:00Z",
    "reason": "location_blocked"
  }
}
```

#### Complete Pick List

```http
POST /api/picking/pick-lists/:pickListId/complete
```

**Response:**
```json
{
  "success": true,
  "data": {
    "pickListId": "pl-uuid-001",
    "pickListNumber": "PL-2024-001234",
    "status": "completed",
    "completedAt": "2025-01-15T10:30:00Z",
    "completedBy": "user-001",
    "summary": {
      "totalItems": 5,
      "pickedItems": 4,
      "shortPickedItems": 1,
      "skippedItems": 0,
      "totalPickedQty": 47.0,
      "totalRequestedQty": 50.0,
      "pickDuration": 1800
    }
  }
}
```

---

## Cycle Count API

Base path: `/api/cycle-count`

### Cycle Count Documents

#### List Assigned Count Documents

```http
GET /api/cycle-count/documents
```

**Query Parameters:**
| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| warehouseId | string | Yes | Filter by warehouse |
| assignedTo | string | No | Filter by assigned user (default: current user) |
| status | string | No | Filter by status (open, in_progress, pending_approval, closed) |
| countType | string | No | Filter by type (standard, blind, annual, spot) |
| page | number | No | Page number (default: 1) |
| limit | number | No | Items per page (default: 20) |

**Response:**
```json
{
  "success": true,
  "data": {
    "items": [
      {
        "id": "cc-uuid-001",
        "countNumber": "CC-2024-001234",
        "warehouseId": "wh-001",
        "warehouseName": "Main Warehouse",
        "countType": "standard",
        "status": "open",
        "plannedDate": "2025-01-15T00:00:00Z",
        "isBlindCount": false,
        "totalItems": 10,
        "countedItems": 0
      }
    ],
    "pagination": {
      "page": 1,
      "limit": 20,
      "total": 5,
      "totalPages": 1
    }
  }
}
```

#### Get Count Document Details

```http
GET /api/cycle-count/documents/:documentId
```

**Response:**
```json
{
  "success": true,
  "data": {
    "id": "cc-uuid-001",
    "countNumber": "CC-2024-001234",
    "warehouseId": "wh-001",
    "warehouseName": "Main Warehouse",
    "countType": "standard",
    "status": "in_progress",
    "plannedDate": "2025-01-15T00:00:00Z",
    "isBlindCount": false,
    "items": [
      {
        "id": "item-001",
        "lineNumber": 1,
        "locationCode": "A-01-02-03",
        "sku": "SKU-001",
        "productName": "Organic Flour 25kg",
        "systemQty": 100.0,
        "countedQty": null,
        "uom": "BAG",
        "abcClass": "A",
        "varianceThreshold": 5.0,
        "status": "pending",
        "lotNumber": "LOT-2024-001"
      }
    ],
    "totalItems": 1,
    "countedItems": 0
  }
}
```

### Counting Operations

#### Start Cycle Count

```http
POST /api/cycle-count/documents/:documentId/start
```

**Response:**
```json
{
  "success": true,
  "data": {
    "documentId": "cc-uuid-001",
    "status": "in_progress",
    "startedAt": "2025-01-15T14:00:00Z",
    "startedBy": "user-001"
  }
}
```

#### Record Count

```http
POST /api/cycle-count/documents/:documentId/items/:itemId/count
```

**Request Body:**
```json
{
  "countedQty": 95.0,
  "locationCode": "A-01-02-03",
  "notes": "Some bags may be in adjacent location"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "itemId": "item-001",
    "status": "counted",
    "systemQty": 100.0,
    "countedQty": 95.0,
    "variance": {
      "quantity": -5.0,
      "percentage": -5.0,
      "exceedsThreshold": true,
      "requiresRecount": true
    },
    "countedAt": "2025-01-15T14:05:00Z",
    "countedBy": "user-001"
  }
}
```

#### Record Recount

```http
POST /api/cycle-count/documents/:documentId/items/:itemId/recount
```

**Request Body:**
```json
{
  "countedQty": 95.0,
  "notes": "Recounted - confirmed 95 bags",
  "acceptVariance": true,
  "varianceReason": "shrinkage"
}
```

**Response:**
```json
{
  "success": true,
  "data": {
    "itemId": "item-001",
    "status": "variance",
    "countedQty": 95.0,
    "recountNumber": 1,
    "varianceAccepted": true,
    "varianceReason": "shrinkage",
    "recountedAt": "2025-01-15T14:10:00Z"
  }
}
```

#### Complete Cycle Count

```http
POST /api/cycle-count/documents/:documentId/complete
```

**Response:**
```json
{
  "success": true,
  "data": {
    "documentId": "cc-uuid-001",
    "countNumber": "CC-2024-001234",
    "status": "pending_approval",
    "completedAt": "2025-01-15T14:30:00Z",
    "completedBy": "user-001",
    "summary": {
      "totalItems": 10,
      "countedItems": 10,
      "itemsWithVariance": 2,
      "totalSystemValue": 5000.00,
      "totalCountedValue": 4850.00,
      "netVarianceValue": -150.00,
      "variancePercentage": -3.0
    },
    "adjustments": [
      {
        "id": "adj-001",
        "sku": "SKU-001",
        "locationCode": "A-01-02-03",
        "adjustmentQty": -5.0,
        "reason": "shrinkage",
        "status": "pending"
      }
    ]
  }
}
```

---

## Common Types

### Enums

**PO Status:**
- `open` - PO is open for receiving
- `partial` - PO partially received
- `closed` - PO fully received

**Pick List Status:**
- `assigned` - Assigned to picker
- `in_progress` - Picking started
- `completed` - All items picked
- `cancelled` - Pick list cancelled

**Pick Priority:**
- `low` - Low priority
- `normal` - Normal priority
- `high` - High priority
- `urgent` - Urgent (same day)

**Pick Item Status:**
- `pending` - Not yet picked
- `picked` - Successfully picked
- `short_picked` - Partially picked (short)
- `skipped` - Skipped by picker

**Cycle Count Status:**
- `open` - Count not started
- `in_progress` - Counting in progress
- `pending_approval` - Awaiting approval
- `closed` - Count completed and approved

**Cycle Count Type:**
- `standard` - Regular cycle count
- `blind` - System qty hidden
- `annual` - Annual inventory count
- `spot` - Spot check

**Count Item Status:**
- `pending` - Not yet counted
- `counted` - Counted (no variance)
- `variance` - Counted with variance
- `recount` - Requires recount

**ABC Classification:**
- `A` - High value (80% of value, 20% of items)
- `B` - Medium value
- `C` - Low value

**Variance Reason:**
- `shrinkage` - Lost/stolen inventory
- `damage` - Damaged goods
- `found` - Found inventory (positive variance)
- `counting_error` - Previous counting error
- `system_error` - System data issue
- `unknown` - Unknown cause

---

## Error Handling

All API responses follow a consistent error format:

```json
{
  "success": false,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Quantity exceeds available stock",
    "details": {
      "field": "pickedQty",
      "availableQty": 7,
      "requestedQty": 10
    }
  }
}
```

**Error Codes:**
| Code | HTTP Status | Description |
|------|-------------|-------------|
| VALIDATION_ERROR | 400 | Invalid input data |
| AUTHENTICATION_ERROR | 401 | Invalid or expired token |
| AUTHORIZATION_ERROR | 403 | Insufficient permissions |
| NOT_FOUND | 404 | Resource not found |
| CONFLICT | 409 | Resource conflict (e.g., already in use) |
| LOCKED | 423 | Resource locked by another user |
| INTERNAL_ERROR | 500 | Server error |

---

## WebSocket Events

Real-time updates are available via WebSocket at `/ws/warehouse`.

### Events

**Pick List Assignment:**
```json
{
  "event": "pick_list.assigned",
  "data": {
    "pickListId": "pl-uuid-001",
    "pickListNumber": "PL-2024-001234",
    "assignedTo": "user-001",
    "priority": "high"
  }
}
```

**Pick Progress Update:**
```json
{
  "event": "pick_list.progress",
  "data": {
    "pickListId": "pl-uuid-001",
    "pickedItems": 3,
    "totalItems": 5,
    "percentComplete": 60
  }
}
```

**Cycle Count Approval Required:**
```json
{
  "event": "cycle_count.approval_required",
  "data": {
    "documentId": "cc-uuid-001",
    "countNumber": "CC-2024-001234",
    "variancePercentage": -5.0,
    "requestedBy": "user-001"
  }
}
```

**Sync Status:**
```json
{
  "event": "sync.status",
  "data": {
    "pending": 3,
    "syncing": true,
    "lastSyncAt": "2025-01-15T14:00:00Z"
  }
}
```

---

## Rate Limits

- Standard API calls: 100 requests/minute
- Bulk operations: 10 requests/minute
- WebSocket connections: 1 per device

---

## Versioning

The API follows semantic versioning. Breaking changes will result in a new major version.

Current version: **v1**

All endpoints should be prefixed with `/api/v1/`
