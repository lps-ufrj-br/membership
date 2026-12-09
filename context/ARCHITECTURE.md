# System Architecture (`ARCHITECTURE.md`)

**LPS Membership** adopts **Hexagonal Architecture (Ports & Adapters)** combined with **Domain-Driven Design (DDD)** and **strict Backend / Frontend separation**, directly mirroring the modern CERN GLANCE standardized architecture (*CHEP 2023 — ALICE, ATLAS, LHCb*).

---

## 1. High-Level System Topology

```mermaid
flowchart LR
    subgraph Clients["Clients (Zero Direct DB Access)"]
        DASH["frontend/ — Plotly Dash\n(Web UI: Sidebar + Breadcrumbs + AG Grid)"]
        CLI["api/ — lps-member CLI\n(Typer + Rich)"]
        EXT["External LPS Tools\n(datacenter / play, scripts, CI)"]
    end

    SDK["api/membership_api\n(Typed httpx + Pydantic v2 SDK)"]

    DASH --> SDK
    CLI --> SDK
    EXT --> SDK

    subgraph Backend["backend/ — FastAPI REST Server (Hexagonal + DDD)"]
        HTTP["interfaces/http\n(/api/v1/*, JWT/API-Key RBAC, OpenAPI)"]
        APP["application/\n(Use Cases, Command/Query DTOs, Event Bus)"]
        DOM["domain/\n(Entities, Value Objects, Invariants, Ports)"]
        INFRA["infrastructure/\n(Repositories & External Adapters)"]

        HTTP --> APP --> DOM
        APP --> INFRA
        INFRA -.implements.-> DOM
    end

    SDK -->|"HTTP/JSON (REST /api/v1)"| HTTP

    subgraph External["Persistence & LPS Cluster Infrastructure"]
        PG[("PostgreSQL 16\n(SSOT Database)")]
        AUTH["auth-server\n(OpenLDAP + Kerberos\nCaloba Cluster)"]
        VPN["vpn-server\n(openvpn_api REST)"]
        SMTP["SMTP Relay\n(cluster@lps.ufrj.br)"]
    end

    INFRA --> PG
    INFRA --> AUTH
    INFRA --> VPN
    INFRA --> SMTP
```

---

## 2. Backend Internal Layers (`backend/app/`)

Dependencies strictly follow the **Dependency Inversion Principle** (outer layers depend on inner layers; `domain/` depends on nothing external):

