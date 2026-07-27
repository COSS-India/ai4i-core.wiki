# AI4I-Core

**Open-source multi-tenant AI inference platform for Indic languages**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![GitHub Issues](https://img.shields.io/github/issues/COSS-India/ai4i-core)](https://github.com/COSS-India/ai4i-core/issues)
[![GitHub Stars](https://img.shields.io/github/stars/COSS-India/ai4i-core)](https://github.com/COSS-India/ai4i-core/stargazers)
[![GitHub Release](https://img.shields.io/github/v/release/COSS-India/ai4i-core)](https://github.com/COSS-India/ai4i-core/releases)

> A self-hosted reference implementation, not a hosted service — any organization can deploy,
> operate, and extend it on their own infrastructure.

---

## Table of Contents

- [Overview](#overview)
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
- [Demo & Resources](#demo--resources)
- [Community & Support](#community--support)
- [License](#license)

---

## Overview

**AI4I-Core** is an open-source, **FastAPI**-based platform for deploying multi-tenant
language-AI services — translation, speech-to-text, text-to-speech, entity recognition, OCR,
transliteration, language/speaker diarization, and LLM chat — in the Indic-language context.
It is designed to be forked and self-hosted by governments, research institutions, NGOs, and
private organizations that need to run these capabilities on their own infrastructure rather
than depend on a proprietary API.

The codebase provides:

- Backend source for all application services and the reference frontend
- Docker Compose definitions for local infrastructure
- Alembic database migrations for every service schema
- A shared Python library (`libs/ai4i_core`) for logging, observability, and bootstrap concerns
- Code-anchored architecture documentation — every non-obvious claim links to a source file

## Relevance to Sustainable Development

By making multilingual speech, translation, and text AI available as open, self-hostable
infrastructure, AI4I-Core lowers the cost for public institutions and civic organizations to
deliver services — education, government information, accessibility tools — in local Indic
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

![Architecture overview](https://github.com/COSS-India/ai4i-core/blob/master/docs/images/architecture.png)

> **Solid** arrows = request / business-data path; **dotted** = cache and the telemetry lane.
> Every external request is authorized at the gateway via auth-service `/auth/validate`
> (forward-auth), which returns identity headers (`X-User-ID`, `X-Tenant-ID`) that the
> downstream service trusts.

Full diagrams (system, request sequence, telemetry lane) and code references:
**[docs/architecture/00-overview.md](https://github.com/COSS-India/ai4i-core/tree/master/docs/architecture/00-overview.md)**.

## Core Services

The AI/ML capabilities (NMT, ASR, TTS, NER, OCR, …) are **consolidated into a single
`inference-service`**, not separate per-modality services.

| Service | Port | Database | Purpose | Docs |
|---|---|---|---|---|
| **auth-service** | `8081` | PostgreSQL `ai4iplatform_auth` | AuthN/AuthZ, users, tenants, RBAC, API keys, OAuth2; issues & validates JWTs | [README](../services/auth-service/README.md) · [Architecture](./architecture/01-auth-service.md) |
| **platform-core-service** | `8095` | PostgreSQL `ai4iplatform_core` | Model & service registry, PII redaction policy, alerting, telemetry (trace) query | [README](../services/platform-core-service/README.md) · [Architecture](./architecture/02-platform-core-service.md) |
| **inference-service** | `8090` | stateless | Unified inference orchestration over Triton / OpenAI-compatible backends | [README](../services/inference-service/README.md) · [Architecture](./architecture/03-inference-service.md) |

### Inference tasks

All inference tasks share one unified endpoint `POST /api/v1/inference` (routed by
`task_type`), each also exposed as a per-task alias `POST /api/v1/{task}/inference`. LLM chat
uses an OpenAI-compatible `POST /api/v1/chat/completions`.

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
| LLM Chat | — | `/api/v1/chat/completions` |

PII detection/redaction is served by **platform-core-service** (`/api/v1/pii/*`), not the
inference service — see [https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/02-platform-core-service.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/architecture/02-platform-core-service.md).

### Frontend

**Simple UI** (`frontend/simple-ui`, port `3000`) — a reference web client built with
**Next.js**, **React**, and **TypeScript** for exercising every service's APIs.

## Technology Stack

| Layer | Technology |
|---|---|
| Backend services | FastAPI, Python 3.11, async SQLAlchemy + Alembic, Pydantic |
| Model serving | NVIDIA Triton / OpenAI-compatible LLM backends |
| Data plane | PostgreSQL 15, Redis 7 |
| Frontend | Next.js, React, TypeScript |
| Gateway | APISIX (production; external to this repo) |
| Telemetry transport | Kafka + Zookeeper |
| Observability | OpenSearch + Dashboards, Fluent Bit, Prometheus, Grafana, Alertmanager |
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

# 4. Run database migrations — see [docs/SETUP_GUIDE.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/SETUP_GUIDE.md), Step 5

# 5. Run each application service natively (separate terminals)
cd services/auth-service          && pip install -r requirements.txt && uvicorn app.main:app --port 8081
cd services/platform-core-service && pip install -r requirements.txt && uvicorn app.main:app --port 8095
cd services/inference-service     && pip install -r requirements.txt && python main.py          # :8090

# 6. Run the frontend natively
cd frontend/simple-ui && npm install && npm run dev                                              # :3000
```

Full walkthrough, including Windows/WSL2 setup: **[docs/SETUP_GUIDE.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/SETUP_GUIDE.md)**.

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
| Codebase orientation | [docs/CODEBASE_GUIDE.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/CODEBASE_GUIDE.md) |
| Third-party open-source licenses | [docs/THIRD_PARTY_LICENSES.md](https://github.com/COSS-India/ai4i-core/blob/master/docs/THIRD_PARTY_LICENSES.md) |
| PII data inventory (privacy/DPG review) | [docs/compliance/PII_DATA_INVENTORY.md](./compliance/PII_DATA_INVENTORY.md) |
| Contribution guidelines | [CONTRIBUTING.md](https://github.com/COSS-India/ai4i-core/blob/master/CONTRIBUTING.md) |
| Code of Conduct | [CODE_OF_CONDUCT.MD](https://github.com/COSS-India/ai4i-core/blob/master/CODE_OF_CONDUCT.MD) |
| Release process & versioning | [RELEASE.md](https://github.com/COSS-India/ai4i-core/releases) |
| Change history | [CHANGELOG.md](../CHANGELOG.md) |

## Data Privacy, Security & Do-No-Harm

AI4I-Core is a **self-hosted** platform: the deploying organization is the data controller and
is responsible for regulatory compliance in its own jurisdiction. The architecture provides
built-in controls the operator builds on:

| Control | Implementation |
|---|---|
| Password security | Argon2id hashing with per-user salt |
| Token signing | RS256 JWTs with rotating keys and a JWKS endpoint |
| Tenant isolation | Per-tenant data scoping; roles scoped to their own tenant |
| PII handling | Configurable redaction policies (`REDACT`, `MASK`, `REDACT_TAG`) for healthcare, financial, logistics, and education contexts |
| Secrets management | All credentials injected via environment variables; none committed to source |
| Transport security | TLS terminated at the gateway; internal services isolated on a private network |
| Audit trail | Structured JSON logs and OpenTelemetry trace spans shipped to OpenSearch |

**Inference requests are not persisted.** The inference service is stateless — user text,
audio, and images are processed in memory and forwarded to model backends; only aggregate
metrics and trace metadata are retained.

A full inventory of every PII field the platform collects, where it is stored, and its
retention is maintained in
**[docs/compliance/PII_DATA_INVENTORY.md](./compliance/PII_DATA_INVENTORY.md)**. That review
is intentionally candid about current gaps operators should close before production use:

- No bundled privacy policy — the platform provides the mechanisms; the operator must publish
  the policy for its own deployment.
- No self-service data export or erasure endpoints — user deletion is currently an
  admin-initiated soft delete; GDPR/DPDPA data-subject rights must be implemented by the
  operator at the application layer.

Operators deploying in India should review obligations under the **Digital Personal Data
Protection Act, 2023 (DPDPA)** and the **IT Act, 2000 / SPDI Rules, 2011**; operators handling
EU data subjects should review **GDPR** data-subject-rights obligations. See
[docs/architecture/00-overview.md — Regulatory Compliance & Privacy](./architecture/00-overview.md#regulatory-compliance--privacy)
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

AI4I-Core has no mandatory dependency on a proprietary platform:

- Runs on any Linux/macOS host (or Windows via WSL2) with Docker and Python — no cloud-specific
  services required.
- Model serving targets **NVIDIA Triton** (self-hostable) or any **OpenAI-compatible** LLM
  endpoint — operators are not locked into a single model vendor.
- The production gateway (**APISIX**) and observability stack (**Prometheus, Grafana,
  OpenSearch, Kafka**) are all open-source components that can be swapped for equivalents.
- All persistent state lives in standard **PostgreSQL** and **Redis** — no proprietary database
  format.

## Data Portability

- Application data lives in standard PostgreSQL schemas, exportable with standard `pg_dump` /
  SQL tooling — no proprietary export format.
- Logs and traces are stored in OpenSearch indices (`logs-*`, `traces-*`) and are queryable and
  exportable via the standard OpenSearch API.
- The [PII data inventory](./compliance/PII_DATA_INVENTORY.md) documents exactly which tables
  and indices hold which data, as the starting point for an operator building export/erasure
  tooling for their own data-subject-rights obligations.

## Monitoring & Observability

- **Metrics** — every service exposes Prometheus metrics, visualized in Grafana, alerted via
  Alertmanager.
- **Logs** — structured JSON logs, shipped by Fluent Bit to OpenSearch.
- **Traces** — inference-service emits OpenTelemetry spans; they flow Kafka → Fluent Bit →
  OpenSearch `traces-*`, queried through platform-core's `/telemetry/traces/search`.

![Observability pipeline](./images/observability.png)

## Releases & Versioning

AI4I-Core follows **[Semantic Versioning](https://semver.org/)**
(`MAJOR.MINOR.PATCH`), tracked via Git tags, with release notes published on
[GitHub Releases](https://github.com/COSS-India/ai4i-core/releases). The shared library
(`ai4i-core` on PyPI) is versioned independently. See **[RELEASE.md](https://github.com/COSS-India/ai4i-core/blob/master/RELEASE.md)** for the
branching model and release process, and **[CHANGELOG.md](../CHANGELOG.md)** for the
per-version history of notable changes.

## Roadmap

Planned areas of investment (tracked via [GitHub Issues](https://github.com/COSS-India/ai4i-core/issues)
and milestones):

- Self-service data export and erasure tooling to reduce operator DPDPA/GDPR implementation burden
- Additional OAuth2/SSO providers beyond Google
- Expanded model coverage and benchmark reporting in the model registry
- Continued platform-wide security hardening (see [CHANGELOG.md](../CHANGELOG.md) for the ongoing track record)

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
remediated as part of the regular release cycle; see [CHANGELOG.md](../CHANGELOG.md) for
recent examples.

## Demo & Resources

### Demo Video

- **AI4I 10th Feb 2026 Release** — [youtu.be/DuBQsU_DINY](https://youtu.be/DuBQsU_DINY)
- **AI4I-Orchestrate V0.2** — [youtube.com/watch?v=imGN0sT_YoE](https://www.youtube.com/watch?v=imGN0sT_YoE)

### Test Cases

- [Test case repository (Google Drive)](https://drive.google.com/drive/folders/1RKDyEHJge8RqfbtlXDQ4Mqok2Y_Nfkbc?usp=share_link)

## Community & Support

This is a community-supported open-source project with no commercial SLA:

- **Issues & feature requests**: [GitHub Issues](https://github.com/COSS-India/ai4i-core/issues)
- **Documentation**: the [`docs/`](.) directory
- **Debugging**: infrastructure logs via `docker compose -f docker-compose-local.yml logs <service>`;
  application-service logs appear in the terminal running each service; check each service's
  `/health` endpoint

## License

Licensed under the **MIT License** — see **[LICENSE](https://github.com/COSS-India/ai4i-core/blob/master/LICENSE)**.
