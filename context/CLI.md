# Python SDK (`membership_api`) & CLI Specification (`CLI.md`)

Following the same clean pattern established in `openvpn/api/`, the `api/` directory packages both:
1. A typed **Python SDK** (`membership_api`) built with **`httpx` + `Pydantic v2` + `typing`**, consumed by the **Plotly Dash frontend**, external scripts, and `datacenter`.
2. A **Typer + Rich CLI** (`lps-member`) for terminal administration and automation.

---

## 1. Package Layout (`api/`)

```text
api/
├── README.md
├── pyproject.toml              # Package `membership-api`, console script `lps-member`
├── membership_api/
│   ├── __init__.py             # Exports MembershipClient, MembershipAPIError, models
│   ├── client.py               # Typed httpx client (sync) with JWT & X-API-Key support
│   ├── models.py               # Pydantic v2 DTOs mirroring /api/v1 OpenAPI contracts
│   └── cli/
│       ├── __init__.py         # Root Typer app (`lps-member`)
│       ├── auth.py             # login, whoami, api-key commands
│       ├── member.py           # member & enrollment commands
│       ├── preg.py             # pre-registration submit/approve/reject commands
│       ├── accounts.py         # caloba & vpn & reconcile commands
│       ├── pub.py              # publication & thesis & BibTeX export commands
│       └── audit.py            # audit log inspection commands
└── tests/
    └── test_cli_and_sdk.py
```

---

## 2. Configuration & Authentication Precedence

Configuration resolves in the following priority order (highest first):
1. Explicit CLI flags (`--url`, `--api-key`, `--token`, `--insecure`).
2. Environment variables:
   - `MEMBERSHIP_API_URL` (default: `http://127.0.0.1:8000`)
   - `MEMBERSHIP_API_KEY` (sent as `X-API-Key`)
   - `MEMBERSHIP_TOKEN` (sent as `Authorization: Bearer <jwt>`)
3. Local config file: `~/.config/lps-membership/config.env` or `/etc/lps-membership/.env` (`chmod 0600`).

---

## 3. Command Tree (`lps-member`)

All `list` and `show` commands MUST support `--json`, `--csv` (where tabular), and `-o / --output <path>`.

### 3.1 Health & Auth
```bash
lps-member health
lps-member auth login --username admin
lps-member auth whoami
lps-member auth api-key list
lps-member auth api-key create --name "datacenter-play" --scopes read,provision
lps-member auth api-key revoke <key_id>
```

### 3.2 Members & Enrollments (`membership`)
```bash
# Members
lps-member member list [--active/--inactive] [--group atlas] [--role PHD_STUDENT] [--search "silva"] [--json|--csv] [-o out.csv]
lps-member member show <username_or_id>
lps-member member create --username maria.silva --first-name Maria --last-name Silva --email maria.silva@lps.ufrj.br [--orcid ...]
lps-member member update <username_or_id> [--email-secondary ...] [--orcid ...] [--lattes ...]

# Enrollments (historical affiliations)
lps-member enrollment list <username_or_id>
lps-member enrollment add <username_or_id> --institute UFRJ-COPPE --group atlas --role PHD_STUDENT --advisor jose.seixas --funding CNPq --start 2026-03-01 --end 2030-03-01
lps-member enrollment extend <enrollment_id> --end 2031-03-01
lps-member enrollment end <enrollment_id> [--date 2026-12-31]
```

### 3.3 Pre-Registrations (`preg`)
```bash
lps-member preg list [--status PENDING]
lps-member preg show <preg_id>
lps-member preg submit --file incoming_student.json
lps-member preg approve <preg_id> [--provision-caloba] [--provision-vpn]
lps-member preg reject <preg_id> --reason "Missing advisor confirmation"
```

### 3.4 Caloba & VPN Accounts (`accounts`)
```bash
# Caloba Cluster (auth-server)
lps-member caloba list [--status ACTIVE] [--group atlas]
lps-member caloba provision <username> [--groups lps,atlas] [--slurm-account lps] [--send-email]
lps-member caloba lock <username> --reason "Enrollment expired"
lps-member caloba unlock <username>
lps-member caloba reset-password <username> [--send-email]
lps-member caloba revoke <username> --force

# OpenVPN (vpn-server via openvpn_api)
lps-member vpn list [--status VALID]
lps-member vpn issue <username> [-o ./maria.silva.ovpn] [--send-email]
lps-member vpn recreate <username> [-o ./maria.silva.ovpn] [--send-email]
lps-member vpn revoke <username> --reason "Offboarding"

# Drift detection & audit
lps-member sync reconcile [--dry-run] [--json]
lps-member sync jobs [--limit 20]
```

### 3.5 Publications & Theses (`pub`)
```bash
lps-member pub list [--author maria.silva] [--advisor jose.seixas] [--type THESIS_PHD] [--year 2026] [--group atlas] [--status PUBLISHED]
lps-member pub show <pub_id>
lps-member pub create --type JOURNAL_ARTICLE --title "..." --year 2026 --doi "10.1051/..." --authors "maria.silva:FIRST_AUTHOR,jose.seixas:CO_AUTHOR"
lps-member pub create-thesis --degree PHD --title "..." --student maria.silva --advisor jose.seixas --program "PEE/COPPE" --defense-date 2026-11-20
lps-member pub update <pub_id> --status PUBLISHED
lps-member pub export --format bibtex [--author maria.silva] [--year-from 2024] -o refs.bib
lps-member pub export --format csv [--group atlas] -o publications.csv
```

### 3.6 Audit Logs
```bash
lps-member audit list [--entity member] [--actor admin] [--since 2026-12-01] [--limit 50] [--json]
```

---

## 4. Python SDK Usage Example

```python
from membership_api import MembershipClient

with MembershipClient.from_env() as client:
    members = client.list_members(group="atlas", active=True)
    for m in members.items:
        print(m.preferred_username, m.display_name)

    bib = client.export_publications_bibtex(author="maria.silva")
    print(bib)
```

---

## 5. Standard Exit Codes

| Exit Code | Meaning |
| :--- | :--- |
| `0` | Success |
| `1` | Generic / unexpected client error or API `5xx` |
| `2` | Validation error (`422` or invalid CLI arguments) |
| `3` | Authentication / permission error (`401` / `403`) |
| `4` | Resource not found (`404`) or conflict (`409`) |