```text
backend/app/
├── config.py                    # pydantic-settings configuration (env-driven, fail-closed)
├── main.py                      # FastAPI app factory, lifespan, exception handlers, CORS, middleware
├── domain/                      # PURE PYTHON + typing + Pydantic value objects (ZERO FastAPI/SQLAlchemy)
│   ├── common/
│   │   ├── errors.py            # DomainError hierarchy (NotFound, Conflict, InvariantViolation, Forbidden)
│   │   ├── events.py            # Base DomainEvent + EventBus protocol
│   │   └── value_objects.py     # Username (first.lastname), Email, DateRange, ORCID, DOI
│   ├── membership/
│   │   ├── entities.py          # Member, Enrollment, PreRegistration, Institute, ResearchGroup, FundingAgency
│   │   ├── events.py            # MemberRegistered, PregApproved, EnrollmentEndDateChanged, EnrollmentEnded
│   │   └── ports.py             # MemberRepository, EnrollmentRepository, PregRepository (typing.Protocol)
│   ├── accounts/
│   │   ├── entities.py          # CalobaAccount, VPNCredential, ProvisioningJob, DriftReport
│   │   ├── events.py            # CalobaProvisioned, VPNIssued, AccountRevoked
│   │   └── ports.py             # AccountRepository, CalobaProviderPort, VPNProviderPort, MailerPort
│   ├── publications/
│   │   ├── entities.py          # Publication, PublicationAuthor, VenueDetails (discriminated union)
│   │   ├── bibtex.py            # Pure BibTeX serializer
│   │   └── ports.py             # PublicationRepository
│   └── audit/
│       ├── entities.py          # AuditEntry, AuthUser, ApiKeyRecord
│       └── ports.py             # AuditRepository, AuthRepository
├── application/                 # USE CASES & EVENT HANDLERS
│   ├── membership/              # create_member, list_members, add_enrollment, update_enrollment, review_preg
│   ├── accounts/                # provision_caloba, lock_caloba, issue_vpn, recreate_vpn, revoke_vpn, reconcile
│   ├── publications/            # create_publication, update_publication, export_bibtex
│   ├── audit/                   # record_audit, query_audit
│   └── event_handlers.py        # Subscribers connecting PREG approval & enrollment end_date to accounts/email
├── infrastructure/              # CONCRETE ADAPTERS
│   ├── db/
│   │   ├── session.py           # SQLAlchemy 2.0 engine & Unit-of-Work session factory
│   │   ├── models.py            # SQLAlchemy 2.0 declarative ORM mappings
│   │   └── repositories/        # Postgres implementations of domain ports
│   ├── providers/
│   │   ├── vpn_rest.py          # VPNProviderPort -> calls openvpn_api.OpenVPNClient
│   │   ├── caloba_adapter.py    # CalobaProviderPort -> REST/SSH/Mock adapter for auth-server
│   │   └── smtp_mailer.py       # MailerPort -> SMTP notifications (cluster@lps.ufrj.br)
│   └── security/
│       ├── passwords.py         # Argon2id hashing + cryptographically secure token generation
│       ├── jwt_service.py       # Access/refresh JWT issuance & verification
│       └── ldap_auth.py         # Optional Phase 2 LDAP bind verifier
└── interfaces/
    └── http/                    # FASTAPI ROUTERS & HTTP SCHEMAS
        ├── deps.py              # Dependency injection (UoW, current_user, RBAC guards)
        ├── schemas/             # Pydantic v2 request/response DTOs
        └── routers/
            ├── health.py        # /health, /ready
            ├── auth.py          # /api/v1/auth/* (login, me, api-keys)
            ├── catalogs.py      # /api/v1/institutes, /research-groups, /funding-agencies
            ├── members.py       # /api/v1/members/*, /enrollments/*
            ├── preg.py          # /api/v1/pre-registrations/*
            ├── accounts.py      # /api/v1/accounts/caloba/*, /accounts/vpn/*, /accounts/reconcile
            ├── publications.py  # /api/v1/publications/* (including /export/bibtex, /export/csv)
            ├── audit.py         # /api/v1/audit-logs
            └── public.py        # /api/v1/public/* (optional unauthenticated published catalog)
```

---

## 3. Domain Events & Cross-Context Flows

Inspired by *Enhancing data consistency in ATLAS and CERN HR databases (2024)*, cross-context automation uses explicit **Domain Events** dispatched after the primary database commit succeeds:

### 3.1 `PREG` Approval → Member + Caloba + VPN Onboarding
```mermaid
sequenceDiagram
    actor Prof as Professor / Admin
    participant API as FastAPI Backend
    participant DB as PostgreSQL
    participant Auth as auth-server (Caloba)
    participant VPN as vpn-server (openvpn_api)
    participant Mail as SMTP (cluster@lps.ufrj.br)

    Prof->>API: POST /api/v1/pre-registrations/{id}/approve
    API->>DB: Tx: Create Member + Enrollment + AuditLog + ProvisioningJob(s)
    DB-->>API: Committed
    API-->>API: Emit PregApproved event
    opt needs_caloba_account = true
        API->>Auth: CalobaProviderPort.create_account(username, groups)
        Auth-->>API: uidNumber + temp password
        API->>DB: Update caloba_accounts (ACTIVE) + job SUCCEEDED
    end
    opt needs_vpn = true
        API->>VPN: VPNProviderPort.create_client(username)
        VPN-->>API: ovpn_content + random password
        API->>DB: Update vpn_credentials (VALID) + job SUCCEEDED
    end
    API->>Mail: Send welcome email (Caloba creds + .ovpn attachment)
    API-->>Prof: 200 OK (member + provisioning summary, zero secrets stored in DB)
```

