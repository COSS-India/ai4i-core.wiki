# Architecture Documentation

> This page is a summary. The authoritative, code-anchored architecture docs live in the
> repo itself and are kept current with every release:
> [docs/architecture/00-overview.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/00-overview.md) ·
> [01-auth-service.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/01-auth-service.md) ·
> [02-platform-core-service.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/02-platform-core-service.md) ·
> [03-inference-service.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/03-inference-service.md)

## System Overview

**AI4I-Core** is a multi-tenant AI inference platform built as **three FastAPI
microservices** behind an **APISIX** gateway (a Next.js dev-server proxy in local
development), sharing a PostgreSQL/Redis data plane. Business writes go straight to
PostgreSQL; only inference trace spans flow on a separate telemetry lane through Kafka.

Unlike some earlier per-modality microservice designs, **every inference task type (NMT,
ASR, TTS, NER, OCR, transliteration, language/speaker/audio diarization, LLM chat) is
served by one consolidated `inference-service`** — not separate ASR/TTS/NMT containers.

```mermaid
flowchart TB
    Portal["Portal (Next.js, simple-ui)"] --> GW["APISIX Gateway"]

    GW --> AUTH["auth-service :8081"]
    GW --> CORE["platform-core-service :8095"]
    GW --> INF["inference-service :8090"]

    AUTH --> PG[("PostgreSQL")]
    CORE --> PG
    AUTH -.-> REDIS[("Redis")]
    CORE -.-> REDIS
    INF -.-> REDIS

    INF -- "resolve serviceId" --> CORE
    INF --> BK["Triton / OpenAI-compatible backends"]

    KAFKA_CONSUMER["kafka-consumers<br/>(payperuse_consumer)"] --> PG
    INF -. "ai-inference span" .-> KAFKA_CONSUMER
    INF -. "trace spans" .-> OBS["Kafka -> Fluent Bit -> OpenSearch"]
```

## Core Services

| Service | Port | Database | Responsibility |
|---|---|---|---|
| **auth-service** | `8081` | `ai4iplatform_auth` | AuthN/AuthZ, users, tenants, RBAC (5 roles), API keys, OAuth2 (Google); the only service that issues/verifies JWTs (RS256); backs the gateway's `/auth/validate` forward-auth check |
| **platform-core-service** | `8095` | `ai4iplatform_core` | Model & service registry, endpoint validation, alert management (PromQL definitions synced to Prometheus/Alertmanager), telemetry trace query (`/telemetry/traces/search` over OpenSearch), Pay-Per-Use (tiers, quotas, budgets, usage/spend) |
| **inference-service** | `8090` | stateless (no business DB) | Unified polymorphic inference over Triton / OpenAI-compatible backends; the only service that emits OpenTelemetry trace spans |

A fourth, non-HTTP component consumes billing events asynchronously:

| Component | Role |
|---|---|
| **kafka-consumers** (`services/kafka-consumers`, `payperuse_consumer`) | Reads `ai-inference` spans off Kafka, debits the tenant's Pay-Per-Use wallet, records per-task-type usage/cost, and fires budget/quota-exhausted and threshold-crossing notifications. Runs as a background consumer process, not a request-serving API. |

### Frontend

**Portal / Simple UI** (`frontend/simple-ui`, port `3000`) — a Next.js + React + TypeScript
reference web client exercising every service's APIs.

## Request Path

Every external request is authorized at the gateway by calling auth-service's
`/auth/validate` (forward-auth), which returns identity headers the downstream service
trusts — permission checks are centralized here, not re-checked per service.

```mermaid
sequenceDiagram
    participant P as Portal
    participant GW as APISIX Gateway
    participant A as auth-service
    participant S as platform-core / inference-service
    participant DB as PostgreSQL

    P->>GW: Request + Bearer JWT or API key
    GW->>A: GET /auth/validate (forward-auth)
    A->>A: Verify JWT (RS256) / API key + resolve RBAC permission
    A-->>GW: 200 + X-User-ID, X-Tenant-ID
    GW->>S: Forward request + identity headers
    S->>DB: Read / write (tenant-scoped)
    DB-->>S: Rows
    S-->>GW: Response
    GW-->>P: Response
```

## Telemetry Lane (separate from the request path)

Only **inference-service** wires up tracing. Each inference call emits an OpenTelemetry
span carrying `tenantId` + `task_type`, exported to Kafka topic `kafka-topic-otel-trace`.
From there it splits two ways:

- **Fluent Bit → OpenSearch `traces-*`** — queried via platform-core's
  `/telemetry/traces/search`.
- **`payperuse_consumer` (kafka-consumers)** — reads the same `ai-inference` span to bill
  the tenant's wallet and update per-task-type usage.

auth-service and platform-core-service are **logging-only** (structured JSON logs shipped
by Fluent Bit) — they do not emit traces or expose a Prometheus scrape endpoint.
inference-service is the only service scraped by Prometheus (`/enterprise/metrics`).

## Database Schema

### `ai4iplatform_auth` (auth-service)
- **users**, **tenants**, **tenant_plans** (JSONB quota/rate-limit/allowed-services config)
- **roles**, **permissions** (many-to-many; 5 roles: `ADMIN`, `USER`, `GUEST`,
  `MODERATOR`, `TENANT_ADMIN`)
- **api_key** — API key records (32-char hex keys, cached/validated via Redis)
- **refresh_token**, **verification** (email verification / password reset tokens)

### `ai4iplatform_core` (platform-core-service)
- **mm_models**, **mm_services** — the model/service registry
- **alert definitions, routing rules, alert history**
- **ppu_tiers**, **ppu_tier_quotas**, **ppu_tenant_tier_assignments**, **ppu_quota_usage**,
  **ppu_alert_thresholds**, **ppu_alert_sent_log** — Pay-Per-Use domain (tiers, quotas,
  budgets, usage/spend tracking, proactive threshold alerts)

**Redis** holds JWT/API-key validation cache + revocation flags, per-tenant
budget/quota-exhausted flags, per-email password-reset rate limits, OAuth state, and
model/service resolution caches — it is **not** used for HTTP-level rate limiting.

## Security Architecture

### Authentication flow
1. Client sends a JWT (interactive login) or API key (`Authorization: Bearer ...`) to the
   gateway.
2. APISIX calls auth-service's `GET /auth/validate` as a forward-auth subrequest.
3. auth-service verifies the JWT (RS256, rotating keys, JWKS) or looks up the API key
   (Redis-cached; falls back to PostgreSQL on a cache miss), resolves the required
   permission from `api_permissions.json`, and returns `X-User-ID` / `X-Tenant-ID`.
4. APISIX injects those headers into the forwarded request; downstream services trust
   them and do not re-check permissions in-process.

### Rate limiting
**Rate limiting is entirely owned by the APISIX gateway** — its configuration, values,
and enforcement live in the gateway layer, external to this repository. No service in
this codebase stores, edits, or enforces request-rate limits in application code.

### Password & token security
- **Argon2id** password hashing with a per-user salt.
- **RS256** JWTs with key rotation (≥10 keys) and a JWKS endpoint.
- Per-tenant data isolation; `TENANT_ADMIN` is scoped to its own tenant.

## Scalability Considerations

- All three application services are **stateless** — session/validation state lives in
  Redis, not in-process — so they can be scaled horizontally behind the gateway.
- `inference-service` runs natively (not in the Docker Compose stack) in local
  development; Docker Compose provisions **infrastructure only** (Postgres, Redis, Kafka,
  observability stack).
- Database connection pooling (async SQLAlchemy) prevents connection exhaustion under
  concurrent load.

## Technology Choices

| Choice | Why |
|---|---|
| **FastAPI** | Async/await for high concurrency, automatic OpenAPI docs, Pydantic validation |
| **PostgreSQL 15** | ACID compliance, JSONB for flexible metadata (tenant plans, alert config) |
| **Redis 7** | In-memory cache/validation state; not used for rate limiting (APISIX owns that) |
| **NVIDIA Triton** | Self-hostable model serving; also supports OpenAI-compatible LLM backends for chat |
| **Kafka** | Decouples trace-span emission and PPU billing from the synchronous request path |
| **APISIX** | Open-source gateway; forward-auth, routing, and rate limiting external to app code |

## Design Patterns

- **Repository pattern** — each service isolates DB access behind a repository layer
  (e.g. `UserRepository`, `TenantRepository`, `APIKeyRepository`), independent of the
  service/business-logic layer.
- **Dependency injection** — FastAPI `Depends()` wires repositories/services into route
  handlers.
- **Forward-auth middleware** — the gateway, not each service, is the single enforcement
  point for authentication and permission checks.
