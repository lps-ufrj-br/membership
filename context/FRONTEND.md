# Especificação Técnica do Frontend (`FRONTEND.md`)

O portal web (`frontend/`) é construído em **Plotly Dash** (multi-página) como um **cliente HTTP estritamente desacoplado do `backend/`**, seguindo o padrão arquitetural moderno do **CERN GLANCE** (*ALICE Membership, CHEP 2023*).

> Para o desenho visual detalhado, wireframes, paleta, componentes e fluxos tela a tela, consulte [`UI_DESIGN.md`](UI_DESIGN.md).

---

## 1. Regras Técnicas Fundamentais

1. **Zero Acoplamento com Backend/Banco:** `frontend/` **NUNCA** importa módulos de `backend/`, nunca acessa PostgreSQL e nunca se comunica diretamente com `auth-server` ou `vpn-server`.
2. **Comunicação 100% via `membership_api`:** toda leitura e escrita passa pelo SDK tipado `api/membership_api` sobre HTTP/JSON (`/api/v1/*`).
3. **Stack UI Padronizada:**
   - **Plotly Dash** (`dash>=2.17`, roteamento multi-página nativo `use_pages=True`).
   - **Dash Bootstrap Components (`dash-bootstrap-components`)** para layout responsivo, navbar, sidebar fixa retrátil, breadcrumbs, cards, abas, modais e alertas.
   - **Dash AG Grid (`dash-ag-grid`)** para tabelas interativas com filtro, ordenação, paginação e exportação CSV.
   - **Plotly Express / Graph Objects** para gráficos analíticos no Dashboard.
4. **Sessão e Estado:**
   - `dcc.Store(id="auth-store", storage_type="session")` mantém os metadados da sessão autenticada (`username`, `display_name`, `role`, JWT de acesso).
   - Credenciais nunca são gravadas em `localStorage`.
   - A visibilidade de menus e botões respeita o papel RBAC (`ADMIN`, `PROFESSOR`, `MEMBER`), mas a autorização real é sempre validada pelo `backend/`.

---

## 2. Estrutura de Pastas (`frontend/`)

Espelha os mesmos módulos do `backend/` e do `api/`:

```text
frontend/
├── README.md
├── Dockerfile                   # python:3.12-slim + gunicorn
├── pyproject.toml
├── app/
│   ├── main.py                  # Dash(use_pages=True), layout shell (Topbar + Sidebar + Breadcrumbs)
│   ├── config.py                # MEMBERSHIP_API_URL, APP_ENV (DEV/PROD), título institucional
│   ├── api_client.py            # Fábrica do MembershipClient a partir do auth-store
│   ├── assets/
│   │   └── glance_theme.css     # Tokens visuais, tipografia, sidebar responsiva e badges
│   ├── components/
│   │   ├── navbar.py              # Barra superior com badge DEV/PROD, botão Enviar E-mail, alertas e usuário
│   │   ├── sidebar.py             # Menu lateral retrátil filtrado por RBAC
│   │   ├── breadcrumbs.py         # Trilha de navegação (Início > Módulo > Detalhe)
│   │   ├── status_badge.py        # Badges padronizados
│   │   ├── credential_modal.py    # Modal de exibição única de senha/download .ovpn
│   │   ├── email_composer_modal.py# Modal global "Enviar E-mail" (público + título + texto + preview)
│   │   └── error_alert.py         # Tradução amigável de erros API (401, 403, 409, 422)
│   └── pages/
│       ├── login.py               # /login
│       ├── dashboard.py           # / (Hero busca global GLANCE + KPIs + gráficos + alertas)
│       ├── membership/
│       │   ├── members.py         # /membership/members
│       │   ├── member_detail.py   # /membership/members/<username>
│       │   ├── preg.py            # /membership/preg
│       │   └── titles.py          # /membership/titles
│       ├── projects/
│       │   ├── projects.py        # /projects (projetos multi-fonte + sumário)
│       │   ├── project_detail.py  # /projects/<code> (fontes, parcelas, rubricas, vagas RH, reformulações)
│       │   └── positions.py       # /projects/positions (Bolsas + CLT + workflow + substituições)
│       ├── billing/
│       │   ├── overview.py        # /billing (Contratado x Consumido x Empenhado x Resto + burn-rate)
│       │   └── payroll.py         # /billing/payroll (folha mensal incremental, estornos e exportação)
│       ├── hpc/
│       │   ├── cluster.py         # /hpc/cluster (Cluster Caloba + reconciliação de drift)
│       │   └── vpn.py             # /hpc/vpn (Credenciais OpenVPN)
│       ├── publications/
│       │   └── catalog.py         # /publications (Artigos, Conferências e Teses + BibTeX)
│       ├── communications/
│       │   └── email_center.py    # /communications (Enviar E-mail + Histórico de disparos)
│       └── admin/
│           ├── integrations.py    # /admin/integrations (Endpoints LDAP, Kerberos, OpenVPN, Google SMTP)
│           ├── users.py           # /admin/users (Usuários do portal + API Keys)
│           └── audit.py           # /admin/audit (Trilha imutável + diff JSON)
└── tests/
    └── test_frontend_smoke.py
```

---

## 3. Mapeamento de Rotas e Permissões

| Rota | Módulo | Perfis Autorizados |
| :--- | :--- | :--- |
| `/login` | Auth | Público |
| `/` | Dashboard | `ADMIN`, `PROFESSOR`, `MEMBER` |
| `/membership/members` | `membership` | `ADMIN`, `PROFESSOR`, `MEMBER` |
| `/membership/members/<username>` | `membership` | Titular, Orientador, `ADMIN` |
| `/membership/preg` | `membership` | `PROFESSOR`, `ADMIN` |
| `/membership/titles` | `membership` | `ADMIN` (leitura para todos) |
| `/projects` e `/projects/<code>` | `projects` | Coordenador, Membros do projeto, `ADMIN` |
| `/projects/positions` | `projects` | `ADMIN`, `PROFESSOR` (seus projetos) |
| `/billing` e `/billing/payroll` | `billing` | `ADMIN`, `PROFESSOR` (somente projetos que coordena) |
| `/hpc/cluster` e `/hpc/vpn` | `hpc` | `ADMIN` (leitura de orientandos para `PROFESSOR`) |
| `/publications` | `publications` | Todos autenticados (+ modo público opcional) |
| `/communications` | `communications` | `ADMIN` (qualquer público), `PROFESSOR` (seus grupos/projetos) |
| `/admin/integrations` | `admin` | `ADMIN` *(Endpoints LDAP, Kerberos, OpenVPN, Google SMTP)* |
| `/admin/users` e `/admin/audit` | `admin` | `ADMIN` |

---

## 4. Segurança para Credenciais Efêmeras na UI

Ao provisionar conta HPC (`reset-password`/`provision`) ou emitir/recriar VPN (`issue`/`recreate`) via Dash:
- O modal `credential_modal.py` exibe a senha aleatória e o botão de download `.ovpn` **uma única vez em memória** (limpando o `dcc.Store` efêmero ao fechar o modal ou trocar de página).
- A opção **"Enviar automaticamente por e-mail ao membro (`cluster@lps.ufrj.br`)"** vem marcada por padrão para minimizar cópia manual de senhas.
