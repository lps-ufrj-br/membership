# Functional & Non-Functional Specifications (`SPECS.md`)

This specification defines **what** the **LPS Membership** system must do, who uses it, how workflows transition between states, and the acceptance criteria for each delivery phase.

---

## 1. User Personas & Role-Based Access Control (RBAC)

| Role | Who | Capabilities |
| :--- | :--- | :--- |
| **`ADMIN`** | LPS / Caloba sysadmins (`cluster` team) | Full CRUD across all bounded contexts; approve/reject `PREG`; create/lock/unlock/revoke Caloba & VPN accounts; run drift reconciliation; manage reference catalogs (institutes, research groups, funding agencies); manage API keys; inspect full audit logs. |
| **`PROFESSOR`** | LPS faculty / Team Leaders / Advisors | Submit `PREG` for incoming students/researchers; approve/reject `PREG` for their own supervisees; view and extend enrollment `end_date` for their supervisees; request Caloba/VPN provisioning for supervisees; full CRUD on publications/theses where they are author or advisor. |
| **`MEMBER`** | Enrolled students, postdocs, researchers, technicians | View/edit own non-authoritative profile fields (secondary email, ORCID, Lattes, GitHub, photo); view own enrollments, Caloba account status, and VPN status; create/edit draft publications/theses where they are an author; export own BibTeX/CV list. |
| **`SERVICE`** | Automated systems (`datacenter` / `play`, `lps-member` CLI, scheduled sync jobs) | Scoped API-key access (`read`, `provision`, `sync`, `admin`) via `X-API-Key` header. |
| **`PUBLIC`** | Unauthenticated visitors (optional, configurable) | Read-only access to explicitly published directory endpoints: `GET /api/v1/public/publications` (`status IN (PUBLISHED, DEFENDED)`) and `GET /api/v1/public/research-groups`. |

---

## 2. Bounded Context Specifications

### 2.1 Context 1: `membership` — People, Affiliations & Pre-Registration (`PREG`)

#### Functional Requirements
- **M-01 (Member Registry):** Register and search people with canonical `preferred_username` (`first.lastname`), full name, primary/secondary email, academic identifiers (`orcid`, `lattes_url`, `github_username`, optional `cern_person_id`), and active flag.
- **M-02 (Reference Catalogs):** Maintain normalized reference tables for `institutes` (e.g., UFRJ/COPPE, UFRJ/Poli, CERN, LIP), `research_groups` (e.g., ATLAS, ALICE, LHCb, Sonar/Radar, AI), and `funding_agencies` (CNPq, CAPES, FAPERJ, RENAFAE, Finep).
- **M-03 (Enrollment History):** Track full historical timeline of a member's roles (`UNDERGRAD_IC`, `MASTER_STUDENT`, `PHD_STUDENT`, `POSTDOC`, `PROFESSOR`, `RESEARCHER`, `TECHNICIAN`, `EXTERNAL_COLLABORATOR`), program (e.g., `PEE/COPPE`, `DEL/Poli`), `advisor_id`, `co_advisor_id`, `funding_agency_id`, `start_date`, `end_date`, and `status` (`ACTIVE`, `ENDED`, `SUSPENDED`).
  - *Invariant:* `end_date >= start_date` when `end_date` is set.
  - *Invariant:* No overlapping `ACTIVE` enrollments with identical `(member_id, institute_id, research_group_id, role_type)`.
  - *Domain Event:* Updating `end_date` or ending an enrollment emits `EnrollmentEndDateChanged` / `EnrollmentEnded`, triggering account expiration/review notifications (mirrors *ATLAS HR Sync Section 5.3*).
- **M-04 (Pre-Registration `PREG` Workflow):** Inspired by ATLAS/ALICE GLANCE `PREG`:
  - A `PROFESSOR`, `ADMIN`, or intake form submits a `PreRegistration` containing personal data, initial enrollment details, advisor, and requested technical access (`needs_caloba_account: bool`, `needs_vpn: bool`, `caloba_groups: list[str]`).
  - **State Machine:** `PENDING` → `APPROVED` (atomically creates `Member` + `Enrollment` + dispatches optional account provisioning jobs) OR `PENDING` → `REJECTED` (requires `rejection_reason`).