### 3.2 Enrollment End-Date Change / Termination
1. A `PROFESSOR` or `ADMIN` updates `enrollment.end_date` or marks an enrollment `ENDED`.
2. Domain entity emits `EnrollmentEndDateChanged` / `EnrollmentEnded`.
3. Event handler checks whether the member has any other `ACTIVE` enrollment:
   - If **another active enrollment exists**: updates `caloba_accounts.expires_at` to the maximum active end date.
   - If **no active enrollment remains**: sets account review flag / schedules expiration, notifies `ADMIN` via SMTP, and (when explicitly triggered via offboarding) locks Caloba + revokes OpenVPN certificate.

---

## 4. REST API v1 Contract Summary

All routes under `/api/v1` return JSON with consistent error envelopes (`{"error_code": "...", "detail": "...", "request_id": "..."}`) and cursor/offset pagination (`{"total": N, "limit": 50, "offset": 0, "items": [...]}`).

| Group | Endpoints |
| :--- | :--- |
| **Health** | `GET /health`, `GET /ready` |
| **Auth** | `POST /api/v1/auth/login`, `GET /api/v1/auth/me`, `GET/POST/DELETE /api/v1/auth/api-keys` |
| **Catalogs** | `GET/POST/PATCH /api/v1/institutes`, `/api/v1/research-groups`, `/api/v1/funding-agencies` |
| **Members** | `GET/POST /api/v1/members`, `GET/PATCH /api/v1/members/{id}`, `GET/POST /api/v1/members/{id}/enrollments`, `PATCH /api/v1/enrollments/{id}` |
| **PREG** | `GET/POST /api/v1/pre-registrations`, `POST /api/v1/pre-registrations/{id}/approve`, `POST /api/v1/pre-registrations/{id}/reject` |
| **Caloba Accounts** | `GET /api/v1/accounts/caloba`, `POST /api/v1/members/{id}/caloba`, `PATCH /api/v1/accounts/caloba/{id}`, `POST /api/v1/accounts/caloba/{id}/{lock\|unlock\|reset-password\|revoke}` |
| **VPN Credentials** | `GET /api/v1/accounts/vpn`, `POST /api/v1/members/{id}/vpn`, `POST /api/v1/accounts/vpn/{id}/recreate`, `DELETE /api/v1/accounts/vpn/{id}` |
| **Sync & Jobs** | `POST /api/v1/accounts/reconcile`, `GET /api/v1/provisioning-jobs` |
| **Publications** | `GET/POST /api/v1/publications`, `GET/PATCH/DELETE /api/v1/publications/{id}`, `PUT /api/v1/publications/{id}/authors`, `GET /api/v1/publications/export/{bibtex\|csv}` |
| **Audit** | `GET /api/v1/audit-logs` |
| **Public (optional)** | `GET /api/v1/public/publications`, `GET /api/v1/public/research-groups` |

---

## 5. External Adapter Strategy (Hexagonal Ports)

| Port (`domain/accounts/ports.py`) | Production Adapter | Development / Test Adapter |
| :--- | :--- | :--- |
| `VPNProviderPort` | `OpenVPNRestAdapter` using `openvpn_api.OpenVPNClient` against `vpn-server` (`146.164.147.6:8080`) | `InMemoryVPNAdapter` |
| `CalobaProviderPort` | Configurable: `CalobaRestAdapter` (when `auth-server` exposes REST) or `CalobaSSHAdapter` (calling `auth-user --json` on `auth-server`) | `InMemoryCalobaAdapter` |
| `MailerPort` | `SMTPMailerAdapter` (`cluster@lps.ufrj.br`) | `InMemoryMailerAdapter` (captures rendered messages) |

---

## 6. Deployment Architecture (Docker Compose)

`docker-compose.yaml` defines three services on an internal bridge network:
1. **`postgres`** (`postgres:16-alpine`): persistent named/NFS volume, healthcheck (`pg_isready`).
2. **`backend`** (`backend/Dockerfile`, `python:3.12-slim`): runs `alembic upgrade head` on startup (or via init command) + `uvicorn app.main:app`, exposes `8000` (bound to `127.0.0.1` or reverse proxy).
3. **`frontend`** (`frontend/Dockerfile`, `python:3.12-slim`): runs Plotly Dash via Gunicorn (`gunicorn app.main:server`), talks to `http://backend:8000` internally, exposes `8050` behind Nginx Proxy Manager with HTTPS.
