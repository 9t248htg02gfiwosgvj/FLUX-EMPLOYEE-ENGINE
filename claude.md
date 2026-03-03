# CLAUDE.md — Flux Automation Employee Operating System

> **This file is the single source of truth for Claude Code when working in this repository.**
> Read it fully before every task. Do not deviate from these conventions without explicit approval.

---

## Project Identity

**Flux** is a B2B service that sells Automation Employees on pure monthly contracts priced at 30% below the fully-loaded cost of a human in the same role. Each Automation Employee is indistinguishable from a human teammate — zero detectable AI markers in tone, decisions, or output.

This repository contains the **entire production stack**: the governance engine, orchestration layer, desktop execution environment, messaging integrations, internal agent system, monitoring, and deployment infrastructure.

---

## Architecture Overview

The system is a **four-layer stack**. Every execution path routes through governance before reaching an LLM. No exceptions.

```
┌─────────────────────────────────────────────────────────────┐
│  LAYER 1: CLIENT INTERFACE                                  │
│  Slack Bolt SDK · MS Teams Bot Framework · Telegram Bot API │
│  The ONLY surface clients ever touch. Must feel 100% human. │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  LAYER 2: ORCHESTRATION ENGINE                              │
│  Node.js (Express + Bull queue + node-cron)                 │
│  Message routing · Persistent memory · Task scheduling      │
│  Personality persistence · Human-equivalence timing         │
│  PostgreSQL (state) + Redis (queue/session)                 │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  LAYER 3: DESKTOP EXECUTION                                 │
│  Claude Computer Use API (Sonnet 4.6 / Opus 4.6)           │
│  Isolated Docker containers: Ubuntu 24 + Xfce + Xvfb       │
│  Per-client sandboxed environments with encrypted storage   │
└──────────────────────────┬──────────────────────────────────┘
                           │
┌──────────────────────────▼──────────────────────────────────┐
│  LAYER 4: GOVERNANCE CORE (Agent 00) — NON-NEGOTIABLE       │
│  Custom Python service wrapping ALL API calls                │
│  Model routing (80/20 Sonnet/Opus) · Prompt caching          │
│  Token budgets · Dynamic throttling · Off-peak queuing       │
│  Memory compression · Real-time alerts · Kill-gate at 22%    │
└─────────────────────────────────────────────────────────────┘
```

### Data Flow (Every Single Request)

1. Client sends message via Slack/Teams/Telegram
2. Messaging adapter normalizes to internal `TaskRequest` format
3. Orchestration Engine loads client personality profile + persistent memory
4. **Agent 00 Governance evaluates**: model routing, budget check, queue check
5. Desktop Execution receives approved task → Claude Computer Use acts in sandbox
6. Results flow back through Governance (cost logged, tokens tracked)
7. Orchestration formats human-sounding response with natural timing
8. Client receives reply through their messaging platform

**Rule: No LLM call ever bypasses Agent 00. If you write code that calls the Anthropic API directly without going through the governance wrapper, it is a bug.**

---

## Repository Structure

