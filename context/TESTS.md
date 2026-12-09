# Estratégia de Testes e Garantia de Qualidade (`TESTS.md`)

Inspirada em *Iterative and Incremental Development of the ATLAS Publication Tracking System (2024)*, a bateria de testes automatizados é obrigatória desde a Fase 1, garantindo confiança em cada evolução de domínio, migração de banco ou interface.

---

## 1. Pirâmide de Testes

| Camada | Localização | Dependências | Tempo Alvo |
| :--- | :--- | :--- | :--- |
| **1. Testes Unitários de Domínio** | `backend/tests/unit/` | Zero DB, zero HTTP, zero Docker (Python puro + Pydantic) | `< 1 s` |
| **2. Testes de Integração HTTP + Casos de Uso** | `backend/tests/integration/` | FastAPI `TestClient` + banco de teste transacional (SQLite em memória para feedback rápido; PostgreSQL 16 para validação completa de constraints) + Doubles em memória (`InMemoryHPCAdapter`, `InMemoryVPNAdapter`, `InMemoryMailerAdapter`) | `< 5 s` |
| **3. Testes de Migração Alembic** | `backend/tests/migrations/` | Round-trip `alembic upgrade head` → `downgrade base` → `upgrade head` no PostgreSQL 16 | `< 5 s` |
| **4. Testes de SDK & CLI** | `api/tests/` | `httpx.MockTransport` + Typer `CliRunner` (sem servidor ativo) | `< 1 s` |
| **5. Smoke Tests do Frontend Dash** | `frontend/tests/` | Registro de páginas, renderização de layouts e callbacks com `MembershipClient` mockado | `< 2 s` |

---

## 2. Casos de Teste Obrigatórios por Módulo

### 2.1 Módulo `membership`
- Validação do username canônico `first.lastname` (aceita `maria.silva`, rejeita `Maria`, palavra única, espaços, maiúsculas).
- Invariante de datas em `enrollments` (`end_date < start_date` → `422`).
- Bloqueio de vínculos `ACTIVE` sobrepostos/duplicados (`409 CONFLICT`), permitindo histórico `ENDED` + novo `ACTIVE`.
- Fluxo `PREG`: `PENDING → APPROVED` cria `Member` + `Enrollment` atomicamente, emite `PregApproved` e grava `audit_logs`; reaprovar retorna `409`; `REJECTED` exige `rejection_reason`.
- Alterar `end_date` ou encerrar vínculo dispara `EnrollmentEndDateChanged` / `EnrollmentEnded` e sincroniza `hpc_accounts.expires_at`.

### 2.2 Módulo `hpc` (Cluster Caloba + OpenVPN)
- Provisionamento HPC chama `HPCProviderPort`, salva `status=ACTIVE` e `uid_number`, registra `provisioning_jobs` (`SUCCEEDED`) e **garante que nenhuma senha em texto puro foi salva no banco ou em `audit_logs`**.
- Emissão/recriação VPN chama `VPNProviderPort` (`openvpn_api`), retorna senha + `.ovpn` uma única vez, incrementa `issued_count` e **garante zero persistência de senha ou chave privada `.ovpn`**.
- Falha no provedor externo marca `provisioning_jobs.status = FAILED`, registra `error_message` e mantém o banco consistente.
- Reconciliação de drift identifica `ORPHAN_IN_LDAP`, `ORPHAN_IN_VPN`, `MISSING_IN_LDAP`, `STATUS_MISMATCH` e `EXPIRED_ENROLLMENT_STILL_ACTIVE`.

### 2.3 Módulo `publications`
- Validação discriminada de `venue_details` para `JOURNAL_ARTICLE`, `CONFERENCE_PAPER`, `THESIS_PHD`, `THESIS_MSC` e `THESIS_TCC`.
- Deduplicação case-insensitive de `doi` e `arxiv_id` (`409 CONFLICT`).
- Autoria ordenada (`publication_authors`) suportando autores internos (`member_id`) e coautores externos (`external_name`), garantindo unicidade de `author_order` por obra.
- Filtros por autor, orientador, tipo, status, grupo e janela de anos.
- Exportação válida em **BibTeX (`.bib`)** e **CSV** com escape correto de caracteres especiais/acentuação.

### 2.4 Módulo `audit` & Segurança RBAC
- Comportamento fail-closed (`503`) quando `JWT_SECRET_KEY` não está configurada.
- Ausência ou invalidez de JWT / `X-API-Key` retorna `401`.
- Matriz RBAC: `MEMBER` não aprova `PREG`, não provisiona HPC/VPN nem lê `/api/v1/audit-logs` (`403`); `PROFESSOR` gerencia apenas seus orientandos e publicações; `ADMIN` tem acesso total.
- Toda mutação gera entrada append-only em `audit_logs` com campos sensíveis sanitizados.
- Endpoints públicos (`/api/v1/public/publications`) expõem apenas itens `PUBLISHED`/`DEFENDED` sem vazar contatos privados ou status de contas.

---

## 3. Comandos Planejados de Execução

```bash
# Suíte completa (backend + api + frontend smoke)
make test

# Execuções segmentadas
PYTHONPATH=backend pytest -v backend/tests/unit backend/tests/integration
PYTHONPATH=api pytest -v api/tests
PYTHONPATH=api:frontend pytest -v frontend/tests

# Validação de migrações Alembic contra PostgreSQL 16
TEST_DATABASE_URL=postgresql+psycopg://... pytest -v backend/tests/migrations
```

---

## 4. Critérios de Qualidade (Gates)

- 100% dos testes passando antes de qualquer merge em `main`.
- Toda correção de bug deve vir acompanhada de teste de regressão.
- Zero dumps reais de produção ou segredos em fixtures de teste.
