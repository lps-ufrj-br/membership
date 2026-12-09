# LPS / UFRJ — Membership System

Web platform, relational database, REST API, Python SDK, and CLI for managing **members** (students, professors, researchers, collaborators), **computing & VPN accounts** (Caloba cluster OpenLDAP/Kerberos + OpenVPN), and **scientific production** (journal articles, conference papers, and theses) at the **Signal Processing Lab (LPS — COPPE/Poli/EE, UFRJ)**.

Architecturally inspired by the **CERN GLANCE** ecosystem (ALICE, ATLAS, and LHCb — developed in collaboration with LPS/UFRJ), adapted to a modern Python stack: **FastAPI + Pydantic v2 + SQLAlchemy 2.0 + Alembic + PostgreSQL 16 + Typer + Rich + Plotly Dash**.

---

## Documentation & Engineering Context

All architectural decisions, specifications, database schemas, and engineering rules live in [`context/`](context/README.md):

| Document | Purpose |
| :--- | :--- |
| [`context/CONSTITUTION.md`](context/CONSTITUTION.md) | Non-negotiable engineering principles, stack rules, security invariants, and layer boundaries |
| [`context/SPECS.md`](context/SPECS.md) | Functional & non-functional requirements, RBAC matrix, workflows (`PREG`, accounts, publications) |
| [`context/ARCHITECTURE.md`](context/ARCHITECTURE.md) | Hexagonal + DDD backend, strict Backend/Frontend separation, domain events, REST contracts |
| [`context/DATABASE.md`](context/DATABASE.md) | PostgreSQL 16 ER model, normalized tables, JSONB schemas, constraints, and Alembic migrations |
| [`context/CLI.md`](context/CLI.md) | `membership_api` Python SDK and `lps-member` Typer/Rich CLI specification |
| [`context/FRONTEND.md`](context/FRONTEND.md) | Plotly Dash multi-page web interface specification (GLANCE-inspired sidebar & breadcrumbs) |
| [`context/TESTS.md`](context/TESTS.md) | Testing pyramid, fixtures, mocks, coverage gates, and CI verification |
| [`docs/references/`](docs/references/README.md) | Peer-reviewed CERN GLANCE reference papers (ALICE, ATLAS, LHCb — CHEP 2023/2024) |

---

## Planned Repository Layout

```text
membership/
├── context/          # Engineering constitution, SPECS, architecture, DB, CLI, frontend & test specs
├── docs/references/  # Official CERN CDS GLANCE papers studied as architectural inspiration
├── backend/          # FastAPI + Pydantic v2 + SQLAlchemy 2.0 + Alembic + PostgreSQL (Docker)
├── api/              # Installable Python SDK (`membership_api`) + Typer/Rich CLI (`lps-member`)
├── frontend/         # Plotly Dash multi-page web client (HTTP-only, talks exclusively to backend/)
├── docker-compose.yaml
└── Makefile
```

---

## Current Status

- **Phase 0 (Context & Specs):** Complete (`context/` + `docs/references/`).
- **Phase 1 (Backend Core & Database):** Next — PostgreSQL 16, Alembic migrations, FastAPI REST API, RBAC, and unit/integration tests.
- **Phase 2 (SDK, CLI & Infrastructure Adapters):** `membership_api`, `lps-member`, OpenVPN (`openvpn_api`), and Caloba (`auth-server`) integration.
- **Phase 3 (Plotly Dash Frontend):** Multi-page GLANCE-inspired web portal.
