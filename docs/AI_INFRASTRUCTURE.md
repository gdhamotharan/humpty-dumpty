# AI Infrastructure — LiteLLM Unified Gateway

## Overview

All 37 Daybooks AI agents route inference through a single **LiteLLM proxy** at `http://litellm:4000`.  The proxy presents an OpenAI-compatible API and forwards requests to the correct cloud provider (Anthropic, OpenAI, Google) based on the model name in the request.

```
┌──────────────┐      ┌──────────────┐
│  DaybooksIQ Agent │──┐   │  CRM Agent   │──┐
└──────────────┘  │   └──────────────┘  │
                  ▼                     ▼
              ┌──────────────────────────────┐
              │   LiteLLM Proxy  :4000       │
              │   (config.yaml)              │
              └──────┬───────┬───────┬───────┘
                     │       │       │
              ┌──────▼──┐ ┌──▼────┐ ┌▼────────┐
              │Anthropic│ │OpenAI │ │Google AI │
              │Claude   │ │GPT    │ │Gemini   │
              └─────────┘ └───────┘ └─────────┘
```

## Model Tiers

| Tier         | Model ID            | Provider   | Use Case                           |
|-------------|---------------------|------------|-------------------------------------|
| REASONING   | claude-opus-4-6     | Anthropic  | Complex analysis, compliance, audit |
| STRUCTURED  | gpt-5.2             | OpenAI     | JSON extraction, structured output  |
| MULTIMODAL  | gemini-3-pro        | Google     | Image/doc analysis, multimodal      |
| FAST        | gpt-4o-mini         | OpenAI     | Quick summaries, chat, low-latency  |
| FAST_CLAUDE | claude-haiku        | Anthropic  | Fast Claude for simple tasks        |
| FAST_GEMINI | gemini-flash        | Google     | Fast Gemini for simple tasks        |
| EMBEDDING   | text-embedding-3-large | OpenAI  | Vector embeddings for search        |

## Quick Start

### 1. Set API Keys

```bash
cp .env.ai.example .env
# Edit .env and add your provider API keys
```

### 2. Start the Gateway

```bash
# With all agents
docker compose -f docker-compose.agents.yml up -d

# Just the gateway for testing
docker compose -f docker-compose.agents.yml up -d litellm
```

### 3. Test It

```bash
curl http://localhost:4000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer sk-daybooks-litellm-dev-key" \
  -d '{
    "model": "gpt-4o-mini",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

## Python Client (All Agents)

```python
from daybooks_shared.ai import get_ai_client, ModelTier

ai = get_ai_client("my-agent-name")

# Simple completion
response = await ai.complete("Summarize this safety report...")

# Choose tier
response = await ai.complete(
    "Analyze compliance risks...",
    model=ModelTier.REASONING,  # → Claude Opus 4.6
)

# Structured JSON
data = await ai.complete_json(
    "Extract entities from this text...",
    schema={"name": "str", "score": "float"},
)

# Embeddings
vectors = await ai.embed(["document 1", "document 2"])

# Streaming
async for chunk in ai.stream("Generate report..."):
    print(chunk, end="")
```

## TypeScript Client (Express Backend)

```typescript
import { ai, ModelTier } from '../services/litellm-client';

// Simple completion
const result = await ai.complete('Summarize this order...');

// With tier selection
const analysis = await ai.complete(
  'Analyze this financial data...',
  ModelTier.REASONING,
);

// Structured JSON
const entities = await ai.completeJson<{ name: string; score: number }>(
  'Extract entities from this text...',
);

// Embeddings
const vectors = await ai.embed(['document 1', 'document 2']);
```

## Wired Agents

| Agent | Integration Point | What It Does |
|-------|-------------------|--------------|
| **DaybooksIQ** (`/forecast`) | Forecast insights | LLM generates executive narrative for forecast results |
| **CRM** (`/api/chat`) | Conversational agent | Replaces FakeListLLM with real LLM for natural-language CRM queries |
| **EHS** (`/api/v1/predictions/forecast`) | Safety predictions | LLM generates executive safety briefing from trend data |

All three degrade gracefully — if the LiteLLM proxy is unavailable, they fall back to their existing heuristic/rule-based responses with zero downtime.

## Configuration Files

| File | Purpose |
|------|---------|
| `services/litellm/config.yaml` | Model definitions, routing, caching, budget limits |
| `services/litellm/Dockerfile` | LiteLLM container image |
| `services/shared/src/daybooks_shared/ai.py` | Python AI client (~570 lines) |
| `backend/src/services/litellm-client.ts` | TypeScript AI client (~290 lines) |
| `.env.ai.example` | Environment variable template |
| `docker-compose.agents.yml` | LiteLLM service + agent wiring |

## Cost Controls

- **Budget cap**: $500/month (configurable in `config.yaml`)
- **Redis caching**: Identical prompts cached for 1 hour (saves 30-50% on repetitive queries)
- **Model tiering**: Use `FAST` tier by default, `REASONING` only when needed
- **Usage tracking**: Per-agent, per-tenant usage available at `GET /ai/usage` on the orchestrator

## Switching to Local GPU Later

To route specific models to a local Ollama/vLLM instance:

1. Uncomment the `local/` models in `services/litellm/config.yaml`
2. Set `OLLAMA_API_BASE=http://your-gpu-server:11434` in `.env`
3. Restart: `docker compose -f docker-compose.agents.yml up -d litellm`

No agent code changes required — the LiteLLM proxy handles the routing.
