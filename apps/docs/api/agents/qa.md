---
id: qa
title: QA Agent API
sidebar_position: 4
---

# QA Agent API

AI-powered quality assurance copilot with ML-based inspection decisions.

## Endpoint

```
http://localhost:8087
```

## Request Inspection Decision

```bash
POST /inspect
Content-Type: application/json

{
  "inspection_id": "INS-001",
  "material_id": "MAT-001",
  "supplier_id": "SUP-001",
  "measurements": [
    { "parameter": "length", "value": 100.2, "spec_min": 99.5, "spec_max": 100.5 },
    { "parameter": "width", "value": 50.1, "spec_min": 49.8, "spec_max": 50.2 }
  ],
  "defects": [
    { "type": "surface_scratch", "severity": "minor", "count": 2 }
  ]
}
```

Response:

```json
{
  "decision": "APPROVE",
  "confidence": 0.97,
  "auto_approved": true,
  "reasons": [
    "All measurements within specification",
    "Minor defects within acceptable threshold",
    "Supplier quality score: 94.5%"
  ]
}
```

## Decision Thresholds

| Confidence | Decision |
|------------|----------|
| ≥ 95% | Auto-approve |
| 20–95% | Manual review |
| ≤ 20% | Auto-reject |

## Train Model

```bash
POST /train
Content-Type: application/json

{
  "training_data_days": 90,
  "min_samples": 100
}
```

## Model Health

```bash
GET /model/health
```

Returns model accuracy, precision, recall, F1-score, and training metadata.

## Health

```bash
GET /health
```
