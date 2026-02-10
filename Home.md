# AI4I-Core Microservices Platform

**Latest Release**: [v0.4](https://github.com/COSS-India/ai4i-core/releases/tag/v0.4) | [What's New](#-whats-new-in-v04) | Last Updated: February 14, 2026

A comprehensive microservices platform built with FastAPI, following the AI4I-Core Platform's Frontend-Backend Communication Flow pattern. This platform implements a 6-step communication process with enterprise-grade API services and capabilities.

## 🏗️ Architecture Overview

The platform consists of **11 microservices**, **1 frontend application**, and **9 infrastructure components**:

### Microservices

* **API Gateway Service** (Port 8080) - Central entry point with routing, rate limiting, and authentication
* **Authentication & Authorization Service** (Port 8081) - Identity management with JWT and OAuth2
* **Configuration Management Service** (Port 8082) - Centralized configuration and feature flags
* **Metrics Collection Service** (Port 8083) - System and application metrics collection
* **Telemetry Service** (Port 8084) - Log aggregation, distributed tracing, and event correlation
* **Alerting Service** (Port 8085) - Proactive issue detection and notification
* **Dashboard Service** (Port 8086) - Visualization and reporting with Streamlit UI (Port 8501)
* **ASR Service** (Port 8087) - Speech-to-Text with 22+ Indian languages
* **TTS Service** (Port 8088) - Text-to-Speech with multiple voice options
* **NMT Service** (Port 8089) - Neural Machine Translation for Indian languages
* **Model Management Service** (Port 8094) - Centralized model registry and version management

### Frontend

* **Simple UI Frontend** (Port 3000) - Web interface for testing AI services

### Infrastructure Components

* **PostgreSQL** (Port 5432) - Primary database with separate schemas for each service
* **Redis** (Port 6379) - Caching, session management, and rate limiting
* **InfluxDB** (Port 8086) - Time-series database for metrics storage
* **OpenSearch** (Port 9204) - Log storage and search engine (backend storage used by Fluent Bit)
* **OpenSearch Dashboards** (Port 5602) - Log visualization UI (frontend that connects to OpenSearch)
* **Kafka** (Port 9092) - Event streaming and message queuing
* **Zookeeper** (Port 2181) - Kafka coordination service
* **Jaeger** (Port 16686) - Distributed tracing UI for request flow visualization
* **Fluent Bit** - Log collection and processing from Docker containers

---

## 🎯 Platform Capabilities (v0.4)

### Enterprise Features

✅ **Multi-Tenancy**: Complete tenant isolation and management with user scoping  
✅ **A/B Testing**: Experiment with model variants using live traffic splits  
✅ **Real-Time Observability**: Logs and traces dashboards with RBAC and tenant filtering  
✅ **Proactive Alerting**: Configurable alerts for application and infrastructure with multi-channel delivery  
✅ **OAuth2/SSO**: Google OAuth integration with extensible provider support  
✅ **Anonymous Access**: Try-before-login with rate limiting and upgrade prompts  
✅ **Model Management**: Centralized registry with versioning, A/B testing, and service lifecycle  

### Security & Access Control

✅ JWT-based authentication with access and refresh tokens  
✅ Role-Based Access Control (RBAC) with Casbin  
✅ API key management with granular permissions and encryption  
✅ Session management with device tracking and IP logging  
✅ OAuth2 provider integration (Google, extensible)  
✅ Tenant-based access isolation  
✅ Anonymous user support with rate limiting  

### AI/ML Capabilities

✅ **Speech-to-Text (ASR)**: 22+ Indian languages with real-time streaming  
✅ **Text-to-Speech (TTS)**: Multiple voice options with audio format support  
✅ **Neural Machine Translation (NMT)**: 400+ language pairs for Indian languages  
✅ **Model Versioning**: Active/deprecated status management  
✅ **A/B Testing**: Traffic splitting for model experimentation  
✅ **Service Management**: Centralized service registry and lifecycle  

### Monitoring & Operations

✅ **Distributed Tracing**: Full request flow with Jaeger integration  
✅ **Centralized Logging**: OpenSearch with log aggregation via Fluent Bit  
✅ **Real-time Metrics**: InfluxDB for time-series data  
✅ **Custom Dashboards**: Streamlit and frontend dashboards  
✅ **Alerting**: Prometheus/Alertmanager with configurable rules  
✅ **Health Checks**: Automated monitoring across all services  
✅ **Observability Dashboards**: Admin UI for logs and traces  

### Developer Experience

✅ API documentation with Swagger/OpenAPI  
✅ WebSocket support for real-time streaming  
✅ RESTful API design  
✅ Docker Compose for local development  
✅ Hot-reloading in development mode  
✅ Comprehensive test suites  
✅ Management scripts for operations  

---

## 🔄 What's New in v0.4

### Major Features

1. ✨ **Multi-Tenancy Architecture** - Complete tenant isolation with user and service management
2. 🧪 **A/B Testing for Models** - Experiment with live traffic and data-driven rollouts
3. 📊 **Observability Dashboards** - Real-time logs and traces with admin UI
4. 🔔 **Enhanced Alerting** - Configurable alerts with Prometheus integration
5. 🔐 **Google OAuth** - Social login with SSO support
6. 👤 **Anonymous Access** - Try-before-login for select services

### Enhancements

- 🔑 Enhanced API key management with encryption and selection
- 📈 System metrics integration across all services
- 🎨 Service selector dropdowns for better UX
- 📝 Comprehensive audit logging
- 🗃️ Database schema improvements
- 🐳 Docker improvements for local development
- 📚 Updated documentation and setup guides

### Bug Fixes

- Fixed 20+ issues across authentication, services, UI, and multi-tenancy
- Resolved session management issues
- Fixed NER API key validation
- Improved error handling and messaging

See [full release notes](https://github.com/COSS-India/ai4i-core/releases/tag/v0.4) for complete details.

---

## 🚀 Quick Start

### Prerequisites

* Docker 20.10+
* Docker Compose 2.0+
* 8GB RAM minimum
* 20GB disk space

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd AI4I-Core-microservices
   ```

2. **Set up environment variables**
   ```bash
   cp env.template .env
   # Edit .env with your configuration values
   ```

3. **Start all services**
   ```bash
   ./scripts/start-all.sh
   ```

4. **Verify installation**
   ```bash
   ./scripts/health-check-all.sh
   ```

---

## 📊 Service URLs

### Once running, access the services at:

* **API Gateway**: http://localhost:8080
* **Auth Service**: http://localhost:8081
* **Config Service**: http://localhost:8082
* **Metrics Service**: http://localhost:8083
* **Telemetry Service**: http://localhost:8084
* **Alerting Service**: http://localhost:8085
* **Dashboard Service**: http://localhost:8086
* **ASR Service**: http://localhost:8087
* **TTS Service**: http://localhost:8088
* **NMT Service**: http://localhost:8089
* **Model Management Service**: http://localhost:8094
* **Simple UI**: http://localhost:3000
* **Streamlit Dashboard**: http://localhost:8501

### API Documentation (Swagger UI)

* **ASR Service**: http://localhost:8087/docs
* **TTS Service**: http://localhost:8088/docs
* **NMT Service**: http://localhost:8089/docs
* **Model Management Service**: http://localhost:8094/docs
* **API Gateway**: http://localhost:8080/docs

### Infrastructure

* **PostgreSQL**: localhost:5432
* **Redis**: localhost:6379
* **InfluxDB**: http://localhost:8086
* **OpenSearch**: http://localhost:9204
* **OpenSearch Dashboards**: http://localhost:5602
* **Jaeger UI**: http://localhost:16686
* **Kafka**: localhost:9092

---

## 🏢 Multi-Tenancy Architecture

The platform supports enterprise multi-tenant deployments with complete tenant isolation:

### Core Capabilities

- **Tenant Management**: Create, update, and manage multiple tenants
- **User Management**: Tenant-scoped user accounts with role-based permissions
- **Service Subscriptions**: Per-tenant service access and quotas
- **Quota Management**: Track requested and usage quotas per tenant
- **Isolation**: Complete data and access isolation between tenants

### Multi-Tenant Workflows

**Tenant Management**:
- Tenant listing with search and filters
- 2-step tenant creation modal
- Tenant details view with Overview and Users tabs
- Edit tenant information and status
- Manage service subscriptions

**User Management** (Tenant-Scoped):
- Create users within tenant context
- Assign roles and permissions
- Manage user status (active/inactive)
- Assign services based on tenant subscriptions
- CRUD operations with full audit trail

**Access Control**:
- Profile → Multi Tenant Management (Admin access only)
- Tenant-based filtering for non-admin users
- Service access limited to tenant subscriptions

### API Endpoints (Auth Service)

```
GET  /list/tenants       - List all tenants
GET  /list/users         - List users (tenant-scoped)
POST /update/tenant      - Update tenant details
POST /update/user        - Update tenant user
DELETE /delete/user      - Delete tenant user
```

### Database Schema

New multi-tenant tables with complete isolation and relationship management.

---

## 🔐 Auth Service

**Port**: 8081

### Capabilities

#### User Authentication (JWT)

* Email/password registration and login
* Secure password hashing and strength validation
* Short-lived access tokens and refresh tokens

#### Session Management

* Persistent user_sessions table in PostgreSQL
* Session creation on login (device info, IP, user agent)
* Session validation and refresh with expiry checks
* Logout from a single session or all sessions
* Session cleanup and invalidation on password change

#### RBAC (Role-Based Access Control)

* Central role and permission model (roles, permissions, user_roles, role_permissions)
* Role assignment and removal per user
* Permission lookup for users (consumed by gateway and services)

#### API Key Management

* Create, list, update, and deactivate API keys
* Per-key permissions and expiry
* API key validation endpoint used by gateway and services
* **Enhanced in v0.4**: API keys generated as opaque tokens, then hashed and optionally encrypted
* **Enhanced in v0.4**: Stored with rich metadata (owner user, name/label, permissions list, `is_active`, `created_at`, `expires_at`, `last_used`)
* **Enhanced in v0.4**: Selected API key tracking in `users.selected_api_key_id`

#### OAuth2 (Social Login)

* Support for external providers (e.g., Google; extensible to others)
* Authorization and callback flow to create or log in users
* Session creation and JWT issuance after successful OAuth login
* **New in v0.4**: Google OAuth integration with automatic user creation/login

#### Anonymous User Functionality (NEW in v0.4)

* Dedicated Try-It endpoints for select services (e.g., NMT)
* No JWT token or API key required
* Rate and usage limits per client (IP-based)
* Automatic upgrade prompts when limits exceeded

#### Service Integration

* Token and API key validation endpoints for API Gateway
* Status endpoint advertising service capabilities (observability)

### Endpoints

#### Core Authentication

* `GET /api/v1/auth/status` – Returns service status and supported features
* `POST /api/v1/auth/register` – Register a new user using email, username, password, and profile info
* `POST /api/v1/auth/login` – Email/password login; returns access token, refresh token, and expiry
* `POST /api/v1/auth/refresh` – Issue a new access token using a valid refresh token after session validation
* `POST /api/v1/auth/logout` – Logout a specific session using refresh token or all sessions if none provided
* `GET/POST /api/v1/auth/validate` – Validate access token and return user details, roles, and permissions
* `POST /api/v1/auth/validate-api-key` – Validate API key and return associated user, permissions, and key status

#### User Self-Service

* `GET /api/v1/auth/me` – Fetch current user profile and assigned roles
* `PUT /api/v1/auth/me` – Update current user profile fields (name, language, timezone)
* `POST /api/v1/auth/change-password` – Change password and invalidate all other active sessions
* `POST /api/v1/auth/request-password-reset` – Initiate password reset flow (email-based stub)
* `POST /api/v1/auth/reset-password` – Reset password using a reset token (placeholder)

#### API Key Management

* `POST /api/v1/auth/api-keys` – Create a new API key with permissions, expiry, and active flag
* `GET /api/v1/auth/api-keys` – List API keys for the current user
* `GET /api/v1/auth/api-keys/all` (Admin) – List all API keys across users
* `DELETE /api/v1/auth/api-keys/{key_id}` – Soft-deactivate an API key
* `PATCH /api/v1/auth/api-keys/{key_id}` (Admin) – Update API key name, permissions, status, or expiry

#### RBAC / Admin

* `POST /api/v1/auth/roles/assign` – Assign a role to a user
* `POST /api/v1/auth/roles/remove` – Remove a role from a user
* `GET /api/v1/auth/roles/user/{user_id}` – Retrieve roles assigned to a specific user
* `GET /api/v1/auth/roles/list` – List all available roles
* `GET /api/v1/auth/users/{user_id}` (Admin) – Get detailed information for a specific user
* `GET /api/v1/auth/users` (Admin) – List users with summary information
* `GET /api/v1/auth/permissions` (Admin) – List detailed permission objects
* `GET /api/v1/auth/permission/list` – List permission names for role assignment

#### OAuth2

* `GET /api/v1/auth/oauth2/providers` – List configured OAuth2 providers and authorization URLs
* `GET /api/v1/auth/oauth2/google/authorize` – Start Google OAuth2 login flow
* `GET /api/v1/auth/oauth2/google/callback` – Handle Google OAuth2 callback, create/login user, issue JWT, and redirect

### Key Features (Summary)

* JWT and Refresh Tokens for secure, stateless access with controlled expiry
* Database-backed session management tracking devices, IPs, user agents, and expiration
* Fine-grained RBAC enforced consistently across all services
* Complete API Key lifecycle management with per-key permissions and expiry
* OAuth2-based SSO support alongside traditional authentication
* Centralized validation endpoints enabling API Gateway and microservices to rely on a single source of truth

---

## 📊 Telemetry Service

**Port**: 8084

### Core Capabilities

* **Log aggregation** from all services via OpenSearch
* **Distributed tracing** coordination via Jaeger
* **Event correlation** with trace-log linking
* **RBAC-based access** to logs and traces
* **Multi-tenant filtering** for non-admin users

### Frontend Observability Dashboards (NEW in v0.4)

#### 1. Real-Time Logs Dashboard

**Access**: Admin only (requires `logs.read` permission)

**Features**:
- Real-time log streaming from OpenSearch
- Multi-service log aggregation
- Advanced filtering:
  - Service name
  - Log level (ERROR, WARN, INFO, DEBUG)
  - Search text (regex support)
  - Time range selection
  - Client-side pagination
- Statistics dashboard:
  - Total log count
  - Error count
  - Warning count
  - Info count
- Automatic noise filtering:
  - Health check endpoints
  - Metrics endpoints
  - Infrastructure logs
- **"View Trace" navigation**: Click to jump to full trace visualization

**Use Cases**:
- Debug production issues
- Monitor error patterns
- Track service health
- Audit user actions

#### 2. Trace Visualization Dashboard

**Access**: Admin only (requires `traces.read` permission)

**Features**:
- Complete request flow across all microservices
- Visual timeline of spans by type:
  - Database queries
  - HTTP requests
  - Authentication calls
  - External API calls
- Search by trace ID
- Navigate from logs via trace ID link
- Error highlighting:
  - Red indicators for failed spans
  - Detailed error messages
  - Stack trace extraction
- Service breakdown:
  - Request path through services
  - Timing per service
  - Dependency visualization

**Use Cases**:
- Performance optimization
- Bottleneck identification
- Error root cause analysis
- Service dependency mapping

#### 3. Access Control & Security

**RBAC Implementation**:
- **Permissions**: `logs.read` and `traces.read`
- **ADMIN role**: Full access to all logs/traces across all services
- **Tenant users**: Only see logs/traces from subscribed services
- **Non-tenant users**: Access denied (403 Forbidden)
- **JWT validation**: Role and tenant extraction for authorization

**Tenant Filtering**:
- Automatic service filtering based on tenant subscriptions
- Cross-tenant data isolation
- Audit trail for access attempts

### API Endpoints

**Logs APIs** (`/api/v1/observability/logs/`):
```
GET /search        - Search logs with filters
                     Params: service, level, text, start_time, end_time, 
                            page, page_size
GET /aggregate     - Get log statistics (counts, breakdowns)
GET /services      - List services that have logs
```

**Traces APIs** (`/api/v1/observability/traces/`):
```
GET /search                      - Search traces with filters
                                   Params: service, operation, start_time, 
                                          end_time, min_duration
GET /{trace_id}                  - Get specific trace by ID
GET /services                    - List services with traces
GET /services/{service}/operations - Get operations for a service
```

### Legacy Endpoints

* `GET /health` - Health check with dependency status
* `GET /api/v1/telemetry/status` - Service status and features
* `POST /api/v1/telemetry/logs` - Log ingestion
* `POST /api/v1/telemetry/traces` - Trace ingestion
* `GET /api/v1/telemetry/logs/search` - Search logs
* `GET /api/v1/telemetry/traces/search` - Search traces

### Integration Points

- **OpenSearch**: Log storage and search backend
- **Jaeger**: Distributed tracing backend
- **PostgreSQL**: Metadata and configuration
- **Casbin**: RBAC policy enforcement
- **Multi-tenant DB**: Tenant subscription data

### Service Telemetry Coverage (v0.4)

All services instrumented with:
- Request/response logging
- Trace ID propagation
- Error tracking
- Performance metrics

**Specific Integrations**:
- **Auth Service**: Login attempts, errors, user ops, API key actions
- **ASR/TTS/NMT**: Request/response with trace correlation
- **NER Service**: Fixed Jaeger URL issues for 200 responses
- **System Metrics**: CPU, memory, I/O across all services
- **Database**: SQLAlchemy query tracing

---

## 🔔 Alerting Service

**Port**: 8085

### Capabilities

#### 1. Configurable Alert Definitions

**Alert Categories**:
- **Application Alerts**:
  - API latency thresholds
  - Error rate percentages
  - Service downtime
  - Request rate anomalies
  - Custom business metrics
  
- **Infrastructure Alerts**:
  - CPU utilization
  - Memory usage
  - GPU temperature/usage
  - Disk space
  - Network throughput

**Configuration**:
- REST API for CRUD operations on alert definitions
- PromQL-based expressions with variable injection
- Automatic organization/tenant scoping
- Enable/disable alerts without service disruption
- Alert severity levels (critical, warning, info)

#### 2. Alert Detection & Triggering

**Prometheus Integration**:
- Automatic evaluation of alert conditions
- `alert-config-sync-service` generates Prometheus YAML from database
- Hot-reload configuration without service restart
- No manual YAML editing required

**Alert Classification**:
- Severity (critical, warning, info)
- Category (application, infrastructure)
- Organization/tenant
- Service scope
- Full traceability to source definition

**Alert States**:
- Pending → Firing → Resolved
- State transition tracking
- Alert history and audit trail

#### 3. Alert Delivery & Notifications

**Delivery Channels**:
- **Email**: Customizable subject and HTML body templates
- **Slack**: Coming soon
- **SMS**: Coming soon
- **Webhooks**: Planned

**Routing & Targeting**:
- Route alerts by severity, category, and alert type
- Multiple receivers per alert
- Enable/disable delivery methods per receiver
- Escalation policies (planned)

**Templates**:
- Customizable email subject lines
- HTML body templates with variables
- Alert context injection
- Branding support

**Features**:
- Real-time configuration changes
- No service restart required
- Delivery status tracking
- Retry logic for failed notifications

### API Endpoints

```
POST   /api/v1/alerts/definitions           - Create alert definition
GET    /api/v1/alerts/definitions           - List definitions
GET    /api/v1/alerts/definitions/{id}      - Get definition
PATCH  /api/v1/alerts/definitions/{id}      - Update definition
DELETE /api/v1/alerts/definitions/{id}      - Delete definition

POST   /api/v1/alerts/receivers             - Configure receiver
GET    /api/v1/alerts/receivers             - List receivers
PATCH  /api/v1/alerts/receivers/{id}        - Update receiver

POST   /api/v1/alerts/routing               - Configure routing rule
GET    /api/v1/alerts/routing               - List routing rules

GET    /api/v1/alerts/active                - List active alerts
GET    /api/v1/alerts/history               - Alert history
```

### Architecture

```
Database → alert-config-sync-service → Prometheus YAML → Prometheus
                                                              ↓
                                                         Alertmanager
                                                              ↓
                                                    Notification Channels
```

### Integration

- **Prometheus**: Metrics collection and alert evaluation
- **Alertmanager**: Alert routing and notification
- **PostgreSQL**: Alert definitions and configuration
- **Kong Gateway**: API routing (added in v0.4)

### Best Practices

1. Start with warning alerts before critical alerts
2. Use appropriate thresholds based on baseline metrics
3. Test notifications before enabling in production
4. Set up escalation paths for critical alerts
5. Review and tune alert definitions regularly
6. Use alert grouping to reduce noise

---

## 🤖 AI/ML Services

### ASR Service (Automatic Speech Recognition)

**Port**: 8087

#### Capabilities

* Speech-to-text conversion for 22+ Indian languages
* Real-time streaming ASR via WebSocket
* Batch processing with multiple audio inputs
* Audio format support: WAV, MP3, FLAC, OGG
* Voice Activity Detection (VAD)
* Inverse Text Normalization (ITN) and punctuation restoration

#### Endpoints

* `POST /api/v1/asr/inference` - Batch inference
* `WebSocket /socket.io/asr` - Streaming inference
* `GET /api/v1/asr/models` - List available models
* `GET /api/v1/asr/health` - Health check

**Supported Languages**: English, Hindi, Tamil, Telugu, Kannada, Malayalam, Bengali, Gujarati, Marathi, Punjabi, Oriya, Assamese, Urdu, Sanskrit, and more

---

### TTS Service (Text-to-Speech)

**Port**: 8088

#### Capabilities

* Text-to-speech conversion for 22+ Indian languages
* Multiple voice options (male/female)
* Real-time streaming TTS via WebSocket
* Audio format output: WAV, MP3, OGG
* Audio duration adjustment
* Voice catalog with 6 pre-configured voices

#### Endpoints

* `POST /api/v1/tts/inference` - Batch inference
* `WebSocket /socket.io/tts` - Streaming inference
* `GET /api/v1/tts/voices` - List available voices
* `GET /api/v1/tts/health` - Health check

**Voice Models**: Dravidian (Kannada, Malayalam, Tamil, Telugu), Indo-Aryan (Hindi, Bengali, Gujarati, Marathi, Punjabi), Miscellaneous (English, Bodo, Manipuri)

---

### NMT Service (Neural Machine Translation)

**Port**: 8089

#### Capabilities

* Neural machine translation for 22+ Indian languages
* Bidirectional translation (any language pair)
* Batch processing (max 90 texts per request)
* Script code support (Devanagari, Arabic, Tamil, etc.)
* Language detection and confidence scoring
* **Anonymous access support** (NEW in v0.4): Try-It endpoint for no-login requests

#### Endpoints

* `POST /api/v1/nmt/inference` - Batch inference
* `POST /api/v1/nmt/try-it` - Anonymous Try-It endpoint (NEW in v0.4)
* `GET /api/v1/nmt/models` - List available models and language pairs
* `GET /api/v1/nmt/health` - Health check

**Supported Language Pairs**: 400+ combinations including English↔Hindi, English↔Tamil, Hindi↔Tamil, and more

---

### Model Management Service

**Port**: 8094

#### Capabilities

* Centralized model registry and catalog management
* Model versioning with status management (ACTIVE/DEPRECATED)
* Service-to-model version association
* Configurable active version limits per model
* Model metadata management (task types, languages, domains, benchmarks)
* Service lifecycle management
* Redis caching for improved performance
* RESTful API endpoints for frontend integration
* **A/B Testing (NEW in v0.4)**: Experiment with model variants using live traffic

#### Core Model Management

**Model Operations**:
- Upload models via JSON file with validation
- View all models with filters (task type, model name)
- Activate or deprecate model versions
- Track model metadata (languages, domains, benchmarks)
- Audit fields for change tracking

**Model Versioning**:
- Multiple versions per model
- Independent status per version (ACTIVE/DEPRECATED)
- Maximum active versions configurable (default: 5)
- Version history and changelog

**Model Metadata**:
- Task types (ASR, TTS, NMT, NER, OCR, etc.)
- Supported languages
- Domain specialization
- Performance benchmarks
- Inference endpoints
- Resource requirements

#### Service Management

**Service Operations**:
- Create services from active models
- View service details and configuration
- Publish or unpublish services
- Delete services when no longer needed
- Service health monitoring

**Connected Workflow**:
- Create service directly from model details page
- Automatic model selection and validation
- Status checks before service creation
- One-click service provisioning

**Service Selector Dropdown**:
- Multi-service selection for TTS, LLM, OCR, Transliteration, Language Detection, ASR, NMT

#### A/B Testing (NEW in v0.4)

Experiment with model variants using live production traffic without changing application logic.

**Core Capabilities**:

**Experiment Management**:
- Define experiments with 2+ model variants (e.g., control vs. candidate)
- Configure traffic distribution (percentage splits must sum to 100%)
- Full lifecycle: `DRAFT` → `RUNNING` → `PAUSED` / `COMPLETED` / `CANCELLED`
- Start, stop, pause, or resume experiments without service disruption

**Traffic Routing**:
- **Deterministic consistent hashing** for variant selection
- **Sticky user assignment**: When `user_id` provided, same user always gets same variant
- **Per-request distribution**: When only `request_id` provided (anonymous traffic)
- **Service filtering**: Scope experiments to specific services
- **Language targeting**: All languages (null/[]) or specific language codes

**Metrics & Analysis**:
- Per-variant metrics: request count, success/error counts, average latency
- Custom metrics support
- Experiment metrics API for comparative analysis
- Metrics recorded only for requests routed into experiments

**Safety & Controls**:
- **Duplicate prevention**: Only 1 RUNNING experiment per identical configuration
- **Graceful fallback**: If variant selection fails, uses default service
- **Traffic limits**: Start with small percentages (e.g., 10%) before scaling
- **Hot updates**: Modify experiments without service restart

**A/B Testing API Endpoints**:
```
POST   /experiments                        - Create experiment
GET    /experiments                        - List experiments
GET    /experiments/{id}                   - Get experiment
GET    /experiments/{id}/metrics           - Get metrics
PATCH  /experiments/{id}                   - Update experiment
POST   /experiments/{id}/status            - Update status
DELETE /experiments/{id}                   - Delete experiment
POST   /experiments/select-variant         - Select variant
```

**Database Tables**:
- `experiments` - Experiment definitions and lifecycle
- `experiment_variants` - Model variants with traffic percentages
- `experiment_metrics` - Per-variant performance data

**Documentation**:
- [A/B Testing Overview](services/model-management-service/docs/AB_TESTING.md)
- [Integration Guide](services/model-management-service/docs/AB_TESTING_INTEGRATION_GUIDE.md)
- [cURL Examples](services/model-management-service/docs/AB_TESTING_CURL_EXAMPLES.md)

#### Standard Endpoints

* `GET /models` - List all models with filtering (task type, model name, include deprecated)
* `GET /models/{model_id}` - Get model details by ID (with optional version)
* `POST /models` - Create a new model version
* `PATCH /models` - Update model metadata or version status
* `POST /services/admin/create/model` - Admin endpoint for model creation
* `PATCH /services/admin/update/model` - Admin endpoint for model updates
* `POST /services/details/view_model` - View model details
* `GET /services/details/list_models` - List models with filters
* `GET /services/details/list_services` - List all services
* `POST /services/details/view_service` - View service details
* `GET /health` - Health check

#### Key Features

* **Model Versioning**: Support for multiple versions per model with independent status management
* **Version Status**: ACTIVE versions are available for use, DEPRECATED versions are archived
* **Active Version Limits**: Configurable maximum active versions per model (default: 5)
* **Service Management**: Associate services with specific model versions
* **Task Type Support**: Filter and manage models by task type (ASR, TTS, NMT, etc.)
* **Metadata Tracking**: Comprehensive model information including languages, domains, benchmarks, and inference endpoints
* **A/B Testing**: Full experiment lifecycle management with traffic splitting and metrics

**Technology Stack**: FastAPI, PostgreSQL, Redis, SQLAlchemy

---

## 🎨 Simple UI Frontend

**Port**: 3000

### Core Features

* Modern, responsive web interface built with Next.js 13 and Chakra UI
* ASR testing with microphone recording and file upload
* TTS testing with text input and voice selection
* NMT testing with language pair selection
* Real-time WebSocket streaming for ASR and TTS
* API key management
* Request/response visualization with stats
* Audio waveform visualization

### New Features in v0.4

#### 1. Multi-Tenancy Management (NEW)

**Access**: Profile → Multi Tenant Management (Admin only)

**Capabilities**:
- Tenant listing with search and filters
- Tenant creation (2-step modal workflow)
- Tenant details (Overview and Users tabs)
- Tenant editing and status management
- Subscription management
- User CRUD scoped to tenant
- Role and service assignment

#### 2. Observability Dashboards (NEW)

**Real-Time Logs Dashboard**:
- View logs from all services
- Filter by service, level, text, time
- Statistics cards (errors, warnings, info)
- Pagination and search
- "View Trace" navigation

**Trace Visualization**:
- Complete request flow visualization
- Search by trace ID
- Visual timeline with span types
- Error highlighting
- Service breakdown

**Access**: Admin only with RBAC enforcement

#### 3. Model Management UI (UPDATED)

- View all models with filters
- Upload models via JSON (with validation)
- Activate/deprecate models
- Model version history
- Create services from models
- Service management interface
- **A/B testing experiments** (NEW)

#### 4. Enhanced API Key Management (UPDATED)

- Create API keys with permissions
- List and view key details
- **Select active API key** (NEW)
- Deactivate keys
- View last used timestamp
- Permission assignment

#### 5. Anonymous User Support (NEW)

- Try-It mode for NMT service
- No login required for testing
- Rate limit indicators
- Upgrade prompts

#### 6. Service Selector Dropdowns (NEW)

Multi-service selection for:
- TTS, LLM, OCR
- Transliteration
- Language Detection
- ASR, NMT

#### 7. UI Improvements

- **Service ID consistency** across all 12 services
- Fixed sign-up modal persistence issues
- Fixed dev environment localhost issues
- Graceful fallback for missing data
- Improved error messaging
- Better loading states

**Technology Stack**: Next.js 13, TypeScript, Chakra UI, TanStack React Query, Socket.IO Client

---

## 🛠️ Management Scripts

The platform includes several utility scripts for easy management:

### Start/Stop Services

```bash
# Start all services
./scripts/start-all.sh

# Stop all services
./scripts/stop-all.sh

# Stop and remove volumes (clean restart)
./scripts/stop-all.sh --volumes
```

### Service Management

```bash
# Restart a specific service
./scripts/restart-service.sh api-gateway-service

# Restart with rebuild
./scripts/restart-service.sh auth-service --build
```

### Monitoring

```bash
# View logs for all services
./scripts/logs.sh

# View logs for specific service
./scripts/logs.sh api-gateway-service

# Follow logs in real-time
./scripts/logs.sh -f metrics-service

# Check health status
./scripts/health-check-all.sh
```

### Infrastructure

```bash
# Initialize infrastructure (run after first start)
./scripts/init-infrastructure.sh
```

---

## 🔧 Configuration

### Environment Variables

The platform uses environment variables for configuration. Copy `env.template` to `.env` and customize:

```bash
# Global Configuration
COMPOSE_PROJECT_NAME=AI4I-Core-microservices
ENVIRONMENT=development

# Database Configuration
POSTGRES_USER=AI4I-Core_user
POSTGRES_PASSWORD=your_secure_password
POSTGRES_DB=AI4I-Core_platform

# Redis Configuration
REDIS_PASSWORD=your_redis_password

# JWT Configuration
JWT_SECRET_KEY=your_jwt_secret_key
JWT_REFRESH_SECRET_KEY=your_refresh_secret_key

# Service URLs
API_GATEWAY_URL=http://api-gateway-service:8080
# ... (see env.template for complete list)
```

### Service-Specific Configuration

Each microservice has its own environment file in `services/<service-name>/env.template`:

* `services/api-gateway-service/env.template`
* `services/auth-service/env.template`
* `services/config-service/env.template`
* `services/metrics-service/env.template`
* `services/telemetry-service/env.template`
* `services/alerting-service/env.template`
* `services/dashboard-service/env.template`
* `services/asr-service/env.template`
* `services/tts-service/env.template`
* `services/nmt-service/env.template`
* `frontend/simple-ui/.env.template`

---

## 🏥 Health Checks

All services include comprehensive health checks:

* **HTTP Health Endpoints**: Each service exposes `/health` endpoint
* **Docker Health Checks**: Built-in container health monitoring
* **Dependency Checks**: Services verify connectivity to their dependencies
* **Automated Monitoring**: Health check script monitors all services

---

## 🔒 Security

### Authentication & Authorization

* JWT tokens with configurable expiration
* OAuth2 provider integration (Google, GitHub, Microsoft)
* Role-based access control (RBAC)
* API key management
* Session management with Redis
* **Google OAuth integration** (NEW in v0.4)
* **Anonymous user support** (NEW in v0.4)
* **Enhanced API key encryption** (NEW in v0.4)

### Data Protection

* Input validation and sanitization
* SQL injection prevention
* XSS protection
* CSRF protection
* Data encryption at rest and in transit

### Network Security

* Service isolation with Docker networks
* Rate limiting per user and IP
* CORS configuration
* Trusted host middleware

---

## 📈 Monitoring & Observability

### Metrics Collection

* API usage metrics (request count, response time, error rate)
* System performance metrics (CPU, memory, disk I/O)
* Custom business metrics
* Real-time data streaming

### Logging

* Structured JSON logging
* Centralized log aggregation with OpenSearch
* Log collection via Fluent Bit from Docker containers
* Request tracing with correlation IDs
* Error logging with stack traces

### Distributed Tracing

* Jaeger integration for distributed tracing across microservices
* OpenTelemetry SDK integration
* Request flow visualization
* Trace correlation with logs
* Performance analysis and error tracking

### Observability Dashboards (NEW in v0.4)

* **Real-time logs dashboard** (Admin-only)
* **Trace visualization dashboard** (Admin-only)
* **RBAC-based access control**
* **Tenant-based filtering**
* **Seamless navigation** between logs and traces

### Alerting

* Machine learning-based anomaly detection
* Threshold-based alerting
* Multi-channel notifications (email, Slack, SMS)
* Alert escalation policies
* **Configurable alert definitions** (NEW in v0.4)
* **Prometheus integration** (NEW in v0.4)
* **Database-driven configuration** (NEW in v0.4)

### Dashboards

* Real-time metrics visualization
* Interactive charts and graphs
* Customizable dashboard layouts
* Executive reporting

---

## 🚀 Deployment

### Development

```bash
# Start with hot-reloading (uses docker-compose.override.yml)
docker-compose up -d

# View logs
docker-compose logs -f
```

### Production

```bash
# Build and start
docker-compose up -d --build

# Scale services
docker-compose up -d --scale api-gateway-service=3
```

### Kubernetes (Future)

* Kubernetes deployment manifests
* Service mesh integration (Istio)
* Horizontal Pod Autoscaling (HPA)
* ConfigMaps and Secrets management

---

## 🧪 Testing

### Running Tests

**Install Test Dependencies**:
```bash
cd tests
pip install -r requirements.txt
```

**Run All Tests**:
```bash
pytest
```

**Run Integration Tests**:
```bash
pytest -m integration
```

**Run Specific Service Tests**:
```bash
pytest tests/integration/test_asr_service.py
pytest tests/integration/test_tts_service.py
pytest tests/integration/test_nmt_service.py
```

**Run WebSocket Streaming Tests**:
```bash
pytest -m streaming
```

**Run E2E Tests**:
```bash
pytest -m e2e
```

**Generate Coverage Report**:
```bash
pytest --cov=services --cov-report=html
open htmlcov/index.html
```

### Frontend Tests

**Run Frontend Tests**:
```bash
cd frontend/simple-ui
npm test
```

**Run with Coverage**:
```bash
npm test -- --coverage
```

### Test Categories

* **Unit Tests**: Test individual functions/classes in isolation
* **Integration Tests**: Test service endpoints with real dependencies
* **E2E Tests**: Test complete user workflows with browser automation
* **Performance Tests**: Test response times and throughput

---

## 🔧 Troubleshooting

### Common Issues

**Services not starting**:
```bash
# Check logs
./scripts/logs.sh

# Check health
./scripts/health-check-all.sh
```

**Database connection issues**:
```bash
# Check PostgreSQL
docker-compose exec postgres pg_isready -U AI4I-Core_user

# Check Redis
docker-compose exec redis redis-cli ping
```

**Port conflicts**:
```bash
# Check port usage
netstat -tulpn | grep :8080

# Stop conflicting services
sudo systemctl stop apache2  # if using port 80
```

### Logs and Debugging

```bash
# View all logs
./scripts/logs.sh

# View specific service logs
./scripts/logs.sh api-gateway-service

# Follow logs in real-time
./scripts/logs.sh -f

# View logs with timestamps
./scripts/logs.sh -t
```

---

## 📚 Development Guidelines

### Code Structure

```
AI4I-Core-microservices/
├── services/                 # Microservices
│   ├── api-gateway-service/
│   ├── auth-service/
│   ├── config-service/
│   ├── metrics-service/
│   ├── telemetry-service/
│   ├── alerting-service/
│   ├── dashboard-service/
│   ├── asr-service/
│   ├── tts-service/
│   └── nmt-service/
├── frontend/                 # Frontend applications
│   └── simple-ui/
├── infrastructure/           # Infrastructure setup
│   ├── postgres/            # Database schemas
│   ├── influxdb/            # InfluxDB setup
│   ├── opensearch/          # OpenSearch setup
│   ├── fluent-bit/          # Fluent Bit log collection
│   ├── kafka/               # Kafka setup
│   ├── redis/               # Redis configuration
│   └── health-checks/       # Health check scripts
├── tests/                    # Test suites
│   ├── integration/
│   ├── e2e/
│   ├── fixtures/
│   └── conftest.py
├── docs/                     # Documentation
│   ├── API_DOCUMENTATION.md
│   ├── DEPLOYMENT.md
│   └── TROUBLESHOOTING.md
├── scripts/                  # Management scripts
├── docker-compose.yml        # Main compose file
├── docker-compose.override.yml  # Development overrides
├── env.template              # Environment template
└── README.md                 # This file
```

### Adding New Services

1. Create service directory in `services/`
2. Add Dockerfile, requirements.txt, and main.py
3. Add service to `docker-compose.yml`
4. Create database schema in `infrastructure/postgres/`
5. Add health check script
6. Update management scripts

### Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Add tests
5. Submit a pull request

---

## 🎬 Demo & Resources

### Demo Video

AI4I-Orchestrate V0.2  
https://www.youtube.com/watch?v=imGN0sT_YoE

### Test Cases

https://drive.google.com/drive/folders/1RKDyEHJge8RqfbtlXDQ4Mqok2Y_Nfkbc?usp=share_link

---

## 📚 Additional Documentation (v0.4)

### A/B Testing
- [A/B Testing Overview](services/model-management-service/docs/AB_TESTING.md)
- [A/B Testing Integration Guide](services/model-management-service/docs/AB_TESTING_INTEGRATION_GUIDE.md)
- [A/B Testing cURL Examples](services/model-management-service/docs/AB_TESTING_CURL_EXAMPLES.md)

### Service Documentation
- [ASR Service Documentation](services/asr-service/docs/SERVICE_DOCUMENTATION.md)
- [TTS Service Documentation](services/tts-service/docs/SERVICE_DOCUMENTATION.md)
- [NMT Service Documentation](services/nmt-service/docs/SERVICE_DOCUMENTATION.md)
- [Model Management Documentation](services/model-management-service/docs/SERVICE_DOCUMENTATION.md)

---

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

---

## 🤝 Support

For support and questions:

* Create an issue in the repository
* Check the troubleshooting section
* Review the logs for error details

---

## 🎯 Roadmap

### Future Enhancements

* Enhanced A/B testing
* Additional notification channels
* Advanced alerting features
* Advanced monitoring with Prometheus/Grafana
* Performance optimization

### Completed in v0.4

* ✅ Multi-tenant support
* ✅ A/B testing for models
* ✅ Observability dashboards
* ✅ Google OAuth integration
* ✅ Anonymous user access
* ✅ Enhanced alerting system