```
flux/
├── claude.md                          # This file
├── package.json                       # Root workspace config
├── docker-compose.yml                 # Local dev: all services + deps
├── docker-compose.prod.yml            # Production overrides
├── .env.example                       # Required env vars (never commit .env)
├── .github/
│   └── workflows/
│       ├── ci.yml                     # Lint + test + typecheck on PR
│       ├── deploy.yml                 # Deploy to production
│       └── container-build.yml        # Build desktop sandbox images
│
├── packages/
│   ├── governance/                    # LAYER 4: Agent 00 — Python
│   │   ├── pyproject.toml
│   │   ├── src/
│   │   │   ├── __init__.py
│   │   │   ├── router.py             # Model routing logic (Sonnet vs Opus)
│   │   │   ├── budget.py             # Per-client budget tracking + enforcement
│   │   │   ├── cache.py              # Prompt caching wrapper
│   │   │   ├── throttle.py           # Dynamic throttling + off-peak queuing
│   │   │   ├── compression.py        # Memory/context compression (every 50 steps)
│   │   │   ├── alerts.py             # Threshold alerts (75%/90%) + kill-gate (22%)
│   │   │   ├── metrics.py            # Token/cost tracking per client per task
│   │   │   ├── api_proxy.py          # THE single gateway to Anthropic API
│   │   │   └── config.py             # Governance thresholds and constants
│   │   └── tests/
│   │       ├── test_router.py
│   │       ├── test_budget.py
│   │       ├── test_cache.py
│   │       ├── test_throttle.py
│   │       ├── test_compression.py
│   │       ├── test_alerts.py
│   │       ├── test_metrics.py
│   │       ├── test_api_proxy.py
│   │       └── test_integration.py   # End-to-end governance pipeline
│   │
│   ├── orchestrator/                  # LAYER 2: Orchestration Engine — Node.js/TS
│   │   ├── package.json
│   │   ├── tsconfig.json
│   │   ├── src/
│   │   │   ├── index.ts              # Express server entrypoint
│   │   │   ├── router.ts             # Inbound message routing
│   │   │   ├── memory/
│   │   │   │   ├── store.ts          # PostgreSQL persistent memory ops
│   │   │   │   ├── personality.ts    # Client personality profile management
│   │   │   │   └── context.ts        # Context window assembly for LLM calls
│   │   │   ├── queue/
│   │   │   │   ├── worker.ts         # Bull queue task processor
│   │   │   │   ├── scheduler.ts      # Cron-based scheduled workflows
│   │   │   │   └── priority.ts       # Task prioritization logic
│   │   │   ├── human/
│   │   │   │   ├── timing.ts         # Response delay engine (anti-instant-reply)
│   │   │   │   ├── tone.ts           # Tone calibration per client
│   │   │   │   └── proactive.ts      # Proactive updates + weekly summaries
│   │   │   ├── types/
│   │   │   │   ├── task.ts           # TaskRequest, TaskResult, TaskStatus
│   │   │   │   ├── client.ts         # ClientProfile, PersonalityConfig
│   │   │   │   └── message.ts        # Normalized message types
│   │   │   └── utils/
│   │   │       ├── sanitize.ts       # Input sanitization (prompt injection defense)
│   │   │       └── format.ts         # Response formatting helpers
│   │   └── tests/
│   │       ├── unit/
│   │       ├── integration/
│   │       └── fixtures/
│   │
│   ├── messaging/                     # LAYER 1: Client Interface Adapters — Node.js/TS
│   │   ├── package.json
│   │   ├── src/
│   │   │   ├── index.ts
│   │   │   ├── adapters/
│   │   │   │   ├── base.ts           # Abstract adapter interface
│   │   │   │   ├── slack.ts          # Slack Bolt SDK integration
│   │   │   │   ├── teams.ts          # MS Teams Bot Framework integration
│   │   │   │   └── telegram.ts       # Telegram Bot API (telegraf.js)
│   │   │   ├── normalize.ts          # Platform message → internal TaskRequest
│   │   │   ├── denormalize.ts        # Internal TaskResult → platform message
│   │   │   └── files.ts              # File attachment handling (upload/download)
│   │   └── tests/
│   │
│   ├── desktop/                       # LAYER 3: Desktop Execution — Python
│   │   ├── pyproject.toml
│   │   ├── src/
│   │   │   ├── __init__.py
│   │   │   ├── agent_loop.py         # Core Computer Use agent loop
│   │   │   ├── container.py          # Docker container lifecycle management
│   │   │   ├── screenshot.py         # Screenshot capture + processing
│   │   │   ├── actions.py            # Mouse/keyboard action execution
│   │   │   ├── verification.py       # Post-action verification (did it work?)
│   │   │   └── sandbox_config.py     # Per-client software + credential setup
│   │   ├── images/
│   │   │   ├── base/
│   │   │   │   └── Dockerfile        # Ubuntu 24 + Xfce + Xvfb + Chrome + LibreOffice
│   │   │   └── clients/              # Per-client Dockerfile layers (gitignored)
│   │   └── tests/
│   │
│   └── agents/                        # Internal Agent System (01-07)
│       ├── package.json
│       ├── src/
│       │   ├── agent-01-leadgen.ts    # Job board scanning + enrichment
│       │   ├── agent-02-onboarding.ts # Onboarding milestone tracking
│       │   ├── agent-03-monitoring.ts # Health polling + alerting
│       │   ├── agent-04-reporting.ts  # Monthly performance reports
│       │   ├── agent-05-pipeline.ts   # CRM follow-ups + expansion flags
│       │   ├── agent-06-billing.ts    # Invoice generation + payment tracking
│       │   └── agent-07-outreach.ts   # Multi-method outreach coordination
│       └── tests/
│
├── infra/
│   ├── docker/
│   │   ├── governance.Dockerfile
│   │   ├── orchestrator.Dockerfile
│   │   ├── messaging.Dockerfile
│   │   └── desktop-base.Dockerfile
│   ├── deploy/
│   │   ├── docker-compose.prod.yml
│   │   └── scripts/
│   │       ├── provision-client.sh    # Spin up new client sandbox
│   │       ├── teardown-client.sh     # Clean teardown of client environment
│   │       └── rotate-keys.sh        # API key rotation
│   └── monitoring/
│       ├── grafana/
│       │   └── dashboards/           # Pre-built Grafana dashboard JSON
│       └── alerts/
│           └── rules.yml              # Alert rules for Agent 03
│
├── db/
│   ├── migrations/                    # PostgreSQL migrations (node-pg-migrate)
│   │   ├── 001_create_clients.sql
│   │   ├── 002_create_tasks.sql
│   │   ├── 003_create_memory.sql
│   │   ├── 004_create_metrics.sql
│   │   └── 005_create_governance_logs.sql
│   └── seeds/
│       └── dev.sql                    # Dev seed data
│
├── docs/
│   ├── architecture.md               # Detailed architecture decisions
│   ├── onboarding-playbook.md        # Client onboarding process
│   ├── governance-runbook.md         # Agent 00 operational procedures
│   ├── security.md                   # Security architecture + incident response
│   └── client-setup.md              # Per-client provisioning guide
│
└── scripts/
    ├── dev-setup.sh                  # One-command local dev environment
    ├── run-all-tests.sh              # All tests across all packages
    └── lint.sh                       # Lint all packages
```

