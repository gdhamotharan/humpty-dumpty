---
title: "ADR-002: Centralized UoM Engine"
sidebar_label: "002 - UoM Engine"
sidebar_position: 2
---

# ADR-002: Centralized Unit of Measure Engine

<span className="badge badge--accepted">Accepted</span>

**Date:** 2024-11-15

## Status

Accepted

## Context

Unit conversions are needed across nearly every module: inventory (KG → LB), manufacturing (meters → feet), commerce (pricing per unit), logistics (volume, weight). Without a centralized engine, each module implements its own conversion logic, leading to:

1. Inconsistent conversion factors across modules
2. Duplicated maintenance effort when adding new units
3. Rounding errors from different precision handling
4. No audit trail for compliance-critical conversions (pharma, food)

## Decision

Build a **centralized UoM Engine** as a standalone Python FastAPI microservice that all modules call for conversions.

### Design

- **500+ units** across 15 categories (weight, length, volume, temperature, etc.)
- **Conversion graph** with base-unit normalization (convert → base → target)
- **Sub-5ms latency** for single conversions via in-memory factor lookup
- **Batch API** for bulk conversions (up to 1000 items per request)
- **Currency support** with live exchange rate feeds

### API Contract

```
GET  /convert?from=KG&to=LB&value=100
POST /convert/batch
GET  /units?category=weight
GET  /health
```

## Consequences

### Positive

- Single source of truth for all conversion factors
- Consistent rounding and precision handling platform-wide
- Sub-5ms performance with in-memory factor lookup
- Audit trail for compliance (pharma GMP, food safety)
- Easy to add new units without touching other modules

### Negative

- Network call for every conversion (mitigated by batch API and client-side caching)
- Single point of failure (mitigated by health checks and fallback to cached factors)
- Additional service to deploy and monitor

### Neutral

- Modules can cache conversion factors locally for offline use
- Python chosen for scientific computing ecosystem (NumPy for precision)

## References

- [UoM Engine Concept Guide](/concepts/uom-engine)
- [UoM API Reference](/api/uom-engine)
- Implementation: `services/uom-engine/`
