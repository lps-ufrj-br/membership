# Project Constitution — LPS Membership

This document defines the **non-negotiable engineering principles, technology choices, architectural boundaries, and security invariants** for the **LPS / UFRJ Membership** platform. Every pull request, migration, API endpoint, CLI command, and UI page must comply with these rules.

---

## 1. Mission & Guiding Philosophy

Inspired by 20+ years of the **CERN GLANCE** project (ALICE, ATLAS, LHCb — built with LPS/UFRJ), **LPS Membership** exists to be the **Single Source of Truth (SSOT)** for:
1. **People & Academic Lifecycle** (students, professors, researchers, technicians, collaborators, affiliations, enrollments, pre-registrations).
2. **Technical Accounts** (Caloba cluster OpenLDAP/Kerberos/SLURM accounts and OpenVPN credentials).
3. **Scientific Production** (journal articles, conference papers, theses/dissertations/TCCs, technical notes, datasets, and author lists).
4. **Accountability** (complete, immutable audit history of every mutation).

---

## 2. Mandatory Technology Stack

All code across the repository must standardize on the following stack (no ad-hoc framework proliferation):

| Layer | Mandatory Technologies | Notes |
| :--- | :--- | :--- |
| **Language & Typing** | Python **3.12+**, stdlib `typing` (`Protocol`, `Annotated`, `Literal`, `Optional`, `Sequence`, etc.) | Strict type annotations on all functions, domain models, ports, repositories, and endpoints. |
| **Data Validation & Schemas** | **Pydantic v2** (`BaseModel`, `Field`, discriminated unions, `pydantic-settings`) | Used for all API DTOs, domain value objects, JSONB validation, SDK models, and configuration. |
| **Backend Web Framework** | **FastAPI** + **Uvicorn** | Versioned REST API (`/api/v1/*`) with rich OpenAPI (`/docs`, `/redoc`) documentation. |
| **Database & Migrations** | **PostgreSQL 16** + **SQLAlchemy 2.0** (mapped typed ORM) + **Alembic** | All schema changes MUST be versioned in Alembic migrations (never `create_all` in production). |
| **CLI & Python SDK** | **Typer** + **Rich** + **httpx** + **Pydantic v2** | Packaged in `api/` (`membership_api` + `lps-member` CLI). |
| **Frontend Web UI** | **Plotly Dash** (multi-page) + **Dash Bootstrap Components** + **Dash AG Grid** | Pure HTTP client consuming `backend/` via `membership_api`. |
| **Testing & Quality** | **pytest**, **httpx.MockTransport**, **FastAPI TestClient**, **Typer CliRunner** | Automated tests required for every bounded context and migration. |
| **Runtime & Packaging** | **Docker** + **Docker Compose v2**, `pyproject.toml`, pinned `requirements` | Reproducible container images with `--only-binary=:all:` wheels where possible. |

---

## 3. Architectural Non-Negotiables

### 3.1 Strict Backend / Frontend Separation (GLANCE Standardized Rule)
- `frontend/` (**Dash**) **MUST NEVER** import from `backend/`, connect to PostgreSQL, call LDAP/SSH, or touch OpenVPN directly.
- `frontend/` communicates **exclusively** with `backend/` over HTTP/JSON through the typed `api/` SDK (`membership_api`).
- `backend/` (**FastAPI**) owns **100% of business rules, authorization (RBAC), validation, persistence, audit logging, and external integrations**.

### 3.2 Hexagonal Architecture + Domain-Driven Design (DDD)
Inside `backend/app/`, dependencies **MUST point inward**:
- `domain/` has **zero** imports from FastAPI, SQLAlchemy, httpx, or Dash. It defines entities, value objects, domain exceptions, domain events, and `typing.Protocol` ports.
- `application/` orchestrates use cases using `domain/` models and ports, plus Pydantic command/query DTOs and domain event handlers.
- `infrastructure/` implements the ports (PostgreSQL repositories, LDAP/Caloba adapter, OpenVPN REST `openvpn_api` adapter, SMTP mailer).
- `interfaces/http/` translates HTTP requests/responses into application commands/queries and enforces authentication/RBAC.

### 3.3 Bounded Context Isolation
The four contexts — `membership`, `accounts`, `publications`, and `audit` — communicate via explicit application services or **Domain Events**, never by reaching across into another context's internal ORM queries to bypass business invariants.

### 3.4 Single Source of Truth (SSOT) & Normalization
- Never duplicate mutable person or publication attributes across multiple tables (lessons from *ATLAS Publication Tracking* and *ATLAS HR Sync*).
- External technical state (LDAP `uidNumber`, OpenVPN `cert_status`) is synchronized via adapters and drift reconciliation — `membership` tracks authoritative lifecycle intent and sync metadata.

---

## 4. Security, Privacy & Data Integrity Invariants

1. **Zero Plaintext Secrets in Database:**
   - **NEVER** store Caloba user passwords, Kerberos keys, OpenVPN client passwords, or `.ovpn` private keys in PostgreSQL or audit logs.
   - Passwords generated during provisioning are returned once over TLS or emailed directly via SMTP and immediately discarded.
   - Portal user passwords use **Argon2id** hashing; API keys are stored only as **SHA-256** hashes with short display prefixes.
2. **Fail-Closed Authentication & RBAC:**
   - Every endpoint requires authentication **unless explicitly tagged as a public read-only endpoint** (e.g., `/health`, public published papers directory).
   - Missing or misconfigured signing secrets/API keys MUST fail closed (`503`), never default to open access.
3. **Immutable Audit Trail:**
   - Every mutating operation (`POST`, `PUT`, `PATCH`, `DELETE`, `PREG` review, account provisioning/revocation) MUST emit an `audit_logs` record capturing `actor`, `source` (`web | cli | sync`), `entity_type`, `entity_id`, `action`, and redacted `before_json` / `after_json`.
   - `audit_logs` is append-only (no `UPDATE` or `DELETE` endpoints).
4. **Canonical Username Convention:**
   - All LPS technical usernames (`preferred_username`, Caloba `uid`, OpenVPN CN) follow strict lowercase **`first.lastname`** (`^[a-z][a-z0-9_-]*\.[a-z][a-z0-9_-]*$`), matching `authenticator` and `openvpn`.
5. **Non-Overlapping Active Enrollments:**
   - A member cannot hold two overlapping `ACTIVE` enrollments with the same `(institute_id, research_group_id, role_type)`, and `end_date` (when set) must be `>= start_date`.

---

## 5. Development & Delivery Discipline

- **Iterative & Incremental Development (IID):** Deliver vertical slices end-to-end (schema + domain + REST + tests + CLI + UI) rather than big-bang rewrites.
- **Documentation as Code:** Any schema change, new endpoint, or CLI command MUST update the corresponding file in `context/`.
- **English Code & Docs:** Code identifiers, docstrings, SQL schemas, OpenAPI descriptions, `context/*.md`, and `README.md` files are written in concise English.
- **No Uncommitted Secret Files:** Real `.env`, `config.env`, and `*.key` files are gitignored; only `config.env.example` is tracked.