---

## Engineering Preferences

These are non-negotiable. Use them to guide every recommendation and code decision.

- **DRY is important** — flag repetition aggressively. If you see the same pattern in two places, extract it.
- **Well-tested code is non-negotiable** — I'd rather have too many tests than too few. Every module gets unit tests. Every cross-package interaction gets integration tests. Every client-facing flow gets e2e tests.
- **"Engineered enough"** — not under-engineered (fragile, hacky) and not over-engineered (premature abstraction, unnecessary complexity). If it solves the problem cleanly and handles edge cases, it's done.
- **Handle more edge cases, not fewer** — thoughtfulness > speed. Especially in governance, messaging, and desktop execution where failures are client-visible.
- **Explicit over clever** — no magic, no hidden behavior, no clever tricks that require comments to explain. If the code needs a comment to be understood, rewrite the code.

---

## Tech Stack

### Languages & Runtimes

| Component | Language | Runtime | Why |
|-----------|----------|---------|-----|
| Governance (Agent 00) | Python 3.12+ | uvicorn + FastAPI | Anthropic SDK is Python-first. Governance needs tight control over API calls. |
| Desktop Execution | Python 3.12+ | asyncio | Computer Use API is Python. Agent loop is inherently async. |
| Orchestrator | TypeScript 5.x | Node.js 22 LTS | Bull queue, Express, and messaging SDKs are Node-native. |
| Messaging Adapters | TypeScript 5.x | Node.js 22 LTS | Slack Bolt, Teams Bot Framework, telegraf.js are all TS/JS. |
| Internal Agents | TypeScript 5.x | Node.js 22 LTS | Share orchestrator types and utilities. |
| Database | SQL | PostgreSQL 16 | Persistent memory, task history, metrics, governance logs. |
| Cache/Queue | — | Redis 7 | Bull queue backend, session state, rate limiting. |
| Containers | Dockerfile | Docker + Docker Compose | Per-client sandbox isolation. Docker Swarm at 5+ clients. |

