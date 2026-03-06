# Daybooks Print Server - Enterprise Label Printing

## Overview

The Daybooks Print Server is a FastAPI-based microservice that provides enterprise-grade label printing capabilities with Zebra printer support. It handles ZPL code generation, print queue management, and integrates seamlessly with the Daybooks ERP platform.

## Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                      Daybooks Web Application                         │
│                    (Next.js Frontend)                            │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Daybooks Backend API                             │
│                  (Express + TypeScript)                          │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │              Print Service (printService.ts)             │   │
│  │  • Type-safe API client                                  │   │
│  │  • Request/Response transformation                       │   │
│  │  • Error handling & retries                              │   │
│  └────────────────────────────┬────────────────────────────┘   │
└────────────────────────────────┼────────────────────────────────┘
                                 │ HTTP/REST
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Daybooks Print Server                             │
│                  (Python FastAPI on :8006)                       │
│                                                                  │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │   ZPL       │  │   Print     │  │   Printer   │             │
│  │   Engine    │  │   Queue     │  │   Driver    │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
│                                                                  │
│  ┌─────────────────────────────────────────────────────────┐   │
│  │                    Label Templates                        │   │
│  │  • Shipping (4x6)    • Location (2x1)    • Asset (2x1)   │   │
│  │  • Product (2x1)     • Pallet (4x6)                       │   │
│  └─────────────────────────────────────────────────────────┘   │
└────────────────────────────────┬────────────────────────────────┘
                                 │ TCP/9100
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Zebra Printers                               │
│  • ZT411/ZT421 Industrial    • ZD420/ZD621 Desktop              │
│  • ZT230 Mid-Range           • GK420d/GC420d Entry              │
└─────────────────────────────────────────────────────────────────┘
```

## Features

### Label Types

| Type | Size | Use Case |
|------|------|----------|
| **Shipping** | 4x6" | Outbound packages, carrier labels |
| **Product** | 2x1" | Inventory items, SKU labels |
| **Location** | 2x1" | Warehouse bins, storage locations |
| **Pallet** | 4x6" | Pallet shipping, SSCC barcodes |
| **Asset** | 2x1" | Fixed asset tracking |

### Barcode Support

- **1D Barcodes**: CODE128, CODE39, EAN13, UPC, GS1-128
- **2D Barcodes**: QR Code, DataMatrix

### Printer Support

- **Network**: TCP/IP on port 9100 (ZPL direct)
- **USB**: Direct connection via system device
- **Discovery**: Automatic network scanning

### Print Queue

- Priority-based job scheduling (1-10)
- Retry logic with exponential backoff
- Job status tracking
- Redis persistence (optional)

## API Reference

### Print Endpoints

#### POST /print
Print a label

```json
{
  "label_type": "shipping",
  "data": {
    "from_name": "Daybooks Corp",
    "from_address": "123 Main St",
    "from_city": "San Francisco",
    "from_state": "CA",
    "from_zip": "94102",
    "to_name": "Customer Inc",
    "to_address": "456 Oak Ave",
    "to_city": "Los Angeles",
    "to_state": "CA",
    "to_zip": "90001",
    "tracking_number": "1Z999AA10123456784",
    "carrier": "UPS",
    "service": "Ground",
    "weight": "5.2 lbs",
    "packages": "1/1",
    "barcode": "1Z999AA10123456784"
  },
  "printer_ip": "192.168.1.100",
  "copies": 1,
  "priority": 5
}
```

Response:
```json
{
  "success": true,
  "job_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "message": "Print job queued (1 copy)",
  "queue_position": 3
}
```

#### POST /print/batch
Print multiple labels

```json
{
  "labels": [
    { "label_type": "product", "data": {...} },
    { "label_type": "product", "data": {...} }
  ],
  "printer_ip": "192.168.1.100"
}
```

#### GET /print/{job_id}/status
Get print job status

Response:
```json
{
  "job_id": "a1b2c3d4...",
  "status": "COMPLETED",
  "label_type": "shipping",
  "copies": 1,
  "created_at": "2024-01-15T10:30:00Z",
  "completed_at": "2024-01-15T10:30:05Z",
  "retry_count": 0
}
```

### Preview Endpoints

#### POST /print (with preview_only: true)
Generate label preview without printing

```json
{
  "label_type": "shipping",
  "data": {...},
  "preview_only": true
}
```

Response includes `preview_url` for PNG image.

### Printer Management

#### GET /printers/discover
Discover printers on network

#### POST /printers/{ip}/test
Send test print to printer

#### GET /printers/{ip}/status
Get printer status

#### POST /printers/{ip}/calibrate
Calibrate printer for label sensing

#### POST /printers/{ip}/settings
Configure printer (darkness, speed)

### Queue Management

#### GET /queue/stats
Get queue statistics

Response:
```json
{
  "queued": 5,
  "printing": 1,
  "completed": 150,
  "failed": 2,
  "total_today": 153,
  "avg_print_time_ms": 1250
}
```

## Configuration

### Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `HOST` | 0.0.0.0 | Server bind address |
| `PORT` | 8006 | Server port |
| `DEBUG` | false | Enable debug mode |
| `REDIS_URL` | redis://localhost:6379/0 | Redis URL for queue |
| `REDIS_ENABLED` | true | Enable Redis queue |
| `DEFAULT_PRINTER_IP` | - | Default printer IP |
| `LABEL_DPI` | 203 | Label DPI (203 or 300) |
| `MAX_RETRIES` | 3 | Max print retries |
| `RETRY_DELAY` | 2.0 | Delay between retries (s) |

### Docker Deployment

```yaml
# docker-compose.yml
services:
  print-server:
    build: ./services/print-server
    ports:
      - "8006:8006"
    environment:
      - DEFAULT_PRINTER_IP=192.168.1.100
      - LABEL_DPI=203
      - REDIS_ENABLED=true
      - REDIS_URL=redis://redis:6379
