# LPS / UFRJ — Membership System

Web platform, relational database, REST API, Python SDK, and CLI for managing **members & custom titles**, **projects, quota-based scholarships & incremental billing**, **HPC & VPN access** (Caloba cluster OpenLDAP/Kerberos/SLURM + OpenVPN), and **scientific production** (journal articles, conference papers, and theses) at the **Signal Processing Lab (LPS — COPPE/Poli/EE, UFRJ)**.

Architecturally inspired by the **CERN GLANCE** ecosystem (ALICE, ATLAS, and LHCb — developed in collaboration with LPS/UFRJ), built as a **modular monolith (Hexagonal + DDD)** on a unified Python stack: **FastAPI + Pydantic v2 + SQLAlchemy 2.0 + Alembic + PostgreSQL 16 + Typer + Rich + Plotly Dash**.

---

## Engineering Context & Specifications (`context/` — PT-BR)

All architectural decisions, specifications, database schemas, UI wireframes, and engineering rules live in [`context/`](context/README.md):

| Document | Purpose |
| :--- | :--- |
| [`context/CONSTITUTION.md`](context/CONSTITUTION.md) | Non-negotiable engineering principles, stack rules, modular boundaries, and security invariants |
| [`context/SPECS.md`](context/SPECS.md) | Master index linking all 8 per-module SPECs in [`context/specs/`](context/specs/) (`SPEC_MEMBERSHIP`, `SPEC_PROJECTS`, `SPEC_BILLING`, `SPEC_CLUSTER`, `SPEC_VPN`, `SPEC_PUBLICATIONS`, `SPEC_COMMUNICATIONS`, `SPEC_ADMIN`) |
| [`context/ARCHITECTURE.md`](context/ARCHITECTURE.md) | Modular Hexagonal + DDD backend, strict Backend/Frontend separation, domain events, and REST v1 contracts |
| [`context/DATABASE.md`](context/DATABASE.md) | PostgreSQL 16 ER model, normalized tables, JSONB schemas, constraints, and Alembic migrations |
| [`context/CLI.md`](context/CLI.md) | `membership_api` Python SDK and `lps-member` Typer/Rich CLI specification |
| [`context/FRONTEND.md`](context/FRONTEND.md) | Plotly Dash multi-page technical specification (HTTP-only client via `membership_api`) |
| [`context/UI_DESIGN.md`](context/UI_DESIGN.md) | GLANCE-inspired page design spec, wireframes, design tokens, and responsive viewports |
| [`context/MOCK_DATA.md`](context/MOCK_DATA.md) | Offline demo database seed & mock provider specs (`PROVIDERS_MODE=mock`) for instant UI testing |
| [`context/TESTS.md`](context/TESTS.md) | Automated test pyramid, doubles/mocks, coverage gates, and CI verification |
| [`docs/references/`](docs/references/README.md) | Peer-reviewed CERN GLANCE reference papers (ALICE, ATLAS, LHCb — CHEP 2023/2024) |

---

## Planned Modular Repository Layout

```text
membership/
├── context/            # Engineering constitution, SPECS, architecture, DB, CLI, frontend, UI & tests (PT-BR)
├── docs/references/    # Official CERN CDS GLANCE papers studied as architectural inspiration
├── backend/            # FastAPI + Pydantic v2 + SQLAlchemy 2.0 + Alembic + PostgreSQL (Docker)
│   └── app/modules/    # Domain modules: membership/, projects/, billing/, hpc/, publications/, communications/, admin/
├── api/                # Installable Python SDK (`membership_api`) + Typer/Rich CLI (`lps-member`)
├── frontend/           # Plotly Dash multi-page web client (HTTP-only, talks exclusively to backend/)
├── docker-compose.yaml
└── Makefile
```

---

## Current Status

- **Phase 0 (Context, Architecture, DB & UI Specs):** Complete (`context/` + `docs/references/`).
- **Phase 1 (Modular Backend & Database):** Next — PostgreSQL 16, Alembic migrations, FastAPI modules (`membership`, `hpc`, `publications`, `audit`), RBAC, and `pytest`.
- **Phase 2 (SDK, CLI & Infrastructure Adapters):** `membership_api`, `lps-member`, OpenVPN (`openvpn_api`), and HPC (`auth-server`) integration.
- **Phase 3 (Plotly Dash Frontend):** Multi-page GLANCE-inspired web portal following [`context/UI_DESIGN.md`](context/UI_DESIGN.md).