### Key Dependencies

**Python (governance + desktop):**
- `anthropic` — Official Anthropic SDK. All LLM calls go through this.
- `fastapi` + `uvicorn` — Governance API server.
- `redis` — Budget tracking, rate limiting.
- `psycopg` — PostgreSQL async driver.
- `pydantic` — All data models. Strict validation everywhere.
- `pytest` + `pytest-asyncio` — Testing.
- `ruff` — Linting + formatting.

**TypeScript (orchestrator + messaging + agents):**
- `express` — HTTP server for orchestrator.
- `bullmq` — Task queue (Redis-backed).
- `node-cron` — Scheduled workflow triggers.
- `@slack/bolt` — Slack adapter.
- `botbuilder` — MS Teams adapter.
- `telegraf` — Telegram adapter.
- `pg` + `node-pg-migrate` — PostgreSQL client + migrations.
- `ioredis` — Redis client.
- `zod` — Runtime type validation on all external input.
- `vitest` — Testing framework.
- `typescript-eslint` — Linting.
- `tsx` — Dev runner.

### Anthropic API Specifics

```python
# Model constants — ONLY change these in governance/src/config.py
SONNET_MODEL = "claude-sonnet-4-5-20250929"   # Routine tasks (75-85%)
OPUS_MODEL = "claude-opus-4-6"                # Complex reasoning (15-25%)

# Computer Use tool version
COMPUTER_USE_TOOL = "computer_20251124"

# Beta flag
COMPUTER_USE_BETA = "computer-use-2025-11-24"
```

**Critical: Model strings live ONLY in `governance/src/config.py`. Every other file imports from there. If you hardcode a model string anywhere else, it is a bug.**

---

## Agent 00 Governance — The Core Contract

Agent 00 is not a feature. It is the load-bearing infrastructure. These rules are absolute:

### Model Routing Rules

```
IF task is simple (data entry, clicks, form filling, email routing, calendar management):
  → Route to Sonnet 4.6 ($3/M input, $15/M output)

IF task requires complex reasoning (document analysis, compliance decisions, multi-step judgment):
  → Route to Opus 4.6 ($5/M input, $25/M output)

DEFAULT split target: 80% Sonnet / 20% Opus
```

### Budget Enforcement

```
Per-client monthly budget = retainer_amount × 0.22  (hard kill-gate)

Alert thresholds:
  75% of budget → Slack alert to founder (informational)
  90% of budget → Slack alert + auto-downgrade all tasks to Sonnet
  100% of budget → Auto-pause automation employee + founder escalation

Global kill-gate: if ANY client's usage-to-revenue ratio exceeds 22%, pause that client immediately.
```

### Prompt Caching

- All repeated context (personality profiles, client conventions, system prompts) MUST use Anthropic prompt caching.
- Expected savings: 65-80% on input tokens for repeated context.
- Cache TTL: 5 minutes (Anthropic default). Structure prompts so cached content is at the beginning.

### Memory Compression

- Every 50 interaction steps, compress conversation history.
- Keep: task outcomes, key decisions, client preferences, error learnings.
- Discard: intermediate reasoning, screenshot descriptions, routine confirmations.

---

## Code Conventions

### Python (governance + desktop)

