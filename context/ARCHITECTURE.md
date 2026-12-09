# Arquitetura do Sistema (`ARCHITECTURE.md`)

O **LPS Membership** segue **Arquitetura Hexagonal (Ports & Adapters)** + **Domain-Driven Design (DDD)** organizados como um **Monólito Modular por Serviço/Domínio** (`membership`, `projects`, `billing`, `hpc`, `publications`, `communications`, `admin`), com **separação estrita entre Backend e Frontend** — inspirado diretamente na arquitetura padronizada do **CERN GLANCE** (*CHEP 2023 — ALICE, ATLAS e LHCb*).

---

## 1. Por que Segregar em Pastas por Serviço (Monólito Modular)?

Em vez de espalhar um mesmo domínio em camadas globais distantes (`routers/`, `services/`, `models/` misturando tudo), **cada serviço de negócio vive em sua própria pasta isolada** (com sua própria SPEC em [`specs/`](specs/)):

- **`membership/`** ([`SPEC_MEMBERSHIP.md`](specs/SPEC_MEMBERSHIP.md)) — pessoas, **títulos (acadêmicos e customizáveis)**, institutos, grupos, agências, vínculos e pré-registros (`PREG`).
- **`projects/`** ([`SPEC_PROJECTS.md`](specs/SPEC_PROJECTS.md)) — projetos **multi-fonte** (contas COPPETEC), parcelas anuais, rubricas orçamentárias, equipes N:N, **vagas RH (Bolsas + CLT)** e **reformulações** (`Split`, `Convert`, `Sobra`, `Complementação`).
- **`billing/`** ([`SPEC_BILLING.md`](specs/SPEC_BILLING.md)) — **livro-razão incremental mensal** (`hr_payments` + `budget_expenses`), reajustes não-retroativos, estornos, saldo (`Contratado × Consumido × Empenhado × Resto`) e prestação de contas.
- **`hpc/`** ([`SPEC_CLUSTER.md`](specs/SPEC_CLUSTER.md) + [`SPEC_VPN.md`](specs/SPEC_VPN.md)) — contas do cluster HPC (Caloba: LDAP/Kerberos/SLURM via `auth_api`), credenciais OpenVPN (`openvpn_api`), jobs e reconciliação de drift.
- **`publications/`** ([`SPEC_PUBLICATIONS.md`](specs/SPEC_PUBLICATIONS.md)) — artigos, conferências, teses/dissertações/TCCs, autoria ordenada, vínculo com projetos e exportação BibTeX/CSV.
- **`communications/`** ([`SPEC_COMMUNICATIONS.md`](specs/SPEC_COMMUNICATIONS.md)) — disparo de e-mails institucionais via **`cluster@lps.ufrj.br` (Google SMTP)** com seletor de público (todos, grupos, projetos, categorias/títulos, indivíduos), preview e histórico `email_dispatches`.
- **`admin/`** ([`SPEC_ADMIN.md`](specs/SPEC_ADMIN.md)) — configuração cifrada (Fernet) e teste de conexão dos endpoints (**LDAP**, **Kerberos/`auth_api`**, **OpenVPN**, **Google E-mail**), usuários do portal, API Keys e auditoria imutável (`audit_logs`).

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
        MOD_H["modules/hpc/\n(Cluster Caloba + OpenVPN + Drift)"]
        MOD_P["modules/publications/\n(Artigos, Conferências, Teses)"]
        MOD_C["modules/communications/\n(Envio de E-mails + Público-Alvo)"]
        MOD_A["modules/admin/\n(Endpoints, Auth, API Keys, Auditoria)"]

        CORE --- MOD_M
        CORE --- MOD_PR
        CORE --- MOD_B
        CORE --- MOD_H
        CORE --- MOD_P
        CORE --- MOD_C
        CORE --- MOD_A
    end

    SDK -->|"HTTP/JSON (REST /api/v1)"| CORE

    subgraph Infra["Persistência e Infraestrutura LPS (Configurável na Aba Admin)"]
        PG[("PostgreSQL 16\n(SSOT + integration_configs cifradas)")]
        AUTH["auth-server (146.164.147.3)\n├─ OpenLDAP (ldap3 / ldapi)\n└─ MIT Kerberos (auth_api REST)"]
        VPN["vpn-server (146.164.147.6)\nopenvpn/server/ (openvpn_api REST)"]
        SMTP["Google Workspace SMTP\n(cluster@lps.ufrj.br)"]
    end

    MOD_M --> PG
    MOD_PR --> PG
    MOD_B --> PG
    MOD_H --> PG
    MOD_P --> PG
    MOD_C --> PG
    MOD_A --> PG
    MOD_H --> AUTH
    MOD_H --> VPN
    MOD_C --> SMTP
    MOD_A -.testa conexão.-> AUTH
    MOD_A -.testa conexão.-> VPN
    MOD_A -.testa conexão.-> SMTP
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
│   │       ├── communications/
│   │       │   ├── domain/             # entities.py (EmailDispatch, AudienceFilter), ports.py (MailerPort)
│   │       │   ├── application/        # audience_resolver.py, send_email.py, templates.py
│   │       │   ├── infrastructure/     # orm.py, repository.py, google_smtp.py, mock_mailer.py
│   │       │   ├── schemas.py
│   │       │   └── router.py           # /api/v1/communications/preview-recipients, /send, /dispatches
│   │       └── admin/
│   │           ├── domain/             # entities.py (IntegrationConfig, AuditEntry, AuthUser, ApiKey)
│   │           ├── application/        # integrations.py (save + test), users_auth.py, api_keys.py, audit.py
│   │           ├── infrastructure/     # orm.py, repository.py, crypto.py (Fernet)
│   │           ├── schemas.py
│   │           └── router.py           # /api/v1/auth/*, /api/v1/admin/integrations/*, /api/v1/audit-logs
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
│   │       ├── projects.py             # project, position, scholarship
│   │       ├── billing.py              # billing (payroll, expenses, summary, report)
│   │       ├── hpc.py                  # cluster, vpn, sync
│   │       ├── publications.py         # pub
│   │       ├── communications.py       # mail (preview, send, history)
│   │       └── admin.py                # auth, integration, audit
│   └── tests/
│
└── frontend/                           # Plotly Dash (Multi-página estilo GLANCE)
    ├── README.md
    ├── Dockerfile
    ├── pyproject.toml
    ├── app/
    │   ├── main.py                     # Shell (Navbar + Sidebar + Breadcrumbs + Modal Enviar E-mail)
    │   ├── components/                 # Componentes reutilizáveis (incl. email_composer_modal.py)
    │   └── pages/                      # Espelhando os módulos
    │       ├── login.py
    │       ├── dashboard.py
    │       ├── membership/             # members.py, member_detail.py, preg.py, titles.py
    │       ├── projects/               # projects.py, project_detail.py, positions.py
    │       ├── billing/                # overview.py, payroll.py
    │       ├── hpc/                    # cluster.py, vpn.py
    │       ├── publications/           # catalog.py
    │       ├── communications/         # email_center.py
    │       └── admin/                  # integrations.py, users.py, audit.py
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
| **`admin` / Auth** | `POST /api/v1/auth/login`, `GET /api/v1/auth/me`, `GET/POST/DELETE /api/v1/auth/api-keys`<br>`GET/PUT /api/v1/admin/integrations/{ldap\|kerberos_api\|openvpn_api\|smtp_google}`, `POST /api/v1/admin/integrations/{provider}/test`<br>`GET/POST/PATCH /api/v1/admin/users`, `GET /api/v1/audit-logs` |
| **`communications`** | `POST /api/v1/communications/preview-recipients`, `POST /api/v1/communications/send`, `GET /api/v1/communications/dispatches` |
| **`membership`** | `GET/POST/PATCH /api/v1/institutes`, `/research-groups`, `/funding-agencies`, `/titles`<br>`GET/POST /api/v1/members`, `GET/PATCH /api/v1/members/{id}`, `GET/POST/DELETE /api/v1/members/{id}/titles`<br>`GET/POST /api/v1/members/{id}/enrollments`, `PATCH /api/v1/enrollments/{id}`<br>`GET/POST /api/v1/pre-registrations`, `POST /api/v1/pre-registrations/{id}/{approve\|reject}` |
| **`projects`** | `GET/POST/PATCH /api/v1/projects`, `/projects/{id}/funding-sources`, `/projects/{id}/installments`, `/projects/{id}/budget-items`, `/projects/{id}/members`<br>`GET/POST /api/v1/projects/{id}/amendments` *(reformulações: adjust, convert, split, remainder)*<br>`GET/POST/PATCH /api/v1/scholarship-types`, `/clt-benefit-plans`<br>`GET/POST/PATCH /api/v1/projects/positions`, `/projects/assignments`, `POST /api/v1/projects/assignments/{id}/substitute` |
| **`billing`** | `GET/POST /api/v1/billing/payments`, `POST /api/v1/billing/payroll/generate`, `POST /api/v1/billing/payments/{id}/{approve\|mark-paid\|reverse}`<br>`GET/POST/PATCH /api/v1/billing/expenses` *(rubricas não-RH)*<br>`GET /api/v1/billing/projects/{id}/summary`, `GET /api/v1/billing/reports/accounting.{csv\|json\|xlsx}` |
| **`hpc`** | `GET /api/v1/hpc/cluster/accounts`, `POST /api/v1/members/{id}/cluster`, `PATCH /api/v1/hpc/cluster/accounts/{id}`, `POST /api/v1/hpc/cluster/accounts/{id}/{lock\|unlock\|reset-password\|revoke}`<br>`GET /api/v1/hpc/vpn`, `POST /api/v1/members/{id}/vpn`, `POST /api/v1/hpc/vpn/{id}/recreate`, `DELETE /api/v1/hpc/vpn/{id}`<br>`POST /api/v1/hpc/reconcile`, `GET /api/v1/hpc/jobs` |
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
