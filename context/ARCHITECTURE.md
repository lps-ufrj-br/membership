# Arquitetura do Sistema (`ARCHITECTURE.md`)

O **LPS Membership** segue **Arquitetura Hexagonal (Ports & Adapters)** + **Domain-Driven Design (DDD)** organizados como um **Monólito Modular por Serviço/Domínio** (`membership`, `projects`, `billing`, `hpc`, `publications`, `audit`), com **separação estrita entre Backend e Frontend** — inspirado diretamente na arquitetura padronizada do **CERN GLANCE** (*CHEP 2023 — ALICE, ATLAS e LHCb*).

---

## 1. Por que Segregar em Pastas por Serviço (Monólito Modular)?

Em vez de espalhar um mesmo domínio em camadas globais distantes (`routers/`, `services/`, `models/` misturando tudo), **cada serviço de negócio vive em sua própria pasta isolada**:

- **`membership/`** — pessoas, **títulos (acadêmicos e customizáveis)**, institutos, grupos, agências, vínculos e pré-registros (`PREG`).
- **`projects/`** — projetos de P&D, equipes N:N (múltiplos projetos por aluno/professor), **reformulações/aditivos**, modalidades de bolsa, **bolsas com cotas fixas** e histórico de atribuição/substituição de bolsistas.
- **`billing/`** — **livro-razão incremental mensal** de cotas e pagamentos, reajustes não-retroativos, estornos, resumo financeiro (previsto × empenhado × executado × saldo) e relatórios de prestação de contas.
- **`hpc/`** — contas do cluster HPC (Caloba: LDAP/Kerberos/SLURM), credenciais OpenVPN (`openvpn_api`), jobs e reconciliação de drift.
- **`publications/`** — artigos, conferências, teses/dissertações/TCCs, autoria ordenada, vínculo com projetos e exportação BibTeX/CSV.
- **`audit/`** — usuários de autenticação, API Keys e trilha imutável de auditoria.

**Vantagens práticas para o LPS:**
1. **Alta coesão e manutenção simples:** tudo sobre HPC (entidades, regras, casos de uso, adaptadores LDAP/VPN, rotas e schemas) está dentro de `backend/app/modules/hpc/`.
2. **Transações ACID e deploy simples:** um único banco PostgreSQL 16 e um `docker-compose.yaml` enxuto (sem complexidade prematura de rede/mensageria entre microserviços).
3. **Pronto para escalar:** se no futuro `hpc/` ou `publications/` precisar rodar em container próprio, suas fronteiras (Ports + Domain Events) já estão isoladas para extração direta.

---

## 2. Topologia Geral do Sistema

```mermaid
flowchart LR
    subgraph Clientes["Clientes (Zero Acesso Direto ao Banco)"]
        DASH["frontend/ — Plotly Dash\n(Portal Web estilo GLANCE)"]
        CLI["api/ — CLI lps-member\n(Typer + Rich)"]
        EXT["Ferramentas Externas LPS\n(datacenter / play, scripts, CI)"]
    end

    SDK["api/membership_api\n(SDK Tipado httpx + Pydantic v2)"]

    DASH --> SDK
    CLI --> SDK
    EXT --> SDK

    subgraph Backend["backend/ — FastAPI (Monólito Modular + Hexagonal)"]
        CORE["core/\n(Auth JWT/API-Key, RBAC, DB UoW, Event Bus)"]
        MOD_M["modules/membership/\n(Pessoas, Títulos, Vínculos, PREG)"]
        MOD_PR["modules/projects/\n(Projetos, Equipes N:N, Cotas de Bolsas, Reformulações)"]
        MOD_B["modules/billing/\n(Ledger Mensal, Saldo/Burn-Rate, Prestação de Contas)"]
        MOD_H["modules/hpc/\n(Contas HPC Caloba, VPN, Sync)"]
        MOD_P["modules/publications/\n(Artigos, Conferências, Teses)"]
        MOD_A["modules/audit/\n(Auditoria, Auth Users, API Keys)"]

        CORE --- MOD_M
        CORE --- MOD_PR
        CORE --- MOD_B
        CORE --- MOD_H
        CORE --- MOD_P
        CORE --- MOD_A
    end

    SDK -->|"HTTP/JSON (REST /api/v1)"| CORE

    subgraph Infra["Persistência e Infraestrutura LPS"]
        PG[("PostgreSQL 16\n(SSOT)")]
        AUTH["auth-server (146.164.147.3)\nauthenticator/server/ (auth_api REST)\n├─ OpenLDAP (ldapi:///)\n└─ MIT Kerberos (kadmin.local)"]
        VPN["vpn-server (146.164.147.6)\nopenvpn/server/ (openvpn_api REST)\n└─ EasyRSA / OpenVPN"]
        SMTP["SMTP Relay\n(cluster@lps.ufrj.br)"]
    end

    MOD_M --> PG
    MOD_PR --> PG
    MOD_B --> PG
    MOD_H --> PG
    MOD_P --> PG
    MOD_A --> PG
    MOD_H --> AUTH
    MOD_H --> VPN
    CORE --> SMTP
```