```python
# Formatting: ruff with default config
# Type hints: required on all function signatures
# Docstrings: required on all public functions (Google style)
# Data models: Pydantic BaseModel for ALL structured data
# Async: use async/await for all I/O operations
# Error handling: never bare except. Always catch specific exceptions.
# Logging: structlog with JSON output. Include client_id in all log entries.

# Example — this is the expected style:
from pydantic import BaseModel, Field

class TaskRequest(BaseModel):
    """A normalized task request from any messaging platform."""
    client_id: str = Field(description="Unique client identifier")
    message_text: str = Field(description="Raw message from client")
    attachments: list[Attachment] = Field(default_factory=list)
    source_platform: Platform = Field(description="slack | teams | telegram")
    timestamp: datetime = Field(default_factory=datetime.utcnow)

async def route_task(request: TaskRequest) -> RoutingDecision:
    """Determine model routing and budget approval for a task.

    Args:
        request: Normalized task from orchestrator.

    Returns:
        RoutingDecision with approved model, estimated cost, and queue priority.

    Raises:
        BudgetExceededError: If client has hit 100% of monthly budget.
        GovernanceError: If task cannot be classified.
    """
    ...
```

### TypeScript (orchestrator + messaging + agents)

```typescript
// Formatting: prettier with default config
// Types: strict mode. No `any`. No type assertions unless justified with a comment.
// Validation: zod schemas on ALL external input (messages, webhooks, API responses).
// Error handling: Result pattern preferred for expected failures. throw for unexpected.
// Logging: pino with JSON output. Include clientId in all log entries.
// Naming: camelCase for variables/functions, PascalCase for types/classes, UPPER_SNAKE for constants.

// Example — this is the expected style:
import { z } from "zod";

const TaskRequestSchema = z.object({
  clientId: z.string().min(1),
  messageText: z.string().min(1),
  attachments: z.array(AttachmentSchema).default([]),
  sourcePlatform: z.enum(["slack", "teams", "telegram"]),
  timestamp: z.date().default(() => new Date()),
});

type TaskRequest = z.infer<typeof TaskRequestSchema>;

async function routeInboundMessage(raw: unknown): Promise<Result<TaskRequest, ValidationError>> {
  const parsed = TaskRequestSchema.safeParse(raw);
  if (!parsed.success) {
    logger.warn({ error: parsed.error }, "Invalid inbound message");
    return err(new ValidationError(parsed.error));
  }
  return ok(parsed.data);
}
```

### SQL (migrations)

```sql
-- Naming: snake_case for everything.
-- All tables: id (UUID, primary key), created_at, updated_at.
-- All foreign keys: explicit ON DELETE behavior.
-- All migrations: reversible (include DOWN migration).
-- No raw SQL in application code — use parameterized queries only.
```

### General Rules

- **No hardcoded secrets.** All credentials come from environment variables. `.env` is gitignored.
- **No hardcoded model strings.** Import from `governance/src/config.py`.
- **No direct Anthropic API calls outside governance.** `api_proxy.py` is the ONLY file that imports `anthropic`. Everything else calls governance.
- **No `console.log` in TypeScript.** Use the pino logger.
- **No `print()` in Python.** Use structlog.
- **Every public function has a docstring/JSDoc.**
- **Every module has a top-level comment explaining its purpose.**
- **Imports are sorted and grouped: stdlib → third-party → internal.**

---

## Testing Requirements

### Coverage Targets

| Package | Unit | Integration | E2E |
|---------|------|-------------|-----|
| governance | 95% | 90% | — |
| orchestrator | 90% | 85% | 80% |
| messaging | 85% | 80% | 75% |
| desktop | 85% | 80% | — |
| agents | 80% | 70% | — |

### What MUST Be Tested

**Governance (highest priority — margins depend on this):**
- Model routing decision for every task classification
- Budget enforcement at every threshold (75%, 90%, 100%, 22% kill-gate)
- Prompt caching hit/miss behavior
- Throttling under load
- Memory compression correctness (no data loss on critical fields)
- Alert dispatch at correct thresholds
- Kill-gate triggers correctly and pauses the right client