- **M-05 (Directory & Filtering):** Filter members by status (`ACTIVE`/`INACTIVE`), `role_type`, `research_group`, `institute`, `advisor`, `funding_agency`, `has_caloba`, `has_vpn`, and free-text search (name, username, email, ORCID). Export results to JSON and CSV.

---

### 2.2 Context 2: `accounts` — Caloba Cluster & OpenVPN Account Management

#### Functional Requirements
- **A-01 (Caloba Account Lifecycle):** Track and manage cluster computing accounts (`auth-server` OpenLDAP + MIT Kerberos + SLURM association):
  - Fields: `username` (`first.lastname`), `uid_number`, `gid_number`, `posix_groups` (e.g., `lps`, `atlas`, `alice`, `lhcb`), `kerberos_principal` (`<user>@LPS.UFRJ.BR`), `home_dir` (`/home/<user>`), `slurm_account`, `status`, `expires_at`, `last_synced_at`.
  - **State Machine:**
    - `PENDING` → `ACTIVE` (provisioned on `auth-server`)
    - `ACTIVE` ↔ `LOCKED` (temporary administrative lock / suspension)
    - `ACTIVE` → `EXPIRED` (enrollment ended or `expires_at` passed)
    - `ACTIVE | LOCKED | EXPIRED` → `REVOKED` (permanent offboarding)
  - Actions: `provision`, `update-groups`, `reset-password` (returns ephemeral password / sends welcome email; never persisted), `lock`, `unlock`, `revoke`.
- **A-02 (OpenVPN Credential Lifecycle):** Integrate directly with the `openvpn` REST sidecar (`openvpn_api` SDK):
  - Fields: `vpn_username` (`first.lastname`), `cert_status` (`PENDING`, `VALID`, `REVOKED`, `EXPIRED`), `valid_from`, `valid_until`, `issued_count`, `last_synced_at`, `revocation_reason`.
  - Actions:
    - `issue` → calls `POST /clients` on `vpn-server` (random-password-only policy), returns/emails `.ovpn` + random password once, records `VALID` metadata (never stores password or `.ovpn` private key in DB).
    - `recreate` → calls `POST /clients/{username}/recreate` when user forgets VPN password (atomically revokes old cert, increments `issued_count`).
    - `revoke` → calls `DELETE /clients/{username}?remove=true` on offboarding or security incident.
- **A-03 (Unified Onboarding & Offboarding):**
  - Single endpoint/command to provision **both** Caloba + VPN for an active member and send a consolidated welcome email via SMTP (`cluster@lps.ufrj.br`) with optional `.ovpn` attachment.
  - Single offboarding operation to end active enrollments, lock/revoke Caloba account, and revoke OpenVPN certificate.
- **A-04 (Drift Detection & Reconciliation):**
  - Periodic or on-demand `reconcile` job comparing `membership` DB vs `auth-server` (LDAP) vs `vpn-server` (`openvpn_api` `GET /clients`).
  - Reports discrepancies (`ORPHAN_IN_LDAP`, `ORPHAN_IN_VPN`, `MISSING_IN_LDAP`, `STATUS_MISMATCH`, `EXPIRED_ENROLLMENT_STILL_ACTIVE`) without destructive auto-deletion unless explicitly confirmed by an `ADMIN`.
- **A-05 (Provisioning Job Log):** Every external provisioning/sync call is recorded in `provisioning_jobs` with status (`QUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED`), structured error details, and retry support.

---

### 2.3 Context 3: `publications` — Papers, Conference Notes & Theses

