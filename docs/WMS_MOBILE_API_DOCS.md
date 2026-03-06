# Daybooks WMS Mobile Scanner API Documentation

**Version:** 2.0.0  
**Last Updated:** January 7, 2026  
**Platform:** Flutter (iOS/Android)

---

## Table of Contents

1. [Overview](#overview)
2. [Core Services](#core-services)
3. [SAP Transaction Service](#sap-transaction-service)
4. [Voice Guidance Service](#voice-guidance-service)
5. [DataWedge Scanner Service](#datawedge-scanner-service)
6. [Cold Chain Service](#cold-chain-service)
7. [Enterprise Auth Service](#enterprise-auth-service)
8. [RFID Service](#rfid-service)
9. [Inventory Policy Service](#inventory-policy-service)
10. [AI Forecasting Service](#ai-forecasting-service)
11. [Configuration Reference](#configuration-reference)

---

## Overview

The Daybooks WMS Mobile Scanner is a cross-platform Flutter application providing SAP-equivalent warehouse management functionality on rugged mobile devices (Zebra TC/MC series, Honeywell CN/CK series) and consumer smartphones.

### Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Presentation Layer                       │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐           │
│  │Receiving│ │ Picking │ │Counting │ │Shipping │           │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘           │
├───────┼──────────┼──────────┼──────────┼───────────────────┤
│       │          │          │          │                    │
│  ┌────▼──────────▼──────────▼──────────▼────────────────┐  │
│  │              Riverpod State Management                │  │
│  └───────────────────────┬──────────────────────────────┘  │
│                          │                                  │
├──────────────────────────┼──────────────────────────────────┤
│                     Service Layer                           │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │   SAP    │ │  Voice   │ │DataWedge │ │  Cold    │      │
│  │ Trans    │ │ Guidance │ │ Scanner  │ │  Chain   │      │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐      │
│  │Enterprise│ │   RFID   │ │Inventory │ │    AI    │      │
│  │   Auth   │ │ Service  │ │  Policy  │ │Forecasting│     │
│  └──────────┘ └──────────┘ └──────────┘ └──────────┘      │
├─────────────────────────────────────────────────────────────┤
│                     Data Layer                              │
│  ┌──────────┐ ┌──────────┐ ┌──────────┐                    │
│  │   Hive   │ │   API    │ │  Sync    │                    │
│  │ Storage  │ │ Client   │ │ Service  │                    │
│  └──────────┘ └──────────┘ └──────────┘                    │
└─────────────────────────────────────────────────────────────┘
```

---

## Core Services

### Singleton Access Pattern

All services follow the singleton pattern with instance access:

```dart
// Access singleton instance
final service = ServiceName.instance;

// Initialize with optional config
await service.initialize(config: ServiceConfig(...));
```

### Common Patterns

```dart
// Stream-based event handling
service.eventStream.listen((event) {
  switch (event.type) {
    case EventType.success:
      // Handle success
      break;
    case EventType.error:
      // Handle error
      break;
  }
});

// Dispose when done
service.dispose();
```

---

## SAP Transaction Service

**File:** `lib/src/services/sap_transaction_service.dart`  
**Lines:** 1,335

### Purpose
Implements SAP-equivalent warehouse transactions including MIGO goods receipt, transfer orders (LT01/LT10), and material movements with full HU (Handling Unit) support.

### Movement Types

| Code | Description | SAP Equivalent |
|------|-------------|----------------|
| 101 | Goods Receipt for PO | MIGO GR |
| 102 | Return to Vendor | MIGO Return |
| 261 | Goods Issue to Production | MIGO GI |
| 311 | Transfer Posting | LT10 |
| 301 | Plant-to-Plant Transfer | MM STO |
| 601 | Goods Issue for Delivery | VL02N |

### Usage

```dart
final sapService = SAPTransactionService.instance;
await sapService.initialize();

// Create MIGO Goods Receipt
final migo = await sapService.createGoodsReceipt(
  referenceDocument: '4500000001',
  referenceDocumentType: 'PO',
  plant: 'P001',
  storageLocation: 'WH01',
  lineItems: [
    MIGOLineItem(
      lineNumber: '001',
      materialNumber: 'MAT-001',
      materialDescription: 'Blue Widget',
      quantity: 100,
      enteredQuantity: 100,
      unitOfMeasure: 'EA',
      baseUnitOfMeasure: 'EA',
      storageLocation: 'WH01',
      storageBin: 'A-01-01',
      batch: 'LOT-2024-001',
      expirationDate: DateTime(2025, 12, 31),
    ),
  ],
);

// Post transaction
final result = await sapService.postMIGO(migo);
if (result.success) {
  print('Material Document: ${result.materialDocument}');
}
```

### Transfer Orders

```dart
// Create Transfer Order
final to = await sapService.createTransferOrder(
  warehouse: 'WH01',
  movementType: '311',
  sourceStorageType: 'STOR',
  sourceStorageBin: 'A-01-01',
  destStorageType: 'PICK',
  destStorageBin: 'B-02-03',
  items: [
    TransferOrderItem(
      materialNumber: 'MAT-001',
      quantity: 50,
      unitOfMeasure: 'EA',
    ),
  ],
);

// Confirm Transfer Order
await sapService.confirmTransferOrder(
  transferOrderId: to.id,
  confirmedBy: 'user-1',
);
```

### API Reference

| Method | Parameters | Returns | Description |
|--------|------------|---------|-------------|
| `createGoodsReceipt()` | `referenceDocument`, `plant`, `lineItems`, ... | `MIGOTransaction` | Creates draft GR |
| `postMIGO()` | `MIGOTransaction` | `PostingResult` | Posts to SAP |
| `createTransferOrder()` | `warehouse`, `sourcebin`, `destBin`, `items` | `TransferOrder` | Creates TO |
| `confirmTransferOrder()` | `transferOrderId`, `confirmedBy` | `void` | Confirms TO |
| `getOpenTransferOrders()` | `warehouse`, `userId?` | `List<TransferOrder>` | Lists open TOs |

---

## Voice Guidance Service

**File:** `lib/src/services/voice_guidance_service.dart`  
**Lines:** 805

### Purpose
Provides hands-free voice-guided picking with TTS (text-to-speech) instructions and optional STT (speech-to-text) command recognition.

### Configuration

```dart
const config = VoiceGuidanceConfig(
  enabled: true,
  verbosity: VoiceVerbosity.standard,  // brief, standard, detailed
  speechRate: 1.0,                      // 0.5 - 2.0
  pitch: 1.0,                           // 0.5 - 2.0
  volume: 1.0,                          // 0.0 - 1.0
  language: 'en-US',
  enableVoiceCommands: true,
);
```

### Verbosity Levels

| Level | Example Output |
|-------|----------------|
| `brief` | "A-01-01, pick 5" |
| `standard` | "Go to bin A-01-01 and pick 5 units" |
| `detailed` | "Go to aisle A, rack 01, level 01. Pick 5 units of Blue Widget, lot 2024-001" |

### Usage

```dart
final voice = VoiceGuidanceService.instance;
await voice.initialize(config: config);

// Announce pick instruction
await voice.announcePickInstruction(
  location: 'A-01-02',
  quantity: 5,
  productName: 'Blue Widget',
  uom: 'EA',
  lotNumber: 'LOT-2024-001',
);

// Listen for voice commands
voice.commandStream.listen((command) {
  switch (command.type) {
    case VoiceCommandType.confirm:
      // User said "ready" or "confirm"
      confirmPick();
      break;
    case VoiceCommandType.repeat:
      // User said "repeat"
      voice.announcePickInstruction(...);
      break;
    case VoiceCommandType.shortPick:
      // User said "short 3"
      confirmShortPick(command.quantity);
      break;
    case VoiceCommandType.skip:
      // User said "skip"
      skipCurrentTask();
      break;
    case VoiceCommandType.help:
      // User said "help"
      voice.announceHelp();
      break;
  }
});
```

### Voice Commands

| Command | Aliases | Description |
|---------|---------|-------------|
| `confirm` | "ready", "done", "yes" | Confirm full quantity |
| `short N` | "short 5", "partial 3" | Confirm partial quantity |
| `repeat` | "say again", "what" | Repeat instruction |
| `skip` | "next", "pass" | Skip current task |
| `help` | - | List available commands |
| `cancel` | "stop", "quit" | Cancel current operation |

---

## DataWedge Scanner Service

**File:** `lib/src/services/datawedge_service.dart`  
**Lines:** 644

### Purpose
Integrates with Zebra DataWedge for hardware barcode scanning on rugged devices with graceful fallback to camera scanning on consumer devices.

### Supported Devices

| Manufacturer | Models | Connection |
|--------------|--------|------------|
| Zebra | TC21, TC26, TC52, TC57, TC72, TC77 | DataWedge Intent |
| Zebra | MC3300, MC9300 | DataWedge Intent |
| Honeywell | CT40, CT60, CK65 | Compatible Intent |
| Datalogic | Memor 10, Memor 20 | Compatible Intent |

### Configuration

```dart
const config = DataWedgeConfig(
  profileName: 'DaybooksScanner',
  intentAction: 'com.daybooks.scanner.SCAN',
  intentCategory: 'android.intent.category.DEFAULT',
  enableHardwareTrigger: true,
  enableSoftTrigger: true,
  enableAimType: true,
  decoderParams: {
    'code128': true,
    'code39': true,
    'ean13': true,
    'upca': true,
    'qrcode': true,
    'datamatrix': true,
    'gs1_128': true,
    'gs1_databar': true,
  },
  debounceDuration: Duration(milliseconds: 150),
);
```

### Usage

```dart
final scanner = DataWedgeService.instance;
final isAvailable = await scanner.initialize(config: config);

if (isAvailable) {
  // Listen for hardware scans
  scanner.barcodeStream.listen((result) {
    print('Barcode: ${result.rawValue}');
    print('Type: ${result.symbology}');
    
    // GS1 parsed data
    if (result.gs1Data != null) {
      print('GTIN: ${result.gs1Data.gtin}');
      print('Lot: ${result.gs1Data.lotNumber}');
      print('Expiry: ${result.gs1Data.expiryDate}');
    }
  });
  
  // Trigger soft scan
  await scanner.softTrigger();
} else {
  // Fall back to camera scanning
  useCameraScanner();
}
```

### GS1 Parsing

Automatically parses GS1-128 and GS1 DataMatrix barcodes:

| AI Code | Description | Example |
|---------|-------------|---------|
| 01 | GTIN-14 | 09501234567890 |
| 10 | Batch/Lot | LOT-2024-001 |
| 17 | Expiry (YYMMDD) | 251231 |
| 21 | Serial Number | SN12345 |
| 00 | SSCC | 003456789012345675 |

---

## Cold Chain Service

**File:** `lib/src/services/cold_chain_service.dart`  
**Lines:** 1,084

### Purpose
Monitors temperature-controlled inventory with BLE sensor integration, excursion detection, and GDP-compliant audit trails.

### Temperature Ranges

| Name | Min °C | Max °C | Typical Use |
|------|--------|--------|-------------|
| Deep Frozen | -80 | -60 | Vaccines, biologics |
| Frozen | -25 | -15 | Frozen foods |
| Refrigerated | 2 | 8 | Pharmaceuticals, dairy |
| Cool | 8 | 15 | Some vaccines |
| Ambient | 15 | 25 | General storage |

### Usage

```dart
final coldChain = ColdChainService.instance;
await coldChain.initialize();

// Define temperature requirements
final refrigeratedRange = TemperatureRange(
  name: 'Refrigerated',
  minCelsius: 2.0,
  maxCelsius: 8.0,
  warningThresholdCelsius: 1.0,  // Warn at 3°C or 7°C
);

// Connect BLE sensor
await coldChain.connectSensor(
  macAddress: 'AA:BB:CC:DD:EE:FF',
  type: TemperatureSensorType.bleLogger,
);

// Monitor readings
coldChain.readingStream.listen((reading) {
  print('Temp: ${reading.temperatureCelsius}°C');
  
  if (reading.isExcursion) {
    alertOperator(reading);
  }
});

// Assign sensor to Handling Unit
await coldChain.assignSensorToHU(
  sensorId: 'sensor-1',
  handlingUnitId: 'HU-001',
  materialNumber: 'VACCINE-001',
  batchNumber: 'LOT-2024-001',
);

// Generate GDP-compliant report
final report = await coldChain.generateGDPReport(
  handlingUnitId: 'HU-001',
  startDate: DateTime.now().subtract(Duration(hours: 24)),
  endDate: DateTime.now(),
);
```

### Excursion Handling

```dart
coldChain.excursionStream.listen((excursion) {
  print('EXCURSION DETECTED!');
  print('Type: ${excursion.type}');  // high or low
  print('Temperature: ${excursion.temperature}°C');
  print('Duration: ${excursion.durationMinutes} minutes');
  
  // Log to audit trail
  await coldChain.logExcursion(excursion);
  
  // Notify quality team
  await notifyQualityTeam(excursion);
});
```

---

## Enterprise Auth Service

**File:** `lib/src/services/enterprise_auth_service.dart`  
**Lines:** 923

### Purpose
Implements OAuth 2.0 with PKCE for secure authentication, supporting enterprise identity providers (Microsoft Entra ID, Okta, SAP BTP) with biometric authentication.

### Supported Providers

| Provider | Authorization Endpoint Pattern |
|----------|-------------------------------|
| Microsoft Entra ID | `login.microsoftonline.com/{tenant}/oauth2/v2.0/authorize` |
| Okta | `{domain}.okta.com/oauth2/default/v1/authorize` |
| SAP BTP | `{subdomain}.authentication.{region}.hana.ondemand.com/oauth/authorize` |
| Auth0 | `{domain}.auth0.com/authorize` |
| Keycloak | `{server}/realms/{realm}/protocol/openid-connect/auth` |

### Configuration

```dart
final config = OAuthConfig(
  clientId: 'your-client-id',
  authorizationEndpoint: 'https://login.microsoftonline.com/tenant/oauth2/v2.0/authorize',
  tokenEndpoint: 'https://login.microsoftonline.com/tenant/oauth2/v2.0/token',
  callbackScheme: 'daybooks',
  scopes: ['openid', 'profile', 'email', 'offline_access'],
  additionalParameters: {
    'prompt': 'select_account',
  },
);
```

### Usage

```dart
final auth = EnterpriseAuthService.instance;
await auth.initialize(config: config);

// Start OAuth flow
final result = await auth.login();
if (result.success) {
  print('User: ${result.user.name}');
  print('Email: ${result.user.email}');
  
  // Enable biometric for quick re-auth
  if (await auth.canUseBiometric()) {
    await auth.enableBiometric();
  }
}

// Subsequent logins with biometric
final biometricResult = await auth.authenticateWithBiometric();

// Listen for auth events
auth.events.listen((event) {
  switch (event.type) {
    case AuthEventType.sessionExpired:
      showLoginScreen();
      break;
    case AuthEventType.tokenRefreshed:
      // Session extended
      break;
  }
});

// Logout
await auth.logout();
```

### MDM Compliance

```dart
// Check MDM compliance before allowing login
final compliance = await auth.checkMDMCompliance();
if (!compliance.isCompliant) {
  showComplianceError(compliance.violations);
  return;
}
```

---

## RFID Service

**File:** `lib/src/services/rfid_service.dart`  
**Lines:** 1,700

### Purpose
Provides comprehensive RFID scanning for bulk inventory operations, supporting UHF readers (Zebra, Impinj), HF/NFC tags, and handheld sleds.

### Supported Readers

| Type | Examples | Protocol |
|------|----------|----------|
| Sled | Zebra RFD8500, TSL 1128, AsReader | Bluetooth |
| Fixed | Impinj Speedway, Zebra FX9600 | TCP/IP |
| Handheld | Zebra MC3330R | Native SDK |
| NFC | Built-in NFC | Android NFC API |

### Usage

```dart
final rfid = RFIDService.instance;
await rfid.initialize();

// Connect to Zebra sled
final connection = await rfid.connectReader(
  type: RFIDReaderType.zebraSled,
  deviceId: 'RFD8500-1234',
);

// Configure inventory settings
final settings = RFIDInventorySettings(
  sessionFlag: RFIDSession.s1,
  powerLevel: 27.0,  // dBm
  antennas: [1, 2],
  filterMask: '3034*',  // Only SGTIN-96 tags
);

// Start inventory scan
await rfid.startInventory(
  settings: settings,
  onTagRead: (tag) {
    print('EPC: ${tag.epc}');
    print('RSSI: ${tag.rssi} dBm');
    
    // Parse SGTIN
    final sgtin = rfid.parseSGTIN96(tag.epc);
    if (sgtin != null) {
      print('GTIN: ${sgtin.gtin}');
      print('Serial: ${sgtin.serialNumber}');
    }
  },
);

// Stop after 10 seconds
await Future.delayed(Duration(seconds: 10));
await rfid.stopInventory();

// Get unique tag count
print('Tags found: ${rfid.cachedTags.length}');
```

### EPC Encoding Types

| Type | Header | Description |
|------|--------|-------------|
| SGTIN-96 | 30 | Serialized GTIN |
| SSCC-96 | 31 | Serial Shipping Container Code |
| GRAI-96 | 33 | Global Returnable Asset ID |
| GIAI-96 | 34 | Global Individual Asset ID |

---

## Inventory Policy Service

**File:** `lib/src/services/inventory_policy_service.dart`  
**Lines:** 841

### Purpose
Enforces picking policies (FEFO, FIFO, LIFO) for regulatory compliance in pharmaceutical, food, and other controlled industries.

### Policies

| Policy | Description | Use Case |
|--------|-------------|----------|
| FEFO | First Expired, First Out | Pharmaceuticals, food |
| FIFO | First In, First Out | General warehouse |
| LIFO | Last In, First Out | Building materials |
| LEFO | Last Expired, First Out | Specific scenarios |

### Usage

```dart
final policy = InventoryPolicyService.instance;
await policy.initialize(config: PolicyConfig(
  defaultPolicy: PickingPolicy.fefo,
  enforceMinRemainingShelfLife: Duration(days: 90),
  allowPolicyOverride: false,
  quarantinePeriodDays: 3,
));

// Load inventory for location
policy.refreshInventory('SKU-001', [
  InventoryLot(
    lotNumber: 'LOT-001',
    expiryDate: DateTime(2025, 6, 30),
    receivedDate: DateTime(2024, 1, 15),
    availableQuantity: 50,
    location: 'A-01-01',
  ),
  InventoryLot(
    lotNumber: 'LOT-002',
    expiryDate: DateTime(2025, 3, 31),
    receivedDate: DateTime(2024, 2, 1),
    availableQuantity: 30,
    location: 'A-01-02',
  ),
]);

// Get recommended lot for picking (FEFO = earliest expiry)
final recommendation = policy.getRecommendedLot(
  sku: 'SKU-001',
  requiredQuantity: 25,
);

print('Pick from: ${recommendation.selectedLots.first.lot.lotNumber}');
// Output: "Pick from: LOT-002" (expires March 2025 vs June 2025)

// Validate a pick selection
final validation = policy.validatePick(
  sku: 'SKU-001',
  selectedLotNumber: 'LOT-001',  // Not FEFO-compliant
  selectedQuantity: 25,
);

if (!validation.isValid) {
  print('Warning: ${validation.warnings}');
  // "Selecting LOT-001 violates FEFO policy. LOT-002 expires earlier."
}
```

---

## AI Forecasting Service

**File:** `lib/src/services/ai_forecasting_service.dart`  
**Lines:** 1,476

### Purpose
Provides AI-powered demand forecasting, stock-out prediction, and reorder recommendations for warehouse operations.

### Models

| Model | Description | Use Case |
|-------|-------------|----------|
| Prophet | Facebook's time-series | Seasonal demand |
| ARIMA | Auto-regressive | Short-term |
| Exponential Smoothing | Weighted average | Stable demand |
| ML Ensemble | Combined models | Complex patterns |

### Usage

```dart
final ai = AIForecastingService.instance;
await ai.initialize();

// Generate demand forecast
final forecast = await ai.forecastDemand(
  sku: 'SKU-001',
  horizonDays: 30,
  method: ForecastMethod.prophet,
);

print('Forecast for next 30 days:');
for (final day in forecast.predictions) {
  print('${day.date}: ${day.quantity} units (±${day.confidence95}%)');
}

// Predict stock-outs
final stockOutRisk = await ai.predictStockOut(
  sku: 'SKU-001',
  currentStock: 150,
);

if (stockOutRisk.probability > 0.7) {
  print('HIGH RISK: ${stockOutRisk.daysUntilStockOut} days to stock-out');
  print('Suggested reorder: ${stockOutRisk.suggestedReorderQuantity}');
}

// Get reorder recommendations
final recommendations = await ai.getReorderRecommendations(
  warehouse: 'WH01',
  leadTimeDays: 14,
  safetyStockDays: 7,
);

for (final rec in recommendations) {
  print('${rec.sku}: Order ${rec.quantity} by ${rec.orderByDate}');
}
```

---

## Configuration Reference

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DAYBOOKS_API_URL` | Backend API endpoint | - |
| `DAYBOOKS_SOCKET_URL` | WebSocket endpoint | - |
| `DAYBOOKS_TENANT_ID` | Multi-tenant identifier | - |
| `DAYBOOKS_OAUTH_CLIENT_ID` | OAuth client ID | - |

### Storage Keys (Hive)

| Box Name | Purpose |
|----------|---------|
| `auth` | OAuth tokens, user session |
| `settings` | App configuration |
| `transactions` | Offline transaction queue |
| `inventory` | Local inventory cache |
| `audit_log` | FDA 21 CFR Part 11 audit trail |
| `sync` | Sync status and metadata |

### Error Handling

All services use a consistent error model:

```dart
class ServiceError {
  final String code;
  final String message;
  final dynamic details;
  final StackTrace? stackTrace;
}

// Usage
try {
  await service.operation();
} on ServiceError catch (e) {
  logger.error('${e.code}: ${e.message}', e.details);
}
```

---

## Migration Guide

### From 1.x to 2.0

1. **Service Initialization**: All services now require explicit `initialize()` call
2. **Config Classes**: Use typed config classes instead of Map parameters
3. **Event Streams**: Unified event stream pattern across all services
4. **Error Handling**: ServiceError replaces individual exception types

---

*For support, contact: support@daybooks.com*