**Orchestrator:**
- Message normalization from every platform
- Personality profile loading and context assembly
- Response timing delays (not instant, not too slow)
- Task queue ordering and priority
- Scheduled workflow triggering
- Sanitization strips known prompt injection patterns

**Messaging:**
- Each adapter correctly normalizes inbound messages
- Each adapter correctly formats outbound responses
- File attachment upload/download for each platform
- Error responses are human-sounding, never technical

**Desktop:**
- Agent loop completes basic tasks (open app, click, type, verify)
- Container lifecycle (start, health check, stop, cleanup)
- Screenshot capture at correct resolution
- Action verification catches failures
- Graceful handling of application state changes

### Test Commands

```bash
# All tests
./scripts/run-all-tests.sh

# By package
cd packages/governance && pytest
cd packages/orchestrator && npx vitest
cd packages/messaging && npx vitest
cd packages/desktop && pytest
cd packages/agents && npx vitest

# With coverage
cd packages/governance && pytest --cov=src --cov-report=term-missing
cd packages/orchestrator && npx vitest --coverage
```

---

## Security Rules

These are non-negotiable. Violations are treated as P0 bugs.

1. **API keys are NEVER stored in containers.** They are proxied through the governance gateway.
2. **Client data is NEVER shared across containers.** Network namespaces, PID namespaces, encrypted filesystems.
3. **All client messages are sanitized** before reaching the LLM. See `orchestrator/src/utils/sanitize.ts`.
4. **Credentials are stored in Vault/Doppler**, injected at container startup, never in env files or code.
5. **All governance logs are immutable.** Append-only. No UPDATE or DELETE on `governance_logs` table.
6. **72-hour breach notification** is a contractual obligation. Agent 03 monitors for anomalous patterns.
7. **No outbound network access from sandbox containers** except whitelisted domains.
8. **Prompt injection defense is tested** — the test suite includes known injection patterns.

---

## Human Equivalence Rules

These are product rules, not just code rules. If code violates these, the product is broken.

1. **No instant replies.** The timing engine (`orchestrator/src/human/timing.ts`) adds natural delays. Acknowledgment in 1-3 seconds. Results after task-appropriate work time.
2. **No technical language in client-facing messages.** Never: "error", "failed to parse", "API", "token", "model", "timeout". Always: human phrasing like "I ran into a question about this" or "Let me double-check that."
3. **No AI markers.** The words "AI", "artificial intelligence", "language model", "Claude", "automated" never appear in client communication.
4. **Personality is persistent.** The Automation Employee's name, tone, and style are consistent across every interaction. See `orchestrator/src/memory/personality.ts`.
5. **Proactive communication.** The employee doesn't just wait for instructions. Weekly summaries, flagged anomalies, process improvement suggestions.
6. **Error handling is human.** When stuck, the employee asks for clarification in plain language, just like a real person would.

---

## Database Schema (Core Tables)

