# Structured Logging Guide

> Enterprise-grade observability for the Daybooks Platform

## Overview

The Daybooks Platform implements structured logging across all services using industry-standard practices:

- **Backend**: Winston logger with JSON format and OpenTelemetry integration
- **Frontend**: Browser logger with server-side forwarding
- **Package**: `@daybooks/ts-observability` for shared logging utilities

## Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                         Frontend (Browser)                          │
│  ┌─────────────────┐    ┌──────────────────┐    ┌───────────────┐   │
│  │  BrowserLogger  │───▶│   Log Buffer     │───▶│  sendBeacon/  │   │
│  │                 │    │  (batching)      │    │  fetch API    │   │
│  └─────────────────┘    └──────────────────┘    └───────┬───────┘   │
└─────────────────────────────────────────────────────────┼───────────┘
                                                          │
                                                          ▼
┌─────────────────────────────────────────────────────────────────────┐
│                         Backend Services                            │
│  ┌─────────────────┐    ┌──────────────────┐    ┌───────────────┐   │
│  │ /api/v1/logs    │───▶│  Winston Logger  │───▶│   Transports  │   │
│  │ (rate-limited)  │    │  (structured)    │    │               │   │
│  └─────────────────┘    └──────────────────┘    └───────┬───────┘   │
└─────────────────────────────────────────────────────────┼───────────┘
                                                          │
                           ┌──────────────────────────────┼──────────┐
                           │                              ▼          │
                           │  ┌───────────┐    ┌───────────────────┐ │
                           │  │  Console  │    │   CloudWatch /    │ │
                           │  │  (dev)    │    │   Loki / Elastic  │ │
                           │  └───────────┘    └───────────────────┘ │
                           │           Log Destinations              │
                           └─────────────────────────────────────────┘
```

## Backend Logging

### Basic Usage

```typescript
import { logger, createRequestLogger, createContextLogger } from '@/utils/logger';

// Simple logging
logger.info('Application started');
logger.error('Failed to connect to database', { error: err.message });

// With request context (in route handlers)
const log = createRequestLogger(req);
log.info('Processing order', { orderId: '123' });

// With custom context
const jobLogger = createContextLogger({ 
  jobId: 'job-123', 
  queue: 'notifications' 
});
jobLogger.info('Job started');
```

### Log Levels

| Level | Value | Use Case |
|-------|-------|----------|
| `error` | 50 | Unhandled exceptions, failed operations, critical errors |
| `warn` | 40 | Retries, degraded performance, approaching limits, deprecations |
| `info` | 30 | Business events, state changes, API calls, audit events |
| `http` | 25 | HTTP request/response logging |
| `debug` | 20 | Detailed operation flow, variable values (disabled in production) |

### Specialized Loggers

```typescript
import { auditLog, perfLog, securityLog, categorizedLog, LogCategory } from '@/utils/logger';

// Audit logging (compliance)
auditLog('CREATE', 'Order', 'order-123', { 
  items: 5, 
  total: 499.99 
}, { 
  tenantId: 'tenant-1', 
  userId: 'user-abc' 
});

// Performance logging
perfLog('database_query', 150, true, { query: 'SELECT * FROM orders' });

// Security logging
securityLog('LOGIN_SUCCESS', true, { 
  method: 'SSO' 
}, { 
  userId: 'user-abc', 
  ip: '192.168.1.1' 
});

// Categorized logging
categorizedLog('info', LogCategory.API, 'External API called', { 
  service: 'payment-gateway',
  duration: 234 
});
```

### Trace Context

All logs automatically include OpenTelemetry trace context when available:

```json
{
  "level": "info",
  "message": "Order created",
  "timestamp": "2024-01-15T10:30:00.000Z",
  "trace_id": "abc123def456...",
  "span_id": "span789...",
  "service": "daybooks-backend",
  "orderId": "order-123"
}
```

## Frontend Logging

### Installation

The browser logger is available via `@daybooks/ts-observability/browser`:

```typescript
import { initializeBrowserLogger, getBrowserLogger } from '@daybooks/ts-observability/browser';

