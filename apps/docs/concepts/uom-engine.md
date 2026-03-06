---
id: uom-engine
title: UoM Engine
sidebar_position: 3
---

# Unit of Measure Engine

The UoM Engine is a centralized FastAPI service that provides consistent unit conversions across all platform modules.

## Why Centralized?

Unit conversions were previously scattered across multiple modules with inconsistent factors. The UoM Engine provides a single source of truth. See [ADR-002](/architecture/adr/002-uom-engine-centralization) for details.

## API

### Convert

```bash
POST /api/v1/convert
Content-Type: application/json

{
  "from_unit": "KG",
  "to_unit": "LB",
  "value": 100
}
```

**Response:**
```json
{
  "value": 220.462,
  "from_unit": "KG",
  "to_unit": "LB"
}
```

### Batch Convert

```bash
POST /api/v1/convert/batch

[
  { "from_unit": "KG", "to_unit": "LB", "value": 100 },
  { "from_unit": "M",  "to_unit": "FT", "value": 10 }
]
```

### List Units

```bash
GET /api/v1/units?category=weight
```

## Supported Categories

| Category | Units |
|----------|-------|
| Weight | KG, G, MG, LB, OZ, TON, MT |
| Length | M, CM, MM, KM, IN, FT, YD, MI |
| Volume | L, ML, GAL, QT, PT, CUP, M3, FL_OZ |
| Area | M2, CM2, KM2, FT2, ACRE, HA |
| Temperature | C, F, K |
| Time | S, MIN, HR, DAY |

## Performance

- In-memory conversion factors (no database lookups)
- Redis caching for repeated conversions
- Target: under 10ms latency (p95)
- Throughput: 10,000+ req/sec per instance