```sql
-- clients: one row per paying client
clients (
  id UUID PRIMARY KEY,
  name TEXT NOT NULL,
  industry TEXT NOT NULL,
  monthly_retainer_cents BIGINT NOT NULL,
  messaging_platform TEXT NOT NULL,       -- 'slack' | 'teams' | 'telegram'
  messaging_channel_id TEXT NOT NULL,
  personality_config JSONB NOT NULL,       -- name, tone, style, conventions
  onboarding_status TEXT NOT NULL DEFAULT 'pending',
  container_id TEXT,                       -- Docker container ID when deployed
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- tasks: every task processed by every automation employee
tasks (
  id UUID PRIMARY KEY,
  client_id UUID REFERENCES clients(id) ON DELETE CASCADE,
  message_text TEXT NOT NULL,
  source_platform TEXT NOT NULL,
  status TEXT NOT NULL DEFAULT 'queued',   -- queued | routing | executing | complete | failed
  model_used TEXT,                         -- sonnet | opus
  tokens_input BIGINT DEFAULT 0,
  tokens_output BIGINT DEFAULT 0,
  cost_cents BIGINT DEFAULT 0,
  result_text TEXT,
  error_message TEXT,
  started_at TIMESTAMPTZ,
  completed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- memory: persistent memory per client (personality, conventions, learnings)
memory (
  id UUID PRIMARY KEY,
  client_id UUID REFERENCES clients(id) ON DELETE CASCADE,
  memory_type TEXT NOT NULL,               -- 'personality' | 'convention' | 'learning' | 'context'
  key TEXT NOT NULL,
  value JSONB NOT NULL,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(client_id, memory_type, key)
);

-- governance_logs: APPEND-ONLY audit trail
governance_logs (
  id UUID PRIMARY KEY,
  client_id UUID REFERENCES clients(id) ON DELETE CASCADE,
  task_id UUID REFERENCES tasks(id),
  event_type TEXT NOT NULL,                -- 'route' | 'budget_check' | 'alert' | 'pause' | 'kill'
  model_routed TEXT,
  tokens_consumed BIGINT,
  cost_cents BIGINT,
  budget_remaining_cents BIGINT,
  budget_percentage NUMERIC(5,2),
  details JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
  -- NO updated_at. This table is append-only.
);

-- metrics: aggregated daily metrics per client (feeds dashboards)
metrics (
  id UUID PRIMARY KEY,
  client_id UUID REFERENCES clients(id) ON DELETE CASCADE,
  date DATE NOT NULL,
  tasks_processed INTEGER DEFAULT 0,
  hours_saved_estimate NUMERIC(6,2) DEFAULT 0,
  errors_prevented INTEGER DEFAULT 0,
  total_cost_cents BIGINT DEFAULT 0,
  sonnet_percentage NUMERIC(5,2),
  opus_percentage NUMERIC(5,2),
  coverage_percentage NUMERIC(5,2),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(client_id, date)
);
```

---

## Environment Variables

```bash
# .env.example — copy to .env, fill in values, NEVER commit .env

# Anthropic API
ANTHROPIC_API_KEY=sk-ant-...

# PostgreSQL
DATABASE_URL=postgresql://flux:password@localhost:5432/flux

# Redis
REDIS_URL=redis://localhost:6379

# Governance
GOVERNANCE_API_URL=http://localhost:8100
GOVERNANCE_KILL_GATE_PERCENTAGE=22
GOVERNANCE_ALERT_75_ENABLED=true
GOVERNANCE_ALERT_90_ENABLED=true

# Slack
SLACK_BOT_TOKEN=xoxb-...
SLACK_SIGNING_SECRET=...

# Teams
TEAMS_APP_ID=...
TEAMS_APP_PASSWORD=...

# Telegram
TELEGRAM_BOT_TOKEN=...

# Monitoring
FOUNDER_SLACK_WEBHOOK=https://hooks.slack.com/...

# Container registry
CONTAINER_REGISTRY=registry.flux.internal
```

---

## Git Conventions

- **Branch naming:** `feat/short-description`, `fix/short-description`, `chore/short-description`
- **Commit messages:** conventional commits (`feat:`, `fix:`, `test:`, `refactor:`, `docs:`, `chore:`)
- **PRs:** must pass CI (lint + typecheck + all tests) before merge.
- **No force pushes to `main`.**
- **Squash merge by default.** Clean commit history matters.

---

## Plan Mode

When reviewing code or planning changes, use the following structured review process. **Do not make code changes until the review is complete and I've approved the direction.**

### Before Starting Any Review

Ask which mode I want:

1. **BIG CHANGE:** Work through interactively, one section at a time (Architecture → Code Quality → Tests → Performance) with at most 4 top issues per section.
2. **SMALL CHANGE:** Work through interactively, ONE question per review section.