---

## 3. Estrutura de Diretórios do Repositório

```text
membership/
├── README.md
├── Makefile
├── config.env.example
├── docker-compose.yaml                 # postgres + backend (FastAPI) + frontend (Dash)
├── context/                            # Constituição, SPECS, Arquitetura, DB, CLI, Frontend, UI, Testes
├── docs/references/                    # 6 PDFs oficiais do CERN GLANCE
│
├── backend/                            # FastAPI + Pydantic v2 + SQLAlchemy 2.0 + Alembic
│   ├── Dockerfile
│   ├── pyproject.toml
│   ├── alembic/                        # Migrações versionadas do PostgreSQL
│   ├── app/
│   │   ├── main.py                     # App factory FastAPI, registro de routers e event subscribers
│   │   ├── core/                       # Infra compartilhada mínima
│   │   │   ├── config.py               # pydantic-settings (fail-closed)
│   │   │   ├── db.py                   # Engine SQLAlchemy 2.0, Base ORM, Unit of Work
│   │   │   ├── errors.py               # Hierarquia DomainError -> HTTP exception handlers
│   │   │   ├── events.py               # Base DomainEvent + EventBus em memória
│   │   │   ├── security.py             # Argon2id, JWT, API Keys SHA-256, guards RBAC
│   │   │   └── value_objects.py        # Username (first.lastname), Email, ORCID, DOI
│   │   └── modules/                    # === SERVIÇOS SEGREGADOS POR DOMÍNIO ===
│   │       ├── membership/
│   │       │   ├── domain/             # entities.py (Member, Title, Enrollment, Preg), events.py, ports.py
│   │       │   ├── application/        # use_cases.py (member, titles, enrollment, preg, catalogs)
│   │       │   ├── infrastructure/     # orm.py, repository.py
│   │       │   ├── schemas.py          # Pydantic v2 request/response
│   │       │   └── router.py           # /api/v1/members, /titles, /enrollments, /pre-registrations, /catalogs
│   │       ├── projects/
│   │       │   ├── domain/             # entities.py (Project, ProjectMember, Amendment, Grant, Assignment), events.py, ports.py
│   │       │   ├── application/        # use_cases.py (project CRUD, amend_project, assign/substitute_scholarship)
│   │       │   ├── infrastructure/     # orm.py, repository.py
│   │       │   ├── schemas.py
│   │       │   └── router.py           # /api/v1/projects, /amendments, /scholarship-types, /scholarships
│   │       ├── billing/
│   │       │   ├── domain/             # entities.py (PaymentEntry, ProjectBalance, QuotaSummary), ports.py
│   │       │   ├── application/        # use_cases.py (generate_payroll, mark_paid, reverse_payment, export_accounting)
│   │       │   ├── infrastructure/     # orm.py, repository.py
│   │       │   ├── schemas.py
│   │       │   └── router.py           # /api/v1/billing/payments, /billing/projects/{id}/summary, /billing/reports
│   │       ├── hpc/
│   │       │   ├── domain/             # entities.py, events.py, ports.py (HPCProviderPort, VPNProviderPort)
│   │       │   ├── application/        # use_cases.py, event_handlers.py, reconcile.py
│   │       │   ├── infrastructure/     # orm.py, repository.py, adapters/ (auth_rest, vpn_rest, smtp, mocks)
│   │       │   ├── schemas.py
│   │       │   └── router.py           # /api/v1/hpc/accounts, /api/v1/hpc/vpn, /api/v1/hpc/reconcile
│   │       ├── publications/
│   │       │   ├── domain/             # entities.py, venue.py (discriminated union), bibtex.py, ports.py
│   │       │   ├── application/        # use_cases.py (CRUD, autoria, export BibTeX/CSV)
│   │       │   ├── infrastructure/     # orm.py, repository.py
│   │       │   ├── schemas.py
│   │       │   └── router.py           # /api/v1/publications, /api/v1/public/publications
│   │       └── audit/
│   │           ├── domain/             # entities.py, ports.py
│   │           ├── application/        # use_cases.py (record_audit, auth, api_keys)
│   │           ├── infrastructure/     # orm.py, repository.py
│   │           ├── schemas.py
│   │           └── router.py           # /api/v1/auth/*, /api/v1/audit-logs
│   └── tests/
│
├── api/                                # SDK Python (`membership_api`) + CLI Typer (`lps-member`)
│   ├── README.md
│   ├── pyproject.toml
│   ├── membership_api/
│   │   ├── __init__.py
│   │   ├── client.py                   # Cliente HTTP tipado (httpx)
│   │   ├── models.py                   # Modelos Pydantic v2
│   │   └── cli/                        # Subcomandos espelhando os módulos
│   │       ├── __init__.py             # Root Typer app (`lps-member`)
│   │       ├── membership.py           # member, title, enrollment, preg
│   │       ├── projects.py             # project, scholarship
│   │       ├── billing.py              # billing (payroll, summary, report)
│   │       ├── hpc.py                  # hpc, vpn, sync
│   │       ├── publications.py         # pub
│   │       └── audit.py                # auth, audit
│   └── tests/
│
└── frontend/                           # Plotly Dash (Multi-página estilo GLANCE)
    ├── README.md
    ├── Dockerfile
    ├── pyproject.toml
    ├── app/
    │   ├── main.py                     # Shell (Navbar + Sidebar + Breadcrumbs)
    │   ├── components/                 # Componentes reutilizáveis
    │   └── pages/                      # Espelhando os módulos
    │       ├── login.py
    │       ├── dashboard.py
    │       ├── membership/             # members.py, member_detail.py, preg.py, titles.py
    │       ├── projects/               # projects.py, project_detail.py, scholarships.py
    │       ├── billing/                # overview.py, payroll.py
    │       ├── hpc/                    # accounts.py, vpn.py
    │       ├── publications/           # catalog.py
    │       └── audit/                  # logs.py
    └── tests/
```

