---
id: uom-engine
title: UoM Engine API
sidebar_position: 4
---

# UoM Engine API

The Unit of Measure Engine provides conversion services for 500+ units across 15 categories.

## Endpoint

```
http://localhost:8099
```

## Convert

```bash
GET /convert?from=KG&to=LB&value=100
```

Response:

```json
{
  "from_unit": "KG",
  "to_unit": "LB",
  "input_value": 100,
  "result": 220.462,
  "factor": 2.20462
}
```

## Batch Convert

```bash
POST /convert/batch
Content-Type: application/json

[
  { "from_unit": "KG", "to_unit": "LB", "value": 100 },
  { "from_unit": "M", "to_unit": "FT", "value": 10 },
  { "from_unit": "L", "to_unit": "GAL", "value": 50 }
]
```

## List Units

```bash
GET /units
GET /units?category=weight
```

## Supported Categories

| Category | Examples |
|----------|----------|
| Weight | KG, LB, OZ, G, TON |
| Length | M, FT, IN, CM, MI, KM |
| Volume | L, GAL, QT, ML, BBL |
| Temperature | C, F, K |
| Area | M2, FT2, ACRE, HA |
| Speed | M/S, KM/H, MPH, KN |
| Pressure | PA, PSI, BAR, ATM |
| Energy | J, CAL, KWH, BTU |
| Time | S, MIN, HR, DAY |
| Data | B, KB, MB, GB, TB |
| Currency | USD, EUR, GBP (via live rates) |
| Density | KG/M3, LB/FT3, G/ML |
| Force | N, LBF, KGF, DYN |
| Power | W, HP, KW, BTU/H |
| Angle | DEG, RAD, GRAD |

## Performance

| Metric | Target |
|--------|--------|
| Single conversion | &lt; 5ms |
| Batch (100 items) | &lt; 50ms |
| Concurrent (1000 req/s) | &lt; 10ms p99 |