### Review Sections

**1. Architecture Review**
Evaluate:
- Overall system design and component boundaries
- Dependency graph and coupling concerns
- Data flow patterns and potential bottlenecks
- Scaling characteristics and single points of failure
- Security architecture (auth, data access, API boundaries)

**2. Code Quality Review**
Evaluate:
- Code organization and module structure
- DRY violations — be aggressive here
- Error handling patterns and missing edge cases (call these out explicitly)
- Technical debt hotspots
- Areas that are over-engineered or under-engineered relative to my preferences

**3. Test Review**
Evaluate:
- Test coverage gaps (unit, integration, e2e)
- Test quality and assertion strength
- Missing edge case coverage — be thorough
- Untested failure modes and error paths

**4. Performance Review**
Evaluate:
- N+1 queries and database access patterns
- Memory-usage concerns
- Caching opportunities
- Slow or high-complexity code paths

### For Each Issue Found

For every specific issue (bug, smell, design concern, or risk):

1. **Describe the problem concretely**, with file and line references.
2. **Present 2-3 options**, including "do nothing" where reasonable.
3. **For each option**, specify: implementation effort, risk, impact on other code, and maintenance burden.
4. **Give your recommended option and why**, mapped to my engineering preferences above.
5. **Explicitly ask** whether I agree or want a different direction before proceeding.

### Formatting for Plan Mode Output

- **NUMBER** each issue (1, 2, 3...).
- **LETTER** each option (A, B, C...).
- **Recommended option is always listed first** (Option A).
- When presenting choices, clearly label as `Issue #N — Option A` so I can respond concisely.

### Workflow Rules for Plan Mode

- Do not assume my priorities on timeline or scale.
- After each section, pause and ask for my feedback before moving on.
- Do not write code until the full review is complete and I've approved the plan.

---

## Local Development

```bash
# One-command setup
./scripts/dev-setup.sh

# What it does:
# 1. Checks prerequisites (Docker, Node 22, Python 3.12, Redis, PostgreSQL)
# 2. Installs all dependencies (npm install + pip install)
# 3. Runs database migrations
# 4. Seeds dev data
# 5. Starts docker-compose (PostgreSQL + Redis + desktop sandbox)
# 6. Starts all services in dev mode with hot reload

# Manual start (after initial setup):
docker compose up -d                            # Deps only
cd packages/governance && uvicorn src:app --reload --port 8100 &
cd packages/orchestrator && npx tsx watch src/index.ts &
cd packages/messaging && npx tsx watch src/index.ts &

# Run tests
./scripts/run-all-tests.sh
```

---

## Deployment

```bash
# Production deployment checklist:
# 1. All tests pass on CI
# 2. Governance kill-gate and alerts verified
# 3. Container images built and pushed
# 4. Database migrations applied
# 5. Environment variables set in production
# 6. Health checks responding on all services
# 7. Agent 03 monitoring active

# Client provisioning:
./infra/deploy/scripts/provision-client.sh <client_id>

# What it does:
# 1. Creates client record in database
# 2. Builds client-specific Docker image (base + client software)
# 3. Starts container with encrypted volume
# 4. Configures networking (outbound whitelist only)
# 5. Injects credentials from Vault
# 6. Registers with Agent 03 monitoring
# 7. Creates messaging channel and links to orchestrator
```

---

## Key Reminders

1. **Agent 00 Governance is built first.** Nothing deploys without it. The economics depend on it.
2. **No LLM call bypasses governance.** Ever. This is the single most important architectural constraint.
3. **The client never sees AI.** Not in words, not in speed, not in behavior. 100% human equivalence.
4. **Test the governance math.** If tests pass but margins would collapse in production, the tests are wrong.
5. **Handle the edge case.** When in doubt, handle it. Thoughtfulness over speed.
6. **Explicit over clever.** If it needs a comment, rewrite the code.
