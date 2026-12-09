# Engineering Context Index (`context/`)

This directory defines the **authoritative context, constitution, specifications, architecture, database schema, CLI, frontend, and test contracts** for **LPS Membership**.

Both human engineers and AI coding agents **MUST** consult these documents before adding features, changing schemas, or modifying interfaces.

---

## Recommended Reading Order

1. **[`CONSTITUTION.md`](CONSTITUTION.md)** — Core principles, mandatory Python stack (`typer`, `typing`, `pydantic`, `fastapi`, `dash`), strict Backend/Frontend separation, security invariants, and coding standards.
2. **[`SPECS.md`](SPECS.md)** — Complete functional and non-functional requirements across all 4 bounded contexts (`membership`, `accounts`, `publications`, `audit`), RBAC permissions, state machines, and phased delivery plan.
3. **[`ARCHITECTURE.md`](ARCHITECTURE.md)** — Hexagonal Architecture + DDD layers, system topology, domain events, external service ports (`auth-server`, `vpn-server`, SMTP), and REST API v1 contract.
4. **[`DATABASE.md`](DATABASE.md)** — PostgreSQL 16 ER diagram, table definitions, constraints, Pydantic-validated JSONB structures, and Alembic migration rules.
5. **[`CLI.md`](CLI.md)** — Python SDK (`membership_api`) and `lps-member` Typer/Rich CLI specification.
6. **[`FRONTEND.md`](FRONTEND.md)** — Plotly Dash multi-page web UI design (GLANCE-inspired navigation, components, RBAC guards, HTTP-only contract).
7. **[`TESTS.md`](TESTS.md)** — Automated test pyramid, fixtures, mocks, coverage expectations, and CI checks.

---

## Reference Material

See [`../docs/references/README.md`](../docs/references/README.md) for the 6 official CERN GLANCE papers used as architectural inspiration.
