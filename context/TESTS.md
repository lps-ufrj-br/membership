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
- Títulos (`titles` + `member_titles`): criação de títulos acadêmicos e `CUSTOM`; associação de múltiplos títulos ao mesmo membro; unicidade de `is_primary = true` por membro.
- Invariante de datas em `enrollments` (`end_date < start_date` → `422`).
- Bloqueio de vínculos `ACTIVE` sobrepostos/duplicados (`409 CONFLICT`), permitindo histórico `ENDED` + novo `ACTIVE`.
- Fluxo `PREG`: `PENDING → APPROVED` cria `Member` + `Enrollment` atomicamente, emite `PregApproved` e grava `audit_logs`; reaprovar retorna `409`; `REJECTED` exige `rejection_reason`.
- Alterar `end_date` ou encerrar vínculo dispara `EnrollmentEndDateChanged` / `EnrollmentEnded` e sincroniza `hpc_accounts.expires_at`.

### 2.2 Módulo `projects` e `billing` (Cotas, Substituições, Reformulações e Ledger)
- Associação N:N: mesmo aluno ou professor participa de 2+ projetos ativos simultaneamente; bloqueio apenas de papel duplicado ativo no mesmo projeto (`409`).
- **Substituição de bolsista na mesma bolsa:** Aluno A consome `12/24` cotas (`PAID`) e encerra (`SUBSTITUTION`); Aluno B assume a mesma bolsa com limite exato de `12` cotas restantes; tentar alocar `13` cotas para Aluno B falha (`422/409`).
- **Múltiplas bolsas por aluno:** mesmo aluno possui 2 atribuições ativas em bolsas (`grant_id`) distintas sem conflito.
- **Reformulação de projeto (`project_amendments`):**
  - Adicionar cotas (`+6`) e criar nova bolsa na mesma transação atualiza `total_quotas`, `total_budget` e registra `scholarship_quota_adjustments`.
  - Tentar reduzir `total_quotas` abaixo de `consumed_quotas` falha com erro de domínio (`409`/`422`).
  - Reajustar `current_quota_value` com `effective_month` futuro atualiza apenas parcelas `PLANNED` futuras e **nunca altera** `amount` de parcelas `PAID` anteriores.
- **Imutabilidade contábil (`scholarship_payments`):**
  - Bloqueia edição/exclusão direta de parcela `PAID`; `reverse` cria lançamento `REVERSAL` negativo (`quota_fraction = -1.00`, `amount = -valor`) devolvendo a cota ao saldo e preservando o histórico completo.
  - Exportação de prestação de contas (CSV/JSON) bate exatamente (`Decimal`) com `paid_total`, `committed_total`, `available_balance` e `remaining_quotas`.

### 2.3 Módulo `hpc` (Cluster Caloba + OpenVPN)
- Provisionamento HPC chama `HPCProviderPort`, salva `status=ACTIVE` e `uid_number`, registra `provisioning_jobs` (`SUCCEEDED`) e **garante que nenhuma senha em texto puro foi salva no banco ou em `audit_logs`**.
- Emissão/recriação VPN chama `VPNProviderPort` (`openvpn_api`), retorna senha + `.ovpn` uma única vez, incrementa `issued_count` e **garante zero persistência de senha ou chave privada `.ovpn`**.
- Falha no provedor externo marca `provisioning_jobs.status = FAILED`, registra `error_message` e mantém o banco consistente.
- Reconciliação de drift identifica `ORPHAN_IN_LDAP`, `ORPHAN_IN_VPN`, `MISSING_IN_LDAP`, `STATUS_MISMATCH` e `EXPIRED_ENROLLMENT_STILL_ACTIVE`.

### 2.4 Módulo `publications`
- Validação discriminada de `venue_details` para `JOURNAL_ARTICLE`, `CONFERENCE_PAPER`, `THESIS_PHD`, `THESIS_MSC` e `THESIS_TCC`.
- Deduplicação case-insensitive de `doi` e `arxiv_id` (`409 CONFLICT`).
- Autoria ordenada (`publication_authors`) suportando autores internos (`member_id`) e coautores externos (`external_name`), garantindo unicidade de `author_order` por obra.
- Filtros por autor, orientador, tipo, status, grupo e janela de anos.
- Exportação válida em **BibTeX (`.bib`)** e **CSV** com escape correto de caracteres especiais/acentuação.

### 2.5 Módulo `communications` & `admin` (E-mail, Endpoints Cifrados, RBAC & Auditoria)
- **Seleção de destinatários (`communications`):** união deduplicada de grupos + projetos + categorias + inclusões/exclusões individuais; `PROFESSOR` bloqueado (`403`) ao tentar `all_active`; envio via `BCC` quando `> 1` destinatário; gravação completa em `email_dispatches` (sem vazar senhas/chaves).
- **Configuração de integrações (`admin`):** salvar credenciais em `integration_configs` (`ldap`, `kerberos_api`, `openvpn_api`, `smtp_google`) cifra segredos com Fernet; `GET /api/v1/admin/integrations` **nunca** devolve segredos em texto puro; editar campos não-sensíveis deixando a senha vazia preserva o segredo cifrado existente; `POST .../test` atualiza `last_tested_at` e `last_test_status`.
- **RBAC & Auditoria:**
  - Comportamento fail-closed (`503`) quando `JWT_SECRET_KEY` ou `SETTINGS_ENCRYPTION_KEY` está ausente.
  - `MEMBER` e `PROFESSOR` recebem `403` em `/api/v1/admin/integrations` e `/api/v1/audit-logs`.
  - Toda mutação gera entrada append-only em `audit_logs` com campos sensíveis sanitizados.
  - Endpoints públicos (`/api/v1/public/publications`) expõem apenas itens `PUBLISHED`/`DEFENDED`.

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
