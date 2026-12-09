# Testing & Quality Assurance Strategy (`TESTS.md`)

Inspired by *Iterative and Incremental Development of the ATLAS Publication Tracking System (2024)*, automated testing is a first-class requirement from Phase 1 onward. Every bounded context, database invariant, REST endpoint, SDK method, CLI command, and UI page has explicit test coverage.

---

## 1. Test Pyramid

| Layer | Location | Dependencies | Target Runtime |
| :--- | :--- | :--- | :--- |
| **1. Domain Unit Tests** | `backend/tests/unit/` | Zero DB, zero HTTP, zero Docker (pure Python + Pydantic) | `< 1 s` |
| **2. Application & HTTP Integration Tests** | `backend/tests/integration/` | FastAPI `TestClient` + transactional test DB (SQLite in-memory for fast loop; PostgreSQL 16 service container for full constraint/migration verification) + In-Memory Port Doubles (`InMemoryCalobaAdapter`, `InMemoryVPNAdapter`, `InMemoryMailerAdapter`) | `< 5 s` |
| **3. Migration Tests** | `backend/tests/migrations/` | Alembic `upgrade head` → `downgrade base` → `upgrade head` against PostgreSQL 16 | `< 5 s` |
| **4. SDK & CLI Tests** | `api/tests/` | `httpx.MockTransport` + Typer `CliRunner` (zero live server needed) | `< 1 s` |
| **5. Frontend Smoke Tests** | `frontend/tests/` | Dash layout instantiation, page registry check, callback unit tests with mocked `MembershipClient` | `< 2 s` |

---

## 2. Mandatory Test Cases by Bounded Context

### 2.1 `membership`
- Canonical `first.lastname` username validation (accepts `maria.silva`, rejects `Maria`, `singleword`, spaces, uppercase).
- Enrollment date invariant (`end_date < start_date` → `422` / domain error).
- Duplicate overlapping `ACTIVE` enrollment rejected with `409 CONFLICT`; historical `ENDED` + new `ACTIVE` enrollment allowed.
- `PREG` workflow: `PENDING → APPROVED` atomically creates `Member` + `Enrollment` + dispatches `PregApproved` event + writes `audit_logs`; re-approving already approved `PREG` returns `409`; `REJECTED` requires non-empty `rejection_reason`.
- Extending/ending an enrollment dispatches `EnrollmentEndDateChanged` / `EnrollmentEnded` and updates `caloba_accounts.expires_at`.

### 2.2 `accounts`
- Provisioning Caloba account calls `CalobaProviderPort`, persists `ACTIVE` metadata + `uid_number`, creates `SUCCEEDED` `provisioning_jobs` entry, and **verifies no plaintext password is stored in DB or `audit_logs`**.
- Issuing/recreating VPN calls `VPNProviderPort` (`openvpn_api`), returns one-time `password` + `ovpn_content`, increments `issued_count`, and **verifies neither password nor `.ovpn` key is persisted in PostgreSQL or `audit_logs`**.
- Provider failure marks `provisioning_jobs.status = FAILED`, stores `error_message`, and preserves transactional integrity without leaving corrupt half-created records.
- Drift reconciliation detects `ORPHAN_IN_LDAP`, `ORPHAN_IN_VPN`, `MISSING_IN_LDAP`, `STATUS_MISMATCH`, and `EXPIRED_ENROLLMENT_STILL_ACTIVE`.

### 2.3 `publications`
- Discriminated `venue_details` validation for `JOURNAL_ARTICLE`, `CONFERENCE_PAPER`, and `THESIS_PHD`/`THESIS_MSC`/`THESIS_TCC`.
- Case-insensitive DOI and arXiv deduplication (`409 CONFLICT` on duplicate DOI).
- Ordered `publication_authors` with both internal `member_id` authors and external co-authors (`member_id=None, external_name=...`), enforcing unique `author_order` per publication.
- Filtering by author, advisor, `work_type`, `status`, `research_group`, and year range.
- Valid **BibTeX** (`.bib`) and **CSV** export escaping special characters properly.

### 2.4 Security, RBAC & Audit
- Fail-closed behavior when `JWT_SECRET_KEY` is unset (`503`).
- Missing/invalid JWT or `X-API-Key` returns `401`.
- RBAC matrix verification: `MEMBER` cannot approve `PREG`, provision Caloba/VPN, or view `/api/v1/audit-logs` (`403`); `PROFESSOR` can approve their own supervisees' `PREG` but cannot revoke another group's Caloba account (`403`); `ADMIN` has full access.
- Every mutating endpoint produces an append-only `audit_logs` record with redacted secrets.
- Public endpoints (`/api/v1/public/publications`) return only `PUBLISHED`/`DEFENDED` items and never leak private member fields (`email_secondary`, `phone`, account statuses).

---

## 3. Running Tests (Planned Commands)

```bash
# Run all unit + HTTP + SDK + CLI + frontend smoke tests
make test

# Targeted runs
PYTHONPATH=backend pytest -v backend/tests/unit backend/tests/integration
PYTHONPATH=api pytest -v api/tests
PYTHONPATH=api:frontend pytest -v frontend/tests

# Full PostgreSQL + Alembic migration round-trip test
TEST_DATABASE_URL=postgresql+psycopg://... pytest -v backend/tests/migrations
```

---

## 4. Quality Gates

- All tests MUST pass before merging to `main`.
- Every bug fix MUST include a regression test.
- Zero secrets or real production dumps in test fixtures (use factories/faker/deterministic fixtures only).