```

## Label Templates

### Shipping Label (4x6")

```
┌──────────────────────────────────┐
│ FROM:                            │
│ Company Name                     │
│ 123 Street Address               │
│ City, ST 12345                   │
├──────────────────────────────────┤
│ ┌────────────────────────────┐   │
│ │ TO:                        │   │
│ │ Recipient Name        [QR] │   │
│ │ 456 Delivery Address       │   │
│ │ City, ST 67890             │   │
│ └────────────────────────────┘   │
│ CARRIER: UPS    SERVICE: Ground  │
│ WEIGHT: 5.2 lbs  PKGS: 1/1      │
│                                  │
│ ║│║│║║│║│║│║│║│║│║│║│║│║│║│║     │
│       1Z999AA10123456784         │
└──────────────────────────────────┘
```

### Product Label (2x1")

```
┌────────────────────────┐
│ Product Name Here      │
│ SKU: ABC-12345    25 EA│
│ LOT: L123   EXP: 12/25 │
│ ║│║│║│║│║│║│║│║│║│║│   │
│     ABC-12345          │
└────────────────────────┘
```

### Location Label (2x1")

```
┌────────────────────────┐
│      A-01-02-03        │
│ WH: Main    Zone: A    │
│ Aisle: 01  Bay: 02-03  │
│ ║│║│║│║│║│║│║│║│║│║│   │
│      A-01-02-03        │
└────────────────────────┘
```

### Pallet Label (4x6")

```
┌──────────────────────────────────┐
│ PALLET: PLT-2024-001234          │
│                                  │
│ DESTINATION:                     │
│ ABC Distribution Center          │
│ Los Angeles, CA 90001            │
│                                  │
│ PACKAGES: 24    WEIGHT: 450 lbs  │
│ PO: PO-12345    SO: SO-67890     │
│                                  │
│ CONTENTS: Mixed SKUs             │
│ ⚠️ FRAGILE - HANDLE WITH CARE    │
│                                  │
│ ║│║│║│║│║│║│║│║│║│║│║│║│║│║│║│   │
│ (00) 1 0123456 0000000001 2      │
│                                  │
│ ║│║│║│║│║│║│║│║│║│║│║│║│║│║     │
│       PLT-2024-001234            │
└──────────────────────────────────┘
```

### Asset Label (2x1")

```
┌────────────────────────┐
│ ASSET: FA-2024-001234  │
│ Dell Latitude 5520     │
│ Category: IT Equipment │
│ S/N: ABC123  LOC: IT-01│
│ ║│║│║│║│║│║  ▄▄▀▀▄▄   │
│ FA-2024-001234  ▀▀▄▄▀▀ │
└────────────────────────┘
```

## TypeScript Integration

### Backend Service

```typescript
import { PrintService, LabelType } from '../services/printService';

const printService = new PrintService();

// Print shipping label
const response = await printService.printShippingLabel({
  fromName: 'Daybooks Corp',
  fromStreet: '123 Main St',
  fromCity: 'San Francisco',
  fromState: 'CA',
  fromZip: '94102',
  toName: 'Customer Inc',
  toStreet: '456 Oak Ave',
  toCity: 'Los Angeles',
  toState: 'CA',
  toZip: '90001',
  trackingNumber: '1Z999AA10123456784',
  carrier: 'UPS',
}, {
  printerIp: '192.168.1.100',
  copies: 1,
});

console.log(`Job ID: ${response.jobId}`);
```

### Express Routes

```typescript
import printRoutes from './routes/print.routes';

app.use('/api/print', printRoutes);
```

## Printer Setup

### Zebra ZT411/ZT421

1. Connect printer to network
2. Configure static IP via front panel
3. Verify port 9100 is accessible
4. Test with: `echo "^XA^FO50,50^A0N,50,50^FDTest^FS^XZ" | nc printer-ip 9100`

### Calibration

After loading new label stock:
```bash
POST /printers/192.168.1.100/calibrate
```

### Darkness Adjustment

For thermal transfer printing:
```bash
POST /printers/192.168.1.100/settings?darkness=20
```

## Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| Connection timeout | Printer offline | Check network/power |
| Blank labels | Wrong darkness | Increase darkness setting |
| Misaligned print | Calibration needed | Run calibrate command |
| Queue stuck | Printer error | Check printer status |

### Logging

Set `LOG_LEVEL=DEBUG` for detailed output:
```
2024-01-15 10:30:00 - print_server - INFO - ✅ Print Server ready
2024-01-15 10:30:05 - queue - DEBUG - Enqueued job abc123 with priority 5
2024-01-15 10:30:06 - queue - INFO - 🖨️ Processing print job abc123
2024-01-15 10:30:07 - queue - INFO - ✅ Print job abc123 completed in 1.25s
```

## Performance

- **Throughput**: ~60 labels/minute per printer
- **Queue capacity**: 1,000 jobs (configurable)
- **Preview generation**: ~500ms via Labelary API
- **Average print time**: 1-2 seconds per label

## Security

- API authentication via JWT (configure in backend)
- Printer discovery limited to configured network
- Job data not persisted beyond retention period
- No sensitive data in ZPL code

## License

Proprietary - Daybooks Technologies