#### Functional Requirements
- **P-01 (Normalized Scientific Work Model):** Inspired by *ATLAS Publication Tracking System*:
  - Single `publications` table stores shared metadata for all work types:
    - `JOURNAL_ARTICLE`
    - `CONFERENCE_PAPER`
    - `THESIS_TCC` (Undergraduate Capstone)
    - `THESIS_MSC` (Master's Dissertation)
    - `THESIS_PHD` (Doctoral Thesis)
    - `TECHNICAL_NOTE`
    - `BOOK_CHAPTER`
    - `DATASET`
    - `SOFTWARE`
  - Subtype-specific metadata is validated by **Pydantic v2 discriminated unions** and stored in `venue_details` (`JSONB`):
    - *Journal:* `journal_name`, `volume`, `issue`, `pages`, `issn`, `publisher`, `qualis`
    - *Conference:* `conference_name`, `acronym`, `location`, `proceedings_title`, `presentation_type` (`ORAL | POSTER | KEYNOTE`)
    - *Thesis:* `degree`, `program` (e.g., `PEE/COPPE`), `institution`, `defense_date`, `pantheon_url`, `committee` (`list[str]`)
    - *Technical Note / Software / Dataset:* `report_number`, `version`, `license`, `repository_url`
- **P-02 (Ordered Multi-Author & Advisor Attribution):**
  - `publication_authors` links `Publication` ↔ `Member` with explicit `author_order` (`1..N`) and `role` (`FIRST_AUTHOR`, `CORRESPONDING`, `CO_AUTHOR`, `ADVISOR`, `CO_ADVISOR`, `COMMITTEE`).
  - Supports **external co-authors** (`member_id = NULL`, `external_name`, `external_affiliation`, `external_orcid`) so full author lists are preserved even when co-authors are outside LPS.
- **P-03 (Publication Workflow):**
  - State transitions: `DRAFT` → `INTERNAL_REVIEW` → `SUBMITTED` → `ACCEPTED` → `PUBLISHED` (or `DEFENDED` for theses; `WITHDRAWN` from non-final states).
  - Deduplication guard on normalized `doi` and `arxiv_id` (case-insensitive unique partial indexes).
- **P-04 (Author & Lab Reporting / Export):**
  - Query publications by `member_id` (as author or advisor), `work_type`, `status`, `research_group`, `year` / `year_from..year_to`, and full-text search on title/abstract/keywords.
  - Export endpoints: **BibTeX** (`.bib`), **CSV**, and **JSON** (supporting CNPq/CAPES/Sucupira annual lab reports!).

---

### 2.4 Context 4: `audit` — Immutable Audit Trail

- **AU-01:** Every write operation across `membership`, `accounts`, and `publications` writes an append-only row to `audit_logs` within the same database transaction (where possible) or immediately upon job completion.
- **AU-02:** Sensitive fields (`password`, `token`, `api_key`, `ovpn_content`, `ca_passphrase`) MUST be stripped/redacted before writing `before_json` / `after_json`.
- **AU-03:** Admins can query audit history by `entity_type`, `entity_id`, `actor`, `action`, `source`, and date range.

---

## 3. Non-Functional Requirements

| Category | Requirement |
| :--- | :--- |
| **Performance** | Standard paginated list queries (`<= 100` rows) complete in `< 200 ms` p95 on PostgreSQL 16. |
| **Data Integrity** | Foreign keys, unique constraints, and check constraints enforced at the PostgreSQL level in addition to Pydantic domain validation. |
| **Availability & Deployment** | Runs via `docker compose up -d` on Debian 13 (Trixie) with healthchecks on `postgres`, `backend`, and `frontend`. |
| **Observability** | Structured JSON logging in `backend/` with request ID, actor, HTTP status, and latency; `/health` and `/ready` endpoints. |
| **Testability** | Domain and application layers run with zero external infrastructure (mocked ports + in-memory/test DB) in `< 5 s`. |
| **Extensibility** | Adding a new external account provider (e.g., GitLab, Nextcloud, Indico) requires only adding a new `Protocol` port + adapter without touching core membership domain logic. |

---

## 4. Phased Delivery Roadmap (IID)

| Phase | Scope | Definition of Done |
| :--- | :--- | :--- |
| **Phase 0** | `context/` & `docs/references/` | All architecture, specs, DB, CLI, frontend, and test docs approved. |
| **Phase 1** | `backend/` Core + PostgreSQL 16 + Alembic | Docker Compose (`postgres` + `backend`), all tables migrated, JWT + API Key auth, RBAC, full CRUD for `membership`, `accounts` (DB + mock adapters), `publications` (including BibTeX export), `audit`, and passing `pytest` suite. |
| **Phase 2** | `api/` SDK & `lps-member` CLI + Real Adapters | Installable `membership_api` + Typer/Rich CLI, live `openvpn_api` adapter (`vpn-server`), Caloba `auth-server` adapter, SMTP welcome mailer, and drift reconciliation command. |
| **Phase 3** | `frontend/` Plotly Dash Web Portal | Multi-page GLANCE-inspired Dash UI (Dashboard, Members, PREG Approval Queue, Caloba Accounts, VPN Credentials, Publications & Theses, Audit Viewer) consuming `backend/` solely via `membership_api`. |