---

## 4. Eventos de Domínio e Comunicação Entre Módulos

Seguindo *Enhancing data consistency in ATLAS and CERN HR databases (2024)*, a coordenação entre `membership` e `hpc` ocorre via **Eventos de Domínio** disparados após o commit da transação principal:

### 4.1 Aprovação de `PREG` → Criação de Membro + Provisionamento HPC e VPN
```mermaid
sequenceDiagram
    actor Prof as Professor / Admin
    participant M as modules/membership
    participant DB as PostgreSQL 16
    participant H as modules/hpc
    participant Auth as auth-server (Caloba)
    participant VPN as vpn-server (openvpn_api)
    participant Mail as SMTP (cluster@lps.ufrj.br)

    Prof->>M: POST /api/v1/pre-registrations/{id}/approve
    M->>DB: Tx: Cria Member + Enrollment + AuditLog
    DB-->>M: Commit OK
    M-->>H: Publica evento PregApproved(member_id, needs_hpc, needs_vpn)
    opt needs_hpc = true
        H->>Auth: HPCProviderPort.create_account(username, groups)
        Auth-->>H: uidNumber + senha temporária
        H->>DB: Atualiza hpc_accounts (ACTIVE) + provisioning_job (SUCCEEDED)
    end
    opt needs_vpn = true
        H->>VPN: VPNProviderPort.create_client(username)
        VPN-->>H: ovpn_content + senha aleatória
        H->>DB: Atualiza vpn_credentials (VALID) + provisioning_job (SUCCEEDED)
    end
    H->>Mail: E-mail de boas-vindas (credenciais HPC + anexo .ovpn)
    M-->>Prof: 200 OK (membro + resumo de provisionamento; zero segredos no DB)
```

