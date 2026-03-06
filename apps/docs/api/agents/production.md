---
id: production
title: Production Agent API
sidebar_position: 3
---

# Production Agent API

AI-powered manufacturing optimization agent.

## Endpoint

```
http://localhost:8082
```

## Schedule Optimization

```bash
POST /schedule
Content-Type: application/json

{
  "work_center_id": "WC-001",
  "horizon_days": 7,
  "objective": "minimize_changeover"
}
```

## OEE Analysis

```bash
POST /oee
Content-Type: application/json

{
  "line_id": "LINE-A",
  "period": "last_30_days"
}
```

Response:

```json
{
  "availability": 0.92,
  "performance": 0.88,
  "quality": 0.97,
  "oee": 0.786,
  "insights": [
    "Changeover time on LINE-A is 23% above benchmark",
    "Quality losses concentrated in first 30 minutes after shift change"
  ]
}
```

## Predictive Maintenance

```bash
POST /maintenance/predict
Content-Type: application/json

{
  "equipment_id": "CNC-001",
  "sensor_data": { "vibration": 2.3, "temperature": 78.5 }
}
```

## Health

```bash
GET /health
```