// Initialize at app startup
initializeBrowserLogger({
  serviceName: 'daybooks-web',
  environment: process.env.NODE_ENV,
  enableServerForwarding: true,
  serverEndpoint: '/api/v1/logs',
  batchSize: 10,
  flushInterval: 5000,
});

// Get logger instance
const logger = getBrowserLogger();
```

### React Integration

```tsx
// providers/LoggerProvider.tsx
import { createContext, useContext, useMemo } from 'react';
import { 
  BrowserLogger, 
  initializeBrowserLogger, 
  createLoggerContextValue 
} from '@daybooks/ts-observability/browser';

const LoggerContext = createContext<ReturnType<typeof createLoggerContextValue> | null>(null);

export function LoggerProvider({ children }: { children: React.ReactNode }) {
  const value = useMemo(() => {
    const logger = initializeBrowserLogger({
      serviceName: 'daybooks-web',
      environment: process.env.NODE_ENV || 'development',
      enableServerForwarding: process.env.NODE_ENV === 'production',
    });
    return createLoggerContextValue(logger);
  }, []);

  return (
    <LoggerContext.Provider value={value}>
      {children}
    </LoggerContext.Provider>
  );
}

export const useLogger = () => {
  const context = useContext(LoggerContext);
  if (!context) throw new Error('useLogger must be used within LoggerProvider');
  return context;
};
```

### Usage in Components

```tsx
function OrderPage() {
  const { info, error, action, pageView, apiCall } = useLogger();

  useEffect(() => {
    pageView('/orders');
  }, []);

  const handleSubmit = async () => {
    action('submit_order');
    
    const start = performance.now();
    try {
      const response = await fetch('/api/orders', { method: 'POST' });
      apiCall('POST', '/api/orders', response.status, performance.now() - start);
      
      info('Order submitted successfully', { orderId: response.id });
    } catch (err) {
      error('Failed to submit order', err, { form: 'order-form' });
    }
  };

  return (/* ... */);
}
```

### Error Boundary Integration

```tsx
class ErrorBoundary extends React.Component {
  componentDidCatch(error: Error, errorInfo: React.ErrorInfo) {
    getBrowserLogger().componentError(
      this.constructor.name,
      error,
      { componentStack: errorInfo.componentStack }
    );
  }
}
```

### Web Vitals

```typescript
import { onCLS, onINP, onLCP, onFCP, onTTFB } from 'web-vitals';
import { getBrowserLogger } from '@daybooks/ts-observability/browser';

const logger = getBrowserLogger();

onCLS((metric) => logger.webVital('CLS', metric.value, metric.rating));
onINP((metric) => logger.webVital('INP', metric.value, metric.rating));
onLCP((metric) => logger.webVital('LCP', metric.value, metric.rating));
onFCP((metric) => logger.webVital('FCP', metric.value, metric.rating));
onTTFB((metric) => logger.webVital('TTFB', metric.value, metric.rating));
```

## Log Forwarding API

### Endpoint: `POST /api/v1/logs`

Receives batched logs from frontend clients.

**Request:**
```json
{
  "service": "daybooks-web",
  "logs": [
    {
      "level": "info",
      "message": "User clicked submit",
      "timestamp": "2024-01-15T10:30:00.000Z",
      "context": {
        "component": "OrderForm",
        "userId": "user-123"
      }
    }
  ]
}
```

**Response:**
```json
{
  "success": true,
  "processed": 10,
  "errors": 0
}
```

### Rate Limiting

- 60 requests per minute per IP
- Max 100 log entries per batch
- Max 10KB message size

### Endpoint: `POST /api/v1/logs/error`

Immediate error reporting for critical frontend errors.

**Request:**
```json
{
  "message": "Uncaught TypeError: Cannot read property 'x' of undefined",
  "stack": "TypeError: Cannot read property 'x' of undefined\n    at OrderForm...",
  "componentStack": "\n    in OrderForm\n    in ErrorBoundary",
  "url": "https://app.daybooks.ai/orders",
  "context": {
    "userId": "user-123"
  }
}
```

## Sensitive Data Redaction

The following fields are automatically redacted:

- `password`, `secret`, `token`
- `apiKey`, `api_key`
- `authorization`, `Authorization`
- `cookie`, `Cookie`
- `creditCard`, `credit_card`
- `ssn`, `socialSecurityNumber`
- `accessToken`, `access_token`
- `refreshToken`, `refresh_token`
- `privateKey`, `private_key`

### Custom Redaction

```typescript
// Backend: Add paths to Winston format
const customRedactFormat = format((info) => {
  if (info.customSecret) {
    info.customSecret = '[REDACTED]';
  }
  return info;
});
```

## ESLint Configuration

Console statements are now errors to enforce structured logging:

```javascript
// eslint.config.mjs
rules: {
  "no-console": ["error", { 
    "allow": ["warn", "error"] 
  }]
}
```

### Migrating from console.log

Run the console removal script:

```powershell
# Generate report
.\scripts\remove-console.ps1 -Mode report

