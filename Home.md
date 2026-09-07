# AI4I Orchestrate

**Digital Public Good for setting up and operating sovereign Language AI infrastructure at scale**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub Issues](https://img.shields.io/github/issues/COSS-India/ai4i-core)](https://github.com/COSS-India/ai4i-core/issues)
[![GitHub Stars](https://img.shields.io/github/stars/COSS-India/ai4i-core)](https://github.com/COSS-India/ai4i-core/stargazers)
[![GitHub Release](https://img.shields.io/github/v/release/COSS-India/ai4i-core)](https://github.com/COSS-India/ai4i-core/releases)

> AI4I Orchestrate is a Digital Public Good that enables governments, states, and large
> organizations to set up and operate sovereign Language AI systems reliably and at scale,
> supporting multilingual NLP and LLM capabilities.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Relevance to Sustainable Development](#relevance-to-sustainable-development)
- [Architecture](#architecture)
- [Core Services](#core-services)
- [Technology Stack](#technology-stack)
- [Getting Started](#getting-started)
- [Documentation](#documentation)
- [Data Privacy, Security & Do-No-Harm](#data-privacy-security--do-no-harm)
- [Open Licensing & Ownership](#open-licensing--ownership)
- [Platform Independence](#platform-independence)
- [Data Portability](#data-portability)
- [Monitoring & Observability](#monitoring--observability)
- [Releases & Versioning](#releases--versioning)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [Code of Conduct](#code-of-conduct)
- [Security Policy](#security-policy)
- [Resources](#resources)
- [Community & Support](#community--support)
- [License](#license)

---

## Overview

**AI4I Orchestrate** is a Digital Public Good that enables governments, states, and large
organizations to set up and operate sovereign Language AI systems reliably and at scale,
supporting multilingual NLP and LLM capabilities.

AI4I Orchestrate is the **control layer** that lets organizations operate shared AI
infrastructure with centralized governance. It sits between AI model providers and AI-powered
applications, providing a common operational layer to **publish, discover, consume, govern, and
operate** AI services. The platform centralizes AI access and consumption governance while
enabling secure logical isolation of institutions, applications, and configurations — together
with comprehensive metering, service-health monitoring, and operational visibility.

Instead of every application integrating independently with every AI model provider, model
providers publish their AI services once, applications integrate once with AI4I Orchestrate, and
organizations govern AI consumption through a single operational layer. This standardizes AI
service consumption, simplifies application integration, and provides centralized governance,
metering, and operational visibility across multiple institutions and AI services.

This repository contains the full reference implementation: backend source for all application
services and the reference frontend, Docker Compose definitions for local infrastructure,
Alembic database migrations for every service schema, a shared Python library
(`libs/ai4i_core`), and code-anchored architecture documentation.

<!--<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/9e7d1135-0fc1-4956-a1a5-15d6f5e0ee19" /> -->
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/11964deb-1b3e-448d-9e5e-f28efb1826c0" />


## Features

AI4I Orchestrate provides a single operational layer for publishing, governing, and consuming AI
services across multiple institutions:

- **Service Management** — providers register and version models, then publish AI services (a
  model exposed at an endpoint) into a central model & service registry; applications discover and
  consume them through a uniform API. Model versioning and lifecycle, endpoint validation, and a
  publish/unpublish lifecycle are built in.
- **Multi-Tenant Governance** — secure logical isolation of institutions, applications, and
  configurations, with per-tenant data scoping and full tenant lifecycle management.
- **Authentication** — OAuth2 / JWT sign-in for users; the auth service issues and validates the
  bearer tokens that every downstream service trusts.
- **API Key Management** — issue, scope, and revoke API keys per tenant, with named keys and
  role/permission scoping.
- **Access Control (RBAC)** — role-based authorization across all endpoints (roles scoped to
  their own tenant), backed by OAuth2/JWT authentication.
- **Pay-Per-Use Metering & Billing** — per-request metering of every AI call, with tiers, quotas,
  budgets, and usage/spend dashboards; tier entitlement is enforced at inference time.
- **Multilingual Inference** — NMT, ASR, TTS, NER, OCR, transliteration, language & speaker
  diarization, and language & audio-language detection across Indic languages, plus an
  OpenAI-compatible LLM chat endpoint.
- **Service Health & Observability** — Prometheus metrics, structured logs, and OpenTelemetry
  traces for operational visibility across services and tenants.
- **Traceability** — end-to-end request tracing linking a request from Institution/Application
  through Authentication, Routing, and Metering, for audit, debugging, and accountability.
- **Frontend** — a unified interface through which Admins perform core platform functions —
  registration, onboarding, and configuration — in a governed environment.

## Relevance to Sustainable Development

By making multilingual speech, translation, and text AI available as open, self-hostable
infrastructure, AI4I Orchestrate lowers the cost for public institutions and civic organizations
to deliver services — education, government information, accessibility tools — in local Indic
languages rather than only in English. This supports:

- **SDG 8 — Decent Work and Economic Growth**: Language AI services — including ASR, TTS, and
  NMT — enable voice and text-based applications in Indic languages, supporting broader economic
  participation for non-English-speaking workforces and communities.
- **SDG 9 — Industry, Innovation and Infrastructure**: An open, reusable, self-hostable Language
  AI orchestration platform that institutions can adopt instead of re-implementing, reducing
  dependency on proprietary AI infrastructure.
- **SDG 10 — Reduced Inequalities**: Reduces the language barrier to digital services for
  non-English-speaking communities by providing equal access to Language AI services across all
  22 Scheduled Languages of India.

## Architecture

The platform is **three application microservices** behind a gateway (**APISIX** in
production; a Next.js dev-server proxy in local development), sharing a PostgreSQL/Redis data
plane. Inference trace spans flow out on a separate observability lane so they never touch the
business-data path.

<img width="1000" height="1000" alt="image" src="https://github.com/user-attachments/assets/c84989f3-ceab-4a65-bbe3-de8e59fe25f1" />



Full diagrams (system, request sequence, telemetry lane) and code references:
**[docs/architecture/00-overview.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/00-overview.md)**.

## Core Services

The AI/ML capabilities (NMT, ASR, TTS, NER, OCR, transliteration, language detection,
audio-language detection, speaker diarization, language diarization, and an OpenAI-compatible LLM
chat) are **consolidated into a single `inference-service`**, not separate per-modality services.

| Service | Port | Database | Purpose | Docs |
|---|---|---|---|---|
| **auth-service** | `8081` | PostgreSQL `ai4iplatform_auth` | AuthN/AuthZ, users, tenants, RBAC, API keys, OAuth2; issues & validates JWTs | [README](https://github.com/COSS-India/ai4i-core/blob/master/services/auth-service/README.md) · [Architecture](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/01-auth-service.md) |
| **platform-core-service** | `8095` | PostgreSQL `ai4iplatform_core` | Model & service registry, endpoint validation, Pay-Per-Use (tiers, quotas, budgets, usage/spend), telemetry (trace) query | [README](https://github.com/COSS-India/ai4i-core/blob/master/services/platform-core-service/README.md) · [Architecture](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/02-platform-core-service.md) |
| **inference-service** | `8090` | stateless | Unified inference orchestration over Triton / OpenAI-compatible backends | [README](https://github.com/COSS-India/ai4i-core/blob/master/services/inference-service/README.md) · [Architecture](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/03-inference-service.md) |

### Inference tasks

All inference tasks share one unified endpoint `POST /api/v1/inference` (routed by
`task_type`), each also exposed as a per-task alias `POST /api/v1/{task}/inference`.

| Task | `task_type` | Endpoint |
|---|---|---|
| Machine Translation | `NMT` | `/api/v1/nmt/inference` |
| Speech Recognition | `ASR` | `/api/v1/asr/inference` |
| Text-to-Speech | `TTS` | `/api/v1/tts/inference` |
| Named Entity Recognition | `NER` | `/api/v1/ner/inference` |
| OCR | `OCR` | `/api/v1/ocr/inference` |
| Transliteration | `TRANSLITERATION` | `/api/v1/transliteration/inference` |
| Language Detection | `LANGUAGE_DETECTION` | `/api/v1/language-detection/inference` |
| Audio Language Detection | `AUDIO_LANGUAGE_DETECTION` | `/api/v1/audio-lang-detection/inference` |
| Speaker Diarization | `SPEAKER_DIARIZATION` | `/api/v1/speaker-diarization/inference` |
| Language Diarization | `LANGUAGE_DIARIZATION` | `/api/v1/language-diarization/inference` |

**LLM chat** is served separately through an **OpenAI-compatible** endpoint,
`POST /api/v1/chat/completions` (and the audio variants `/api/v1/audio/transcriptions` and
`/api/v1/audio/translations`) — it is not a unified-inference `task_type`. See the
[API Documentation](API-Documentation#llm-service-api-openai-compatible) for the request
contract.

### Frontend

**Simple UI** (`frontend/simple-ui`, port `3000`) — the reference web client, built with
**Next.js**, **React**, and **TypeScript**. It is the operator/tenant console for the platform:
managing services and API keys, administering tenants and users, running inference against
published services, and viewing usage & spend dashboards.

## Technology Stack

| Layer | Technology |
|---|---|
| Backend services | FastAPI, Python 3.11, async SQLAlchemy + Alembic, Pydantic |
| Model serving | NVIDIA Triton / OpenAI-compatible LLM backends |
| Data plane | PostgreSQL 15, Redis 7 |
| Frontend | Next.js, React, TypeScript |
| Gateway | APISIX (production; external to this repo) |
| Telemetry transport | Kafka + Zookeeper |
| Observability | OpenSearch + Dashboards, Fluent Bit, Prometheus, Grafana |
| Email (transactional) | SMTP (Amazon SES in the reference deployment; any SMTP relay works) |
| Local orchestration | Docker Compose (`docker-compose-local.yml`) |

## Getting Started

Docker runs the **infrastructure only**; the three application services and the frontend run
**natively** on the host in local development.

```bash
# 1. Clone
git clone https://github.com/COSS-India/ai4i-core.git
cd ai4i-core

# 2. Configure environment
./scripts/setup-env.sh

# 3. Start infrastructure
docker compose -f docker-compose-local.yml up -d postgres redis kafka zookeeper

# 4. Run database migrations — see docs/SETUP_GUIDE.md, Step 5

# 5. Run each application service natively (separate terminals)
cd services/auth-service          && pip install -r requirements.txt && uvicorn app.main:app --port 8081
cd services/platform-core-service && pip install -r requirements.txt && uvicorn app.main:app --port 8095
cd services/inference-service     && pip install -r requirements.txt && python main.py          # :8090

# 6. Run the frontend natively
cd frontend/simple-ui && npm install && npm run dev                                              # :3000
```

Full walkthrough, including Windows/WSL2 setup:
**[docs/SETUP_GUIDE.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/SETUP_GUIDE.md)**.

### Prerequisites

- Docker 20.10+ / Docker Compose 2.0+ (infrastructure)
- Python 3.11+ and pip (application services)
- Node.js 18+ (frontend)
- ~16 GB RAM recommended for the full stack; Linux/macOS native, Windows via WSL2

## Documentation

| Area | Document |
|---|---|
| System architecture (start here) | [docs/architecture/00-overview.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/00-overview.md) |
| auth-service architecture | [docs/architecture/01-auth-service.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/01-auth-service.md) |
| platform-core-service architecture | [docs/architecture/02-platform-core-service.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/02-platform-core-service.md) |
| inference-service architecture | [docs/architecture/03-inference-service.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/03-inference-service.md) |
| Local setup guide | [docs/SETUP_GUIDE.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/SETUP_GUIDE.md) |
| End-to-end setup guide | [docs/END-TO-END-SETUP-GUIDE.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/END-TO-END-SETUP-GUIDE.md) |
| Codebase orientation | [docs/CODEBASE_GUIDE.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/CODEBASE_GUIDE.md) |
| Tracing & observability (local) | [docs/TRACING-OBSERVABILITY-LOCAL-SETUP.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/TRACING-OBSERVABILITY-LOCAL-SETUP.md) |
| Third-party open-source licenses | [docs/THIRD_PARTY_LICENSES.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/THIRD_PARTY_LICENSES.md) |
| DPG documentation | [docs/compliance/DPG_DOCUMENTATION.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/compliance/DPG_DOCUMENTATION.md) |
| PII data inventory (privacy/DPG review) | [docs/compliance/PII_DATA_INVENTORY.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/compliance/PII_DATA_INVENTORY.md) |
| Contribution guidelines | [CONTRIBUTING.md](https://github.com/COSS-India/ai4i-core/blob/master/CONTRIBUTING.md) |
| Code of Conduct | [CODE_OF_CONDUCT.MD](https://github.com/COSS-India/ai4i-core/blob/master/CODE_OF_CONDUCT.MD) |
| Release process & versioning | [RELEASE.md](https://github.com/COSS-India/ai4i-core/blob/master/RELEASE.md) |
| Change history | [CHANGELOG.md](https://github.com/COSS-India/ai4i-core/blob/master/CHANGELOG.md) |
| Onboarding Guide - Adopter | [ONBOARDING-ADOPTER-GUIDE.md](https://github.com/COSS-India/ai4i-core/blob/release-2.6/docs/onboarding%20guide/ONBOARDING-ADOPTER-GUIDE.md) |
| Onboarding Guide - Institution | [ONBOARDING-INSTITUTION-GUIDE.md](https://github.com/COSS-India/ai4i-core/blob/release-2.6/docs/onboarding%20guide/ONBOARDING-INSTITUTION-GUIDE.md) |

## Data Privacy, Security & Do-No-Harm

AI4I Orchestrate is a **self-hosted** platform: the deploying organization is the data
controller and is responsible for regulatory compliance in its own jurisdiction. The
architecture provides built-in controls the operator builds on:

| Control | Implementation |
|---|---|
| Password security | Argon2id hashing with per-user salt |
| Token signing | RS256 JWTs with rotating keys and a JWKS endpoint |
| Tenant isolation | Per-tenant data scoping; roles scoped to their own tenant |
| Secrets management | All credentials injected via environment variables; none committed to source |
| Transport security | TLS terminated at the gateway; internal services isolated on a private network |
| Audit trail | Structured JSON logs and OpenTelemetry trace spans shipped to OpenSearch |

**Inference requests are not persisted.** The inference service is stateless — user text,
audio, and images are processed in memory and forwarded to model backends; only aggregate
metrics and trace metadata are retained.

A full inventory of every PII field the platform collects, where it is stored, and its
retention is maintained in
**[docs/compliance/PII_DATA_INVENTORY.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/compliance/PII_DATA_INVENTORY.md)**.
That review is intentionally candid about current gaps operators should close before production
use:

- No bundled privacy policy — the platform provides the mechanisms; the operator must publish
  the policy for its own deployment.
- No self-service data export or erasure endpoints — user deletion is currently an
  admin-initiated soft delete; GDPR/DPDPA data-subject rights must be implemented by the
  operator at the application layer.

Operators deploying in India should review obligations under the **Digital Personal Data
Protection Act, 2023 (DPDPA)** and the **IT Act, 2000 / SPDI Rules, 2011**; operators handling
EU data subjects should review **GDPR** data-subject-rights obligations. See
[docs/architecture/00-overview.md — Regulatory Compliance & Privacy](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/00-overview.md#regulatory-compliance--privacy)
for detail.

## Open Licensing & Ownership

- **Source code**: [MIT License](https://github.com/COSS-India/ai4i-core/blob/master/LICENSE) — an OSI-approved permissive license with no
  royalty, field-of-use, or reciprocal-licensing restrictions.
- **Documentation**: published in this repository under the same terms as the source, and
  freely reusable/adaptable by any organization.
- **Third-party dependencies**: every open-source dependency, its version, and its license is
  catalogued in [docs/THIRD_PARTY_LICENSES.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/THIRD_PARTY_LICENSES.md); no dependency
  carries a non-permissive (copyleft, proprietary, or "no license found") term without being
  flagged there.
- **Ownership**: the codebase is owned and maintained in the open on GitHub
  ([COSS-India/ai4i-core](https://github.com/COSS-India/ai4i-core)) with public issue tracking,
  a public roadmap, and no dependency on any single contributor's continued involvement.

## Platform Independence

AI4I Orchestrate has no mandatory dependency on a proprietary platform:

- Runs on any Linux/macOS host (or Windows via WSL2) with Docker and Python — no cloud-specific
  services required.
- Model serving targets **NVIDIA Triton** (self-hostable) or any **OpenAI-compatible** LLM
  endpoint — operators are not locked into a single model vendor.
- The production gateway (**APISIX**) and observability stack (**Prometheus, Grafana,
  OpenSearch, Kafka**) are all open-source components that can be swapped for equivalents.
- All persistent state lives in standard **PostgreSQL** and **Redis** — no proprietary database
  format.

**Third-party service in the reference deployment:** transactional email (verification and
notifications) is sent over **SMTP**, configured for **Amazon SES**
(`email-smtp.<region>.amazonaws.com`) in the reference environment. This is not mandatory —
`EMAIL_PROVIDER=smtp` works with any SMTP relay (SendGrid, Mailgun, or a self-hosted server), and
a `console` fallback is provided for local development. No other proprietary or cloud-specific
service is required to run the platform.

## Data Portability

- Application data lives in standard PostgreSQL schemas, exportable with standard `pg_dump` /
  SQL tooling — no proprietary export format.
- Logs and traces are stored in OpenSearch indices (`logs-*`, `traces-*`) and are queryable and
  exportable via the standard OpenSearch API.
- The [PII data inventory](https://github.com/COSS-India/ai4i-core/blob/master/docs/compliance/PII_DATA_INVENTORY.md) documents exactly which
  tables and indices hold which data, as the starting point for an operator building
  export/erasure tooling for their own data-subject-rights obligations.

## Monitoring & Observability

### 1. 📊 Observability & Governance

AI4I Orchestrate provides **enterprise-grade observability** across the complete Language AI inference lifecycle. Every request flowing through the platform is **measurable, traceable, auditable, and cost-attributable**, enabling platform operators, model providers, and tenants to monitor system health, investigate failures, optimize performance, and govern AI usage at scale.


### 2. 📈 Metrics & Performance Monitoring

Gain real-time visibility into the operational health of every AI service.

Every inference service automatically exposes **Prometheus-compatible metrics**, enabling deep operational insights without additional instrumentation. These metrics are aggregated and visualized through **Grafana dashboards**, providing platform operators with a comprehensive view of system performance.

#### Key Capabilities

- 📊 Real-time monitoring of all AI services
- ⚡ Request throughput and Queries Per Second (QPS)
- ⏱️ End-to-end inference latency (P50, P95, P99)
- 🚀 Model execution time and response distribution
- ❌ Error rates and failure analysis
- 💾 CPU, Memory, and GPU utilization
- 🔥 GPU memory consumption and utilization
- 📦 Request queue depth and worker utilization
- 📉 Service availability and SLA monitoring
- 🚨 Alerting for threshold breaches and anomalies

#### Benefits

- Detect performance degradation before users are impacted.
- Optimize infrastructure utilization.
- Identify bottlenecks across inference pipelines.
- Support capacity planning and auto-scaling decisions.
- Improve platform reliability and operational efficiency.


### 3. 📝 Centralized Structured Logging

Every component within AI4I Orchestrate produces **structured JSON logs**, enabling consistent debugging and operational analytics across distributed services.

Logs are automatically collected using **Fluent Bit** and indexed into **OpenSearch**, making them searchable within seconds.

#### Logged Information

- Request metadata
- Tenant information
- Selected AI model
- Model routing decisions
- Processing duration
- Error stack traces
- Retry attempts
- Token statistics
- Authentication and authorization events
- Service lifecycle events
- Infrastructure health events

#### Logging Pipeline

```text
Inference Services
        │
Structured JSON Logs
        │
    Fluent Bit
        │
    OpenSearch
        │
 Dashboards / Search APIs
```

#### Benefits

- Rapid production troubleshooting
- Centralized search across all services
- Correlation with traces and metrics
- Long-term audit and compliance support
- Simplified debugging of distributed microservices


### 4. 🔍 Distributed Tracing

AI4I Orchestrate provides **end-to-end distributed tracing** across the complete inference pipeline.

Every request generates an **OpenTelemetry Trace**, allowing operators to understand exactly how a request traversed the platform—from API Gateway to Model Router, Policy Engine, AI services, and downstream dependencies.

Tracing data flows through Kafka and Fluent Bit before being indexed into **OpenSearch**. Platform APIs expose trace search capabilities for operational dashboards and debugging tools.

#### Trace Pipeline

```text
Inference Service
      │
OpenTelemetry Spans
      │
Kafka
      │
Fluent Bit
      │
OpenSearch (traces-*)
      │
platform-core
/telemetry/traces/search
```

#### Trace Information

- Complete request lifecycle
- Service-to-service call graph
- Individual span durations
- Network latency
- Model execution time
- External dependency latency
- Error propagation
- Retry chains
- Parent-child span relationships

#### Benefits

- End-to-end request visibility
- Root cause analysis in seconds
- Performance bottleneck identification
- Distributed debugging across microservices
- Faster incident resolution


### 5. 💰 Usage & Spend Analytics

Every inference request is automatically metered through the **Pay-Per-Use Pipeline**, providing accurate usage accounting and cost attribution.

Organizations can monitor AI consumption across tenants, applications, models, and services using interactive dashboards.

#### Metered Dimensions

- Tenant-wise usage
- Service-wise usage
- Model-wise usage
- API request count
- Input tokens
- Output tokens
- Character count
- Audio duration
- Image requests
- Compute consumption
- Estimated infrastructure cost
- Billable units

#### Dashboard Capabilities

- 📊 Usage trends
- 💵 Spend analytics
- 📈 Daily and monthly consumption
- 🏢 Tenant-wise billing reports
- 🤖 Model popularity
- 📦 Service utilization
- 🎯 Cost allocation by project
- ⚠️ Quota monitoring
- 🚨 Budget threshold alerts

#### Benefits

- Transparent AI cost visibility
- Accurate chargeback and showback
- Budget forecasting
- Tenant-level governance
- Resource optimization
- Enterprise billing and financial reporting


### 6. 🔗 Unified Observability Experience

Rather than treating **metrics**, **logs**, **traces**, and **billing** as isolated systems, AI4I Orchestrate correlates them into a **single operational view**.

For any inference request, operators can seamlessly navigate between every operational artifact associated with that request.

```text
Inference Request
        │
        ├── Metrics
        ├── Logs
        ├── Traces
        ├── Usage
        ├── Spend
        ├── Tenant Information
        └── Model Information
```

This unified observability model dramatically reduces the time required to investigate incidents, optimize AI workloads, and ensure reliable platform operations.


### ✨ Highlights

| Capability | Description |
|------------|-------------|
| 📈 **Metrics** | Real-time Prometheus metrics with Grafana dashboards for performance, availability, and infrastructure monitoring. |
| 📝 **Structured Logging** | Centralized JSON logging through Fluent Bit and OpenSearch for rapid debugging and operational analytics. |
| 🔍 **Distributed Tracing** | OpenTelemetry-based tracing across every microservice for complete request visibility and root cause analysis. |
| 💰 **Usage & Spend Analytics** | Fine-grained tenant, service, and model-level metering with cost attribution and interactive dashboards. |
| 🚨 **Operational Alerts** | Configurable alerts for latency, failures, infrastructure health, quotas, and budget thresholds. |
| 🔗 **Unified Observability** | Correlates metrics, logs, traces, usage, and billing into a single operational experience. |



## Releases & Versioning

AI4I Orchestrate follows **[Semantic Versioning](https://semver.org/)**
(`MAJOR.MINOR.PATCH`), tracked via Git tags, with release notes published on
[GitHub Releases](https://github.com/COSS-India/ai4i-core/releases). The shared library
(`ai4i-core` on PyPI) is versioned independently. See **[RELEASE.md](https://github.com/COSS-India/ai4i-core/blob/master/RELEASE.md)** for the
branching model and release process, and **[CHANGELOG.md](https://github.com/COSS-India/ai4i-core/blob/master/CHANGELOG.md)** for the
per-version history of notable changes.

## Roadmap

Planned areas of investment (tracked via [GitHub Issues](https://github.com/COSS-India/ai4i-core/issues)
and milestones):

- Self-service data export and erasure tooling to reduce operator DPDPA/GDPR implementation burden
- Additional OAuth2/SSO providers beyond Google
- Expanded model coverage and benchmark reporting in the model registry
- Continued platform-wide security hardening (see [CHANGELOG.md](https://github.com/COSS-India/ai4i-core/blob/master/CHANGELOG.md) for the ongoing track record)

## Contributing

Contributions are welcome via the standard GitHub flow:

1. Branch off `dev` (`git checkout -b feat/your-change origin/dev`)
2. Make changes following existing patterns; migrations must stay single-headed (validated by
   `scripts/validate-migrations.py` as a pre-commit hook)
3. Open a Pull Request against `dev`

See **[CONTRIBUTING.md](https://github.com/COSS-India/ai4i-core/blob/master/CONTRIBUTING.md)** for the full guidelines, including code style,
testing expectations, and commit conventions.

## Code of Conduct

This project follows the **[Contributor Covenant 3.0](https://github.com/COSS-India/ai4i-core/blob/master/CODE_OF_CONDUCT.MD)**. By
participating, you are expected to uphold this code — see
**[CODE_OF_CONDUCT.MD](https://github.com/COSS-India/ai4i-core/blob/master/CODE_OF_CONDUCT.MD)** for the full text and enforcement process.

## Security Policy

To report a security vulnerability, please use
[GitHub Security Advisories](https://github.com/COSS-India/ai4i-core/security/advisories) for
private disclosure rather than filing a public issue. The project maintains an active security
track record — dependency and static-analysis findings (Snyk, SonarQube) are triaged and
remediated as part of the regular release cycle; see [CHANGELOG.md](https://github.com/COSS-India/ai4i-core/blob/master/CHANGELOG.md) for
recent examples.

## Resources

- **Demos & videos** — [AI for Inclusion on YouTube](https://www.youtube.com/@ai4inclusion)
- **Test cases** — [QA test-case repository (Google Drive)](https://drive.google.com/drive/folders/1iD13GoIaVXdrc4pY5Tl3Q66If1uVhDWy)

## Community & Support

This is a community-supported open-source project with no commercial SLA:

- **Issues & feature requests**: [GitHub Issues](https://github.com/COSS-India/ai4i-core/issues)
- **Documentation**: the [`docs/`](https://github.com/COSS-India/ai4i-core/tree/master/docs) directory in the repository
- **Debugging**: infrastructure logs via `docker compose -f docker-compose-local.yml logs <service>`;
  application-service logs appear in the terminal running each service; check each service's
  `/health` endpoint

## License

Licensed under the **MIT License** — see **[LICENSE](https://github.com/COSS-India/ai4i-core/blob/master/LICENSE)**.
