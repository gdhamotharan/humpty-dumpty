# API Versioning & Deprecation Policy

## Overview

All DAYBOOKS platform APIs follow **Semantic Versioning (SemVer)** and a strict deprecation policy to ensure stability for customers.

## Versioning Strategy

### Semantic Versioning

```
MAJOR.MINOR.PATCH

2.1.3
│ │ │
│ │ └─ Patch: Bug fixes, no breaking changes
│ └─── Minor: New features, backward compatible
└───── Major: Breaking changes
```

### Examples

- `1.0.0` → `1.1.0`: New feature added (backward compatible)
- `1.1.0` → `1.1.1`: Bug fix (backward compatible)
- `1.1.1` → `2.0.0`: Breaking change

## Breaking Changes

### Definition

A breaking change is any modification that requires clients to update their code:

- Removing a field
- Changing a field type
- Adding a required field
- Removing an enum value
- Changing authentication method
- Changing error codes

### Non-Breaking Changes

- Adding an optional field
- Adding a new endpoint
- Adding an enum value
- Improving error messages
- Performance improvements

## Deprecation Process

### Timeline

| Phase | Duration | Actions |
|-------|----------|---------|
| **Deprecation Notice** | Day 0 | Announce deprecation, update docs |
| **Grace Period** | 12 months minimum | Both old and new versions supported |
| **End of Life** | Day 365+ | Old version removed |

### Steps

1. **ARB Approval Required**
   - Submit issue using [ARB template](../.github/ISSUE_TEMPLATE/arb-review.md)
   - Architecture Review Board reviews within 5 business days
   - Approval required before proceeding

2. **Deprecation Notice**
   - Add `Deprecated: true` to schema in the Schema Registry
   - Update API documentation
   - Add `Sunset` header to responses
   - Email all customers using deprecated endpoint

3. **Grace Period** (12 months minimum)
   - Both versions supported concurrently
   - Migration guide published
   - Support team trained
   - Metrics tracked on migration progress

4. **End of Life**
   - Final reminder 30 days before EOL
   - Old version removed
   - `410 Gone` status returned
   - Redirect to new version

## Schema Registry

All schemas are tracked in the Schema Registry service (`apps/schema-registry`, port 8098):

```bash
# Register new schema
curl -X POST http://localhost:8098/api/v1/schemas \
  -H "Content-Type: application/json" \
  -d '{
    "subject": "data-fabric.product",
    "version": "2.0.0",
    "schema": {
      "type": "JSON",
      "definition": "{\"properties\":{\"id\":{\"type\":\"string\"},\"name\":{\"type\":\"string\"}}}"
    }
  }'

# Check compatibility
curl -X POST http://localhost:8098/api/v1/compatibility/data-fabric.product/versions/1.0.0 \
  -H "Content-Type: application/json" \
  -d '{ "schema": "{\"properties\":{\"id\":{\"type\":\"string\"}}}" }'

# Deprecate a version
curl -X POST http://localhost:8098/api/v1/schemas/data-fabric.product/versions/1.0.0/deprecate \
  -H "Content-Type: application/json" \
  -d '{
    "deprecationDate": "2026-03-01",
    "reason": "Replaced by v2.0.0 with inventory sub-object",
    "replacementVersion": "2.0.0"
  }'
```

## API Headers

### Version Header

```http
X-API-Version: 2.0.0
```

### Deprecation Headers

```http
Sunset: Sat, 31 Dec 2026 23:59:59 GMT
Deprecation: true
Link: <https://docs.daybooks.ai/api/migration>; rel="deprecation"
```

## Compatibility Modes

| Mode | Description |
|------|-------------|
| **BACKWARD** | New schema can read data written by old schema (default) |
| **FORWARD** | Old schema can read data written by new schema |
| **FULL** | Both directions |
| **NONE** | Skip compatibility checks |

## Examples

### Deprecating a Field

**Before (v1.0.0):**

```json
{
  "id": "prod-123",
  "name": "Product",
  "quantity": 100
}
```

**After (v2.0.0):**

```json
{
  "id": "prod-123",
  "name": "Product",
  "inventory": {
    "quantityOnHand": 100
  }
}
```

**Transition (12 months):**

```json
{
  "id": "prod-123",
  "name": "Product",
  "quantity": 100,
  "inventory": {
    "quantityOnHand": 100
  }
}
```

## Support Policy

| Version | Support Level | Duration |
|---------|--------------|----------|
| Current | Full support | Indefinite |
| Previous | Bug fixes only | 12 months after new major version |
| Deprecated | Critical security fixes only | Until EOL date |
| EOL | No support | — |

## Communication Channels

| Channel | URL |
|---------|-----|
| Deprecation Notices | Email + In-app notification |
| Release Notes | https://docs.daybooks.ai/releases |
| Migration Guides | https://docs.daybooks.ai/migrations |
| Status Page | https://status.daybooks.ai |