### 4.2 Alteração/Encerramento de `end_date` de Vínculo
1. `PROFESSOR` ou `ADMIN` altera `enrollment.end_date` ou marca o vínculo como `ENDED`.
2. `modules/membership` emite `EnrollmentEndDateChanged` / `EnrollmentEnded`.
3. Subscriber em `modules/hpc` recalcula a data máxima entre vínculos `ACTIVE` do membro:
   - Se houver outro vínculo ativo → atualiza `hpc_accounts.expires_at`.
   - Se não houver vínculo ativo → sinaliza revisão/expiração e notifica `ADMIN` via SMTP (e no offboarding explícito bloqueia HPC + revoga VPN).

### 4.3 Substituição de Bolsista e Reformulação de Projeto (`projects` → `billing`)
1. **Substituição de aluno:** encerrar a atribuição do Aluno A (`ScholarshipAssignmentEnded`) cancela apenas parcelas `PLANNED` futuras daquele aluno, congelando todas as `PAID` já consumidas e liberando automaticamente `remaining_quotas` na mesma `scholarship_grant` para o Aluno B.
2. **Reformulação de projeto (`ProjectAmended`):** ajusta `total_quotas` (registrado em `scholarship_quota_adjustments`), cria novas bolsas ou atualiza `current_quota_value` com `effective_month`, disparando recálculo das parcelas `PLANNED` futuras em `modules/billing` sem nunca tocar em competências `PAID`.

---

## 5. Contratos REST v1 (`/api/v1/*`)

Todas as rotas retornam envelope padrão de erro (`{"error_code": "...", "detail": "...", "request_id": "..."}`) e paginação (`{"total": N, "limit": 50, "offset": 0, "items": [...]}`).