# Replace with logger calls (dry run)
.\scripts\remove-console.ps1 -Mode replace -DryRun

# Replace with logger calls
.\scripts\remove-console.ps1 -Mode replace

# Or comment out for manual review
.\scripts\remove-console.ps1 -Mode comment
```

## Production Configuration

### Environment Variables

```env
# Log level (trace, debug, info, warn, error)
LOG_LEVEL=info

# Service identification
SERVICE_NAME=daybooks-backend
APP_VERSION=1.0.0

# CloudWatch (optional)
CLOUDWATCH_LOG_GROUP=/daybooks/production
CLOUDWATCH_LOG_STREAM=backend
AWS_REGION=us-east-1

# Loki (optional)
LOKI_URL=http://loki:3100
LOKI_TENANT_ID=daybooks
```

### Log Aggregation

#### CloudWatch Logs

```typescript
// Add CloudWatch transport in production
import WinstonCloudWatch from 'winston-cloudwatch';

if (process.env.NODE_ENV === 'production') {
  logger.add(new WinstonCloudWatch({
    logGroupName: process.env.CLOUDWATCH_LOG_GROUP,
    logStreamName: process.env.CLOUDWATCH_LOG_STREAM,
    awsRegion: process.env.AWS_REGION,
    jsonMessage: true,
  }));
}
```

#### Grafana Loki

```yaml
# docker-compose.yml
services:
  loki:
    image: grafana/loki:2.9.0
    ports:
      - "3100:3100"
    
  grafana:
    image: grafana/grafana:10.0.0
    ports:
      - "3000:3000"
    environment:
      - GF_EXPLORE_ENABLED=true
```

## Querying Logs

### CloudWatch Insights

```sql
-- Error rate by service
fields @timestamp, @message
| filter level = 'error'
| stats count(*) as errors by service
| sort errors desc

-- Slow requests
fields @timestamp, path, duration_ms
| filter duration_ms > 1000
| sort duration_ms desc
| limit 20
```

### Grafana Loki (LogQL)

```logql
# All errors in the last hour
{service="daybooks-backend"} | json | level="error"

# Frontend errors
{source="browser"} | json | type="frontend_error"

# Slow API calls
{service="daybooks-backend"} | json | duration_ms > 500
```

## Best Practices

### DO ✅

- Use structured logging with context objects
- Include correlation IDs for distributed tracing
- Log at appropriate levels
- Use specialized loggers (audit, security, perf)
- Redact sensitive data before logging

### DON'T ❌

- Use `console.log` in production code
- Log sensitive data (passwords, tokens, PII)
- Log large objects without truncation
- Create excessive debug logs in production
- Ignore error logs in production

## Troubleshooting

### Logs not appearing in CloudWatch

1. Check IAM permissions for CloudWatch Logs
2. Verify log group and stream names
3. Check AWS region configuration

### High log volume

1. Increase log level in production (`LOG_LEVEL=warn`)
2. Enable sampling in browser logger (`sampleRate: 0.1`)
3. Filter out noisy paths (health checks, static assets)

### Missing correlation IDs

1. Ensure tracing middleware is applied before route handlers
2. Check OpenTelemetry SDK initialization
3. Verify `X-Request-ID` and `X-Correlation-ID` headers are propagated

## Related Documentation

- [Observability Architecture](../performance/OBSERVABILITY.md)
- [OpenTelemetry Integration](./TRACING.md)
- [Security Logging Requirements](../security/AUDIT_LOGGING.md)
