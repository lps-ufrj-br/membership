# Frontend Web Application Specification (`FRONTEND.md`)

The web portal (`frontend/`) is built with **Plotly Dash** (multi-page) and serves as a **strictly decoupled HTTP client** of `backend/` — directly inspired by the refactored **ALICE GLANCE Membership** UX (*CHEP 2023*): fixed sidebar navigation, breadcrumb trail, responsive layout, clean search-first tables, and zero direct database coupling.

---

## 1. Core Frontend Rules

1. **Zero Backend/DB Imports:** `frontend/` imports **only** `membership_api` (from `api/`) to talk to `backend/` over HTTP/JSON.
2. **Typed Data Flow:** Every HTTP payload consumed by Dash callbacks is parsed via Pydantic v2 models from `membership_api` before rendering components.
3. **UI Component Kit:**
   - **Plotly Dash** (`dash>=2.17`, native `use_pages=True` multi-page routing).
   - **Dash Bootstrap Components (`dash-bootstrap-components`)** for responsive grid, fixed sidebar, navbar, breadcrumbs, cards, modals, badges, and alerts.
   - **Dash AG Grid (`dash-ag-grid`)** for fast, filterable, sortable, exportable tables (Members, Caloba Accounts, VPN Credentials, Publications, Audit Logs).
   - **Plotly Express / Graph Objects** for interactive lab analytics on the Dashboard (members by role/group, publications per year/type, expiring enrollments).
4. **State & Session Management:**
   - `dcc.Store(id="auth-store", storage_type="session")` holds the authenticated session metadata (`username`, `role`, `display_name`, JWT access token — or HttpOnly cookie proxy when behind Nginx).
   - Never persist raw credentials in `localStorage`.
   - Every page checks `auth-store` and hides/disables actions not permitted by the user's RBAC role (`ADMIN`, `PROFESSOR`, `MEMBER`), while `backend/` remains the authoritative enforcement point.

---

## 2. Directory Layout (`frontend/`)

```text
frontend/
├── README.md
├── Dockerfile                 # python:3.12-slim + gunicorn
├── pyproject.toml
├── app/
│   ├── main.py                # Dash(use_pages=True), layout shell (Sidebar + Navbar + Breadcrumbs)
│   ├── config.py              # MEMBERSHIP_API_URL, UI title, environment badge (DEV/PROD)
│   ├── auth_client.py         # Helper instantiating MembershipClient with current session JWT
│   ├── components/
│   │   ├── sidebar.py         # Fixed left navigation (GLANCE style, role-aware links)
│   │   ├── breadcrumbs.py     # Dynamic Home > Section > Detail breadcrumb bar
│   │   ├── status_badge.py    # Consistent color badges (ACTIVE/VALID/PENDING/REVOKED/PUBLISHED)
│   │   └── error_banner.py    # Friendly API error alerts (401, 403, 409, 422)
│   └── pages/
│       ├── login.py           # /login
│       ├── home.py            # / (Dashboard: KPIs, charts, quick global search, expiring contracts)
│       ├── members.py         # /members (AG Grid directory + filters + Create Member modal)
│       ├── member_detail.py   # /members/<username> (Profile, Enrollments timeline, Caloba, VPN, Pubs)
│       ├── preg.py            # /pre-registrations (Submit PREG + Approval/Rejection queue)
│       ├── caloba.py          # /accounts/caloba (Caloba LDAP/Kerberos/SLURM table + Provision/Lock/Reset)
│       ├── vpn.py             # /accounts/vpn (OpenVPN certs + Issue/Recreate/Revoke + one-time download)
│       ├── publications.py    # /publications (Papers & Theses AG Grid + Create/Edit + BibTeX/CSV export)
│       └── audit.py           # /audit (Admin-only filterable audit trail + JSON diff viewer)
└── tests/
    └── test_frontend_smoke.py
```

---

## 3. Page-by-Page Functional Map

| Route | Visible To | Core Features |
| :--- | :--- | :--- |
| `/login` | Public | Login form (`POST /api/v1/auth/login`), environment badge (`DEV`/`PROD`), error display. |
| `/` | All Authenticated | **LPS Overview Dashboard:** KPI cards (Active Members, Active Caloba Accounts, Valid VPNs, Pending PREGs, Publications this year); Plotly charts (Members by Role & Group, Publications/Theses by Year); Global Quick Search bar (GLANCE-inspired); "Expiring Enrollments (next 60 days)" alert table. |
| `/members` | All Authenticated | Searchable AG Grid with filters (`role_type`, `research_group`, `institute`, `active`, `has_caloba`, `has_vpn`), CSV export, `+ New Member` modal (`ADMIN`). |
| `/members/<username>` | Owner, Advisor, `ADMIN` | **Tabbed GLANCE Member Detail View:** (1) Personal & Academic Profile (ORCID/Lattes/GitHub); (2) **Enrollments Timeline** (add/extend/end); (3) **Caloba Account** (status, UID, POSIX groups, Lock/Unlock/Reset actions); (4) **VPN Credential** (cert status, expiry, Issue/Recreate/Revoke); (5) **Publications & Theses** authored/advised + 1-click BibTeX export. |
| `/pre-registrations` | `PROFESSOR`, `ADMIN` | Tab 1: Pending Approval Queue with 1-click **Approve & Provision** / **Reject (with reason)** modals. Tab 2: New Pre-Registration (`PREG`) intake form. |
| `/accounts/caloba` | `ADMIN` (read-only supervisees for `PROFESSOR`) | Caloba accounts inventory, `Provision Account`, `Lock/Unlock`, `Reset Password`, and **Run Drift Reconciliation** button displaying `ORPHAN_IN_LDAP` / `STATUS_MISMATCH` badges. |
| `/accounts/vpn` | `ADMIN` (read-only supervisees for `PROFESSOR`) | OpenVPN certificate inventory synced from `vpn-server`, `Issue VPN`, `Recreate VPN` (shows one-time random password + `.ovpn` download button in modal), `Revoke VPN`. |
| `/publications` | All Authenticated (public catalog view optional) | Filterable AG Grid for Articles, Conference Papers, and Theses (`TCC`, `MSc`, `PhD`); dynamic form adapting fields by `work_type` (journal vs conference vs thesis defense/committee); ordered author picker (internal members + external co-authors); **Export BibTeX (.bib)** and **Export CSV** buttons. |
| `/audit` | `ADMIN` | Filterable immutable audit log (`entity_type`, `actor`, `source`, `action`, date range) with expandable `before_json` / `after_json` diff view. |

---

## 4. UX & Security Details for Ephemeral Credentials

When an `ADMIN` issues or recreates a **VPN** or **Caloba** password in the Dash UI:
- The modal displays the generated password and `.ovpn` download button **once in memory** (cleared when the modal closes or page navigates).
- An option **"Send directly to member via email (`cluster@lps.ufrj.br`)"** is checked by default so admins rarely need to copy credentials manually.