| Módulo | Rotas Principais |
| :--- | :--- |
| **Core** | `GET /health`, `GET /ready` |
| **`audit` / Auth** | `POST /api/v1/auth/login`, `GET /api/v1/auth/me`, `GET/POST/DELETE /api/v1/auth/api-keys`, `GET /api/v1/audit-logs` |
| **`membership`** | `GET/POST/PATCH /api/v1/institutes`, `/research-groups`, `/funding-agencies`, **`/titles`**<br>`GET/POST /api/v1/members`, `GET/PATCH /api/v1/members/{id}`, **`GET/POST/DELETE /api/v1/members/{id}/titles`**<br>`GET/POST /api/v1/members/{id}/enrollments`, `PATCH /api/v1/enrollments/{id}`<br>`GET/POST /api/v1/pre-registrations`, `POST /api/v1/pre-registrations/{id}/{approve\|reject}` |
| **`projects`** | `GET/POST/PATCH /api/v1/projects`, `GET/POST/PATCH/DELETE /api/v1/projects/{id}/members`<br>`GET/POST /api/v1/projects/{id}/amendments` *(reformulações/aditivos)*<br>`GET/POST/PATCH /api/v1/scholarship-types`<br>`GET/POST/PATCH /api/v1/scholarships/grants`, `GET/POST/PATCH /api/v1/scholarships/assignments`, `POST /api/v1/scholarships/assignments/{id}/substitute` |
| **`billing`** | `GET/POST /api/v1/billing/payments`, `POST /api/v1/billing/payroll/generate`, `POST /api/v1/billing/payments/{id}/{approve\|mark-paid\|reverse}`<br>`GET /api/v1/billing/projects/{id}/summary`, `GET /api/v1/billing/reports/accounting.{csv\|json}` |
| **`hpc`** | `GET /api/v1/hpc/accounts`, `POST /api/v1/members/{id}/hpc`, `PATCH /api/v1/hpc/accounts/{id}`, `POST /api/v1/hpc/accounts/{id}/{lock\|unlock\|reset-password\|revoke}`<br>`GET /api/v1/hpc/vpn`, `POST /api/v1/members/{id}/vpn`, `POST /api/v1/hpc/vpn/{id}/recreate`, `DELETE /api/v1/hpc/vpn/{id}`<br>`POST /api/v1/hpc/reconcile`, `GET /api/v1/hpc/jobs` |
| **`publications`** | `GET/POST /api/v1/publications`, `GET/PATCH/DELETE /api/v1/publications/{id}`, `PUT /api/v1/publications/{id}/authors`, `GET /api/v1/publications/export/{bibtex\|csv}`<br>`GET /api/v1/public/publications`, `GET /api/v1/public/research-groups` |

---

## 6. Estratégia de Adaptadores Externos (Ports & Adapters)

A integração com os serviços críticos de identidade e rede do LPS segue arquitetura simétrica via **REST APIs locais com lock exclusivo + `X-API-Key`** (evitando expor `kadmind` / keytabs de admin Kerberos ou credenciais privilegiadas de LDAP na rede):

| Porta (`modules/hpc/domain/ports.py`) | Adaptador de Produção (`PROVIDERS_MODE=live`) | Adaptador Demo / Testes (`PROVIDERS_MODE=mock`) |
| :--- | :--- | :--- |
| `HPCProviderPort` | **`AuthRestAdapter`** consumindo `auth_api` (REST FastAPI no repositório `authenticator` rodando na `auth-server`, encapsulando OpenLDAP `ldapi:///` + MIT Kerberos `kadmin.local` atomicamente). *(Opcionalmente `ldap3` apenas para fallback de leitura/login.)* | `MockHPCProvider` (alocação de UIDs + drift simulado — ver [`MOCK_DATA.md`](MOCK_DATA.md)) |
| `VPNProviderPort` | **`OpenVPNRestAdapter`** consumindo `openvpn_api.OpenVPNClient` contra `vpn-server` (`146.164.147.6:8080`) | `MockVPNProvider` (gera senha aleatória + `.ovpn` sintético) |
| `MailerPort` | **`SMTPMailerAdapter`** (`cluster@lps.ufrj.br`) | `MockMailerProvider` (caixa de saída em memória `/api/v1/dev/outbox`) |

---

## 7. Topologia de Deploy (Docker Compose)

1. **`postgres`** (`postgres:16-alpine`): volume persistente + healthcheck `pg_isready`.
2. **`backend`** (`backend/Dockerfile`, `python:3.12-slim`): executa migrações Alembic + `uvicorn app.main:app` na porta `8000`.
3. **`frontend`** (`frontend/Dockerfile`, `python:3.12-slim`): executa Dash via Gunicorn na porta `8050`, falando com `http://backend:8000` pela rede interna Docker e exposto atrás de Nginx Proxy Manager (HTTPS).
