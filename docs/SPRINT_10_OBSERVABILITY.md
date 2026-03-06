# Sprint 10: Integration, Testing & Production Observability

## Overview

This sprint delivers comprehensive testing, monitoring, and production-readiness infrastructure for all Python AI agent services. The deliverables ensure enterprise-grade reliability, security, and observability.

## Deliverables Summary

### 1. Unified Telemetry Setup ✅
**Location:** `services/shared/src/daybooks_shared/telemetry/setup.py`

Single-function setup for all observability:

```python
from daybooks_shared.telemetry import setup_telemetry
from fastapi import FastAPI

app = FastAPI()
telemetry = setup_telemetry(app, service_name="demand-agent")

# Access components
logger = telemetry["logger"]
metrics = telemetry["metrics"]
tracer = telemetry["tracer"]
```

**Features:**
- Structured JSON logging with context propagation
- Prometheus metrics with HTTP, DB, ML prediction tracking
- OpenTelemetry distributed tracing
- Automatic health endpoints (`/health`, `/live`, `/ready`)
- TelemetryMiddleware for request/response logging
- Correlation ID propagation (X-Request-ID, X-Trace-ID, X-Tenant-ID)

### 2. Integration Test Framework ✅
**Location:** `services/tests/integration/`

End-to-end testing utilities for Python services:

```python
from services.tests.integration import (
    service_client,
    test_context,
    assert_json_response,
    DEMAND_AGENT_CONFIG,
)

@pytest.mark.asyncio
async def test_forecast_generation():
    async with test_context() as ctx:
        async with service_client(DEMAND_AGENT_CONFIG) as client:
            response = await client.post(
                "/demand/forecast",
                json=payload,
                headers=ctx.headers,
            )
            data = assert_json_response(response)
```

**Test Suites:**
- `test_demand_agent.py` - Demand forecasting workflows
- `test_qa_agent.py` - QA inspection decisions, ML model management
- `test_supply_chain_agent.py` - SCM planning, optimization

### 3. Contract Testing (Pact) ✅
**Location:** `services/tests/contract/`

Consumer-driven contracts between TypeScript backend and Python services:

```python
# Consumer tests define contracts
class TestBackendToDemandAgentContract:
    def test_generate_forecast(self, pact):
        (pact
         .given("product TEST-001 exists")
         .upon_receiving("a forecast generation request")
         .with_request("POST", "/demand/forecast", ...)
         .will_respond_with(200, body=expected_response))
```

**Contracts Defined:**
- TypeScript Backend → Demand Agent
- TypeScript Backend → QA Agent
- TypeScript Backend → Supply Chain Agent

### 4. Load Testing (Locust) ✅
**Location:** `services/tests/load/locustfile.py`

Performance testing for Python services:

```bash
# Run individual service test
locust -f services/tests/load/locustfile.py DemandAgentUser \
       --host=http://localhost:8001 \
       --users=100 --spawn-rate=10 --run-time=5m --headless

# Run mixed workload test
locust -f services/tests/load/locustfile.py MixedWorkloadUser \
       --host=http://localhost:8000 \
       --users=200 --spawn-rate=20 --run-time=10m --headless
```

**User Classes:**
- `DemandAgentUser` - Forecast generation, actuals updates
- `QAAgentUser` - Inspection decisions, ML model stats
- `SupplyChainAgentUser` - Inventory optimization, anomaly detection
- `MixedWorkloadUser` - Combined realistic workload

### 5. ML Model Monitoring ✅
**Location:** `services/shared/src/daybooks_shared/ml/monitoring.py`

Comprehensive ML monitoring with drift detection:

```python
from daybooks_shared.ml import get_ml_monitor

monitor = get_ml_monitor()

# Log prediction
monitor.log_prediction(
    model_id="qa-classifier",
    model_version="1.0.0",
    input_features={"thickness": 10.0, "width": 50.0},
    prediction="APPROVE",
    confidence=0.95,
    latency_ms=45.2,
)

# Detect drift
drift = monitor.detect_drift("qa-classifier")
for feature, result in drift.items():
    if result.drift_detected:
        print(f"Drift detected in {feature}: p-value={result.p_value}")

# Get performance metrics
perf = monitor.get_performance("qa-classifier", hours=24)
print(f"Auto-approval rate: {perf.accuracy}")
print(f"P95 latency: {perf.p95_latency_ms}ms")
```

**Features:**
- Prediction logging with tenant/request context
- Kolmogorov-Smirnov drift detection
- Performance metrics (latency, accuracy, error rate)
- Baseline management with configurable window size

### 6. Circuit Breaker & Resilience ✅
**Location:** `services/shared/src/daybooks_shared/resilience/`

Reliability patterns for microservices:

```python
from daybooks_shared.resilience import (
    CircuitBreaker,
    retry,
    bulkhead,
    RateLimiter,
)

# Circuit breaker
cb = CircuitBreaker("external-api", failure_threshold=5, recovery_timeout=30.0)

@cb
async def call_external_api():
    ...

# Retry with exponential backoff
@retry(max_attempts=3, backoff=2.0, jitter=True)
async def flaky_operation():
    ...

# Bulkhead for concurrency limiting
@bulkhead(max_concurrent=10, timeout=30.0)
async def limited_operation():
    ...

# Rate limiter
limiter = RateLimiter(rate=100, burst=10)

@limiter
async def rate_limited_call():
    ...
```

**Patterns:**
- `CircuitBreaker` - States: CLOSED → OPEN → HALF_OPEN
- `retry` - Exponential backoff with jitter
- `Bulkhead` - Concurrency limiting with queue
- `RateLimiter` - Token bucket rate limiting

### 7. Security Hardening ✅
**Location:** `services/shared/src/daybooks_shared/security/hardening.py`

Production security utilities:

```python
from daybooks_shared.security import (
    Sanitizer,
    SecurityHeadersMiddleware,
    RequestSigner,
    SecurityAuditor,
    setup_security_middleware,
)

# Input sanitization
sanitized = Sanitizer.sanitize_html(user_input)
is_xss = Sanitizer.detect_xss(user_input)
is_sqli = Sanitizer.detect_sql_injection(user_input)

# Security middleware
setup_security_middleware(
    app,
    enable_security_headers=True,
    enable_cors=True,
    cors_origins=["https://app.daybooks.com"],
)

# Request signing
signer = RequestSigner(secret_key="...", max_age_seconds=300)
signature = signer.sign(method="POST", path="/api/data", body='...')
is_valid = signer.verify(signature, method="POST", path="/api/data", body='...')

# Audit logging
auditor = get_security_auditor()
auditor.log_authentication(success=True, user_id="...", ip_address="...")
auditor.log_data_access(user_id="...", tenant_id="...", resource="customers", action="read")
```

**Features:**
- XSS/SQL injection detection
- Security headers middleware (CSP, HSTS, X-Frame-Options)
- IP filtering middleware
- HMAC request signing
- Security audit logging

### 8. CI/CD Pipeline ✅
**Location:** `.github/workflows/python-ci.yml`

GitHub Actions workflow for Python services:

```yaml
Jobs:
- lint          # Ruff linter + Pyright type checker
- test          # Unit tests with coverage
- integration   # Integration tests (main branch only)
- security      # Bandit + pip-audit scans
- contract      # Pact consumer tests
- build-images  # Docker image builds
```

**Features:**
- Ruff linting and formatting
- Pyright type checking
- pytest with coverage
- Bandit security scanning
- pip-audit dependency scanning
- Docker image builds with caching
- Webhook notifications

### 9. Kubernetes Deployments ✅
**Location:** `deploy/k8s/`

Production-ready K8s manifests:

```bash
kubectl apply -f deploy/k8s/demand-agent.yaml -n daybooks-agents
kubectl apply -f deploy/k8s/qa-agent.yaml -n daybooks-agents
kubectl apply -f deploy/k8s/supply-chain-agent.yaml -n daybooks-agents
```

**Resources per Service:**
- Deployment with rolling updates
- ConfigMap for environment config
- Secret for credentials
- Service (ClusterIP)
- ServiceAccount
- HorizontalPodAutoscaler
- PodDisruptionBudget
- NetworkPolicy

**Security Hardening:**
- Non-root user (UID 1000)
- Read-only root filesystem
- Dropped capabilities
- Resource limits
- Pod anti-affinity
- Zone spread constraints

## Running Tests

### Unit Tests
```bash
cd services
pytest shared/tests/ -v --cov=shared/src
```

### Integration Tests
```bash
# Start services first
docker-compose -f docker-compose.agents.yml up -d

# Run tests
pytest services/tests/integration/ -v -m integration
```

### Contract Tests
```bash
pytest services/tests/contract/ -v
```

### Load Tests
```bash
# Web UI
locust -f services/tests/load/locustfile.py --host=http://localhost:8001

# Headless
locust -f services/tests/load/locustfile.py DemandAgentUser \
       --host=http://localhost:8001 \
       --users=100 --spawn-rate=10 --run-time=5m --headless
```

## Metrics & Monitoring

### Prometheus Metrics
Each service exposes metrics at `/metrics`:
- `http_requests_total` - Request count by method, path, status
- `http_request_duration_seconds` - Request latency histogram
- `ml_predictions_total` - ML prediction count by model
- `ml_prediction_duration_seconds` - ML inference latency
- `circuit_breaker_state` - Circuit breaker state gauge

### Distributed Tracing
Services propagate trace context via headers:
- `X-Trace-ID` - Trace identifier
- `X-Span-ID` - Span identifier
- `X-Request-ID` - Request correlation ID

Configure OTLP endpoint:
```bash
export OTLP_ENDPOINT=http://otel-collector:4317
```

### Health Checks
- `/health` - Comprehensive health with uptime
- `/live` - Kubernetes liveness probe
- `/ready` - Kubernetes readiness probe

## Files Created/Modified

### New Files
- `services/shared/src/daybooks_shared/telemetry/setup.py`
- `services/tests/integration/__init__.py`
- `services/tests/integration/framework.py`
- `services/tests/integration/test_demand_agent.py`
- `services/tests/integration/test_qa_agent.py`
- `services/tests/integration/test_supply_chain_agent.py`
- `services/tests/contract/__init__.py`
- `services/tests/contract/test_consumer_contracts.py`
- `services/tests/load/__init__.py`
- `services/tests/load/locustfile.py`
- `services/shared/src/daybooks_shared/ml/monitoring.py`
- `services/shared/src/daybooks_shared/resilience/__init__.py`
- `services/shared/src/daybooks_shared/resilience/circuit_breaker.py`
- `services/shared/src/daybooks_shared/security/hardening.py`
- `.github/workflows/python-ci.yml`
- `deploy/k8s/demand-agent.yaml`
- `deploy/k8s/qa-agent.yaml`
- `deploy/k8s/supply-chain-agent.yaml`
- `docs/SPRINT_10_OBSERVABILITY.md`

### Modified Files
- `services/shared/src/daybooks_shared/telemetry/__init__.py`
- `services/shared/src/daybooks_shared/ml/__init__.py`
- `services/shared/src/daybooks_shared/security/__init__.py`

## Next Steps

1. **Run Integration Tests** - Verify all services communicate correctly
2. **Execute Load Tests** - Establish performance baselines
3. **Deploy to Staging** - Test K8s manifests in staging environment
4. **Configure Monitoring** - Connect Prometheus/Grafana dashboards
5. **Enable Alerting** - Set up PagerDuty/webhook alerts for critical metrics
