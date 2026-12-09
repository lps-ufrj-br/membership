# Especificações Funcionais e Não-Funcionais (`SPECS.md`)

Este documento define **o que** o sistema **LPS Membership** deve fazer, os perfis de acesso (RBAC), o comportamento de cada módulo (`membership`, `projects`, `billing`, `hpc`, `publications`, `audit`), as máquinas de estado e o roadmap incremental.

---

## 1. Perfis de Usuário e Matriz RBAC

| Papel (`role`) | Quem é | Permissões Principais |
| :--- | :--- | :--- |
| **`ADMIN`** | Sysadmins / Coordenação Geral do LPS (`cluster`) | CRUD total em todos os módulos (incluindo catálogos de títulos, projetos, reformulações, bolsas e `billing`); aprovar/rejeitar `PREG`; provisionar/bloquear/revogar HPC e VPN; reconciliar drift; consultar toda a auditoria. |
| **`PROFESSOR`** | Docentes / Coordenadores de Projeto / Orientadores | Submeter e aprovar `PREG` de seus orientandos; gerenciar membros, bolsas e reformulações dos **projetos que coordena**; consultar `billing` dos seus projetos; gerenciar publicações/teses em que seja autor ou orientador. |
| **`MEMBER`** | Alunos (IC, MSc, PhD), pós-docs, pesquisadores, técnicos | Editar próprios dados complementares (e-mail secundário, ORCID, Lattes, GitHub); consultar próprios títulos, vínculos, projetos, bolsas, conta HPC e VPN; cadastrar/editar rascunhos de publicações/teses em que seja autor; exportar BibTeX. |
| **`SERVICE`** | Integrações automatizadas (`datacenter` / `play`, CLI `lps-member`, crons) | Acesso por `X-API-Key` com escopos granulares (`read`, `write`, `provision`, `sync`, `admin`). |
| **`PUBLIC`** | Visitantes sem login (opcional, configurável) | Leitura somente de endpoints públicos: `GET /api/v1/public/publications` (`PUBLISHED`/`DEFENDED`) e `GET /api/v1/public/research-groups`. |

---

## 2. Especificações por Módulo (Bounded Context)

### 2.1 Módulo `membership` — Pessoas, Vínculos e Pré-Registro (`PREG`)

- **M-01 (Cadastro de Membros):** Registrar e buscar pessoas com `preferred_username` canônico (`first.lastname`), nome completo, nome de exibição em publicações, e-mail institucional/secundário, identificadores acadêmicos (`orcid`, `lattes_url`, `github_username`, `cern_person_id` opcional), sala no laboratório e status ativo.
- **M-02 (Catálogos de Referência e Títulos Customizáveis):**
  - Manter cadastros normalizados de `institutes` (UFRJ-COPPE, UFRJ-Poli, CERN, LIP), `research_groups` (ATLAS, ALICE, LHCb, Sonar/Radar, IA), `funding_agencies` (CNPq, CAPES, FAPERJ, RENAFAE, Finep) e **`titles` (Títulos Acadêmicos e Customizados)**.
  - **`titles` + `member_titles`:** permite cadastrar títulos padrão (`Graduando`, `Mestre (M.Sc.)`, `Doutor (Ph.D. / D.Sc.)`, `Pós-Doutor`, `Professor Titular`, `Professor Associado`, `Professor Adjunto`) e **títulos customizados** (`category = ACADEMIC_DEGREE | FACULTY_RANK | CUSTOM`). Um aluno ou professor pode acumular múltiplos títulos com histórico (`institution`, `awarded_date`) e marcar um título principal (`is_primary = true`) exibido no cabeçalho do perfil.
- **M-03 (Histórico de Vínculos — `enrollments`):** Equivalente ao *Employments* do ALICE GLANCE:
  - Tipos de vínculo (`role_type`): `UNDERGRAD_IC`, `MASTER_STUDENT`, `PHD_STUDENT`, `POSTDOC`, `PROFESSOR`, `RESEARCHER`, `TECHNICIAN`, `EXTERNAL_COLLABORATOR`.
  - Campos: instituto, grupo de pesquisa, agência de fomento, programa acadêmico (ex.: `PEE/COPPE`, `DEL/Poli`), `advisor_id` (orientador), `co_advisor_id`, `start_date`, `end_date`, `status` (`ACTIVE`, `ENDED`, `SUSPENDED`).
  - *Invariante:* `end_date >= start_date` quando definida; sem vínculos `ACTIVE` duplicados para o mesmo `(member, institute, research_group, role_type)`.
  - *Evento de Domínio:* alterar `end_date` ou encerrar vínculo dispara `EnrollmentEndDateChanged` / `EnrollmentEnded` para o módulo `hpc` ajustar expiração ou alertar os administradores (inspirado em *ATLAS HR Sync, Seção 5.3*).
- **M-04 (Fluxo de Pré-Registro `PREG`):**
  - Professor, admin ou formulário de entrada submete `PreRegistration` contendo dados pessoais, vínculo inicial, orientador e acessos desejados (`needs_hpc_account: bool`, `needs_vpn: bool`, `hpc_groups: list[str]`).
  - **Estados:** `PENDING` → `APPROVED` (cria `Member` + `Enrollment` atomicamente e dispara eventos de provisionamento `hpc`) ou `PENDING` → `REJECTED` (exige `rejection_reason`).
- **M-05 (Diretório e Exportação):** Filtros combinados por ativo/inativo, `role_type`, `research_group`, `institute`, `advisor`, `funding_agency`, `has_hpc`, `has_vpn` e busca textual; exportação em JSON e CSV.

---

### 2.2 Módulo `projects` — Projetos, Equipes N:N, Reformulações e Cotas de Bolsas

- **PR-01 (Cadastro de Projetos):** Gerenciar projetos de pesquisa e P&D (`code` único, `name`, `description`, `coordinator_id`, `vice_coordinator_id`, `research_group_id`, `funding_agency_id`, `grant_number`, `start_date`, `end_date`, `total_budget`, `currency`, `status`: `PLANNED | ACTIVE | PAUSED | COMPLETED | CANCELLED`).
- **PR-02 (Associação N:N Membro ↔ Projeto — `project_members`):**
  - Qualquer aluno, professor, pesquisador ou técnico pode estar associado a **um ou mais projetos simultaneamente**, com papel (`COORDINATOR | VICE_COORDINATOR | RESEARCHER | STUDENT | DEVELOPER | COLLABORATOR`), dedicação percentual opcional (`0..100`), `start_date`, `end_date` e `status` (`ACTIVE | ENDED`).
- **PR-03 (Modalidades de Bolsa — `scholarship_types`):**
  - Catálogo configurável de modalidades (`CNPQ-IC`, `CAPES-MSC`, `FAPERJ-PHD`, `COPPETEC-DTI`, customizadas) com agência financiadora, valor mensal padrão (`default_monthly_value`), moeda e duração padrão em meses.
- **PR-04 (Bolsas com Código e Cotas Fixas — `scholarship_grants`):**
  - Cada bolsa é uma **cota nomeada de um projeto** (`grant_code` único, ex.: `ATLAS-PHD-01`), vinculada a um `project_id` e `scholarship_type_id`, com número de cotas fixas (`initial_quotas`, `total_quotas` após reformulações), valor atual da cota (`current_quota_value`), moeda, janela de vigência e status (`OPEN | PARTIALLY_USED | EXHAUSTED | CANCELLED`).
  - *Invariante:* `consumed_quotas` (soma das parcelas efetivadas) nunca excede `total_quotas`; `remaining_quotas = total_quotas - consumed_quotas >= 0`.
- **PR-05 (Atribuição, Substituição e Múltiplas Bolsas por Aluno — `scholarship_assignments`):**
  - Vincula um `member_id` a uma `scholarship_grant` com `start_date`, `planned_end_date`, `actual_end_date`, `allocated_quotas` (quantas cotas foram reservadas ao aluno), `monthly_value_override` (opcional), `status` (`ACTIVE | ENDED | CANCELLED`) e `end_reason` (`COMPLETED | SUBSTITUTION | GRADUATED | SWITCHED_GRANT | DROPPED | PROJECT_AMENDMENT`).
  - **Substituição sem perda de histórico:** se o Aluno A consome `12` de `24` cotas e sai, sua atribuição é encerrada (`status = ENDED`, `actual_end_date`, `end_reason = SUBSTITUTION`) e o Aluno B recebe uma **nova atribuição** na mesma `scholarship_grant` usando as `12` cotas restantes!
  - **Múltiplas bolsas / Troca de bolsa:** um mesmo aluno pode ter **1 ou mais atribuições ativas** simultâneas (ex.: bolsa principal + complementação) ou trocar de uma bolsa/valor para outra preservando 100% do histórico incremental.
- **PR-06 (Reformulação de Projeto / Termo Aditivo — `project_amendments` + `scholarship_quota_adjustments`):**
  - Permite registrar reformulações numeradas (`amendment_number = 1, 2, ...`) em um projeto com data efetiva, justificativa e referência documental.
  - Em uma única transação atômica, uma reformulação pode:
    1. **Alterar cotas** de bolsas existentes (`delta_quotas` positivo ou negativo, respeitando `total_quotas + delta_quotas >= consumed_quotas`);
    2. **Criar novas bolsas** (`scholarship_grants`) vinculadas à reformulação (`created_by_amendment_id`);
    3. **Reajustar o valor da cota** (`new_quota_value` com vigência futura `effective_month`, **sem alterar parcelas já pagas**);
    4. **Prorrogar `end_date` e ajustar `total_budget`** do projeto (`budget_delta`).

---

### 2.3 Módulo `billing` — Livro-Razão Incremental de Bolsas e Prestação de Contas

- **B-01 (Parcelas Mensais Incrementais — `scholarship_payments`):**
  - Gera e registra competências mensais (`reference_month`, ex.: `2026-03-01`) por atribuição ativa com `quota_fraction` (`1.00` cota cheia ou fracionada ex. `0.50`), `amount` (`NUMERIC(12,2)` — **snapshot imutável do valor naquele mês**), `currency`, `status` (`PLANNED | APPROVED | PAID | CANCELLED`) e `entry_kind` (`REGULAR | ADJUSTMENT | REVERSAL`).
  - Parcelas `PAID` **nunca são alteradas ou deletadas**; correções ou devoluções geram lançamento `REVERSAL` ou `ADJUSTMENT` referenciando `parent_payment_id` (auditoria contábil completa).
- **B-02 (Troca de Valor ou de Bolsa no Meio do Projeto):**
  - Alterar o valor de uma bolsa ou trocar um aluno de bolsa afeta **somente as competências futuras (`PLANNED`)** a partir do mês efetivo — todas as competências `PAID` anteriores permanecem congeladas com o aluno, bolsa e valor exatos da época.
- **B-03 (Resumo Financeiro e Burn-Rate por Projeto):**
  - Calcula em tempo real por projeto e por bolsa:
    - **Orçamento Total (`total_budget`)** (base + soma dos `budget_delta` das reformulações);
    - **Executado (`paid_total`)**: soma dos lançamentos `PAID` + `ADJUSTMENT`/`REVERSAL`;
    - **Empenhado (`committed_total`)**: soma das parcelas `PLANNED`/`APPROVED` futuras das atribuições ativas;
    - **Saldo Livre (`available_balance`)** e **Cotas Consumidas / Reservadas / Livres**.
- **B-04 (Relatório de Prestação de Contas):**
  - Exportação estruturada (**CSV / JSON**) por projeto, intervalo de competências, bolsa ou aluno contendo: cada cota consumida, valor pago, substituições ocorridas e histórico de reformulações do projeto.

---

### 2.4 Módulo `hpc` — Contas do Cluster HPC (Caloba) e Credenciais OpenVPN

- **H-01 (Ciclo de Vida de Contas HPC — `hpc_accounts`):**
  - Gerencia o vínculo do membro com o cluster HPC do LPS (atualmente **Caloba**: OpenLDAP + MIT Kerberos na `auth-server` + associação SLURM na `slurmcontrol`), preparado para suportar futuros clusters via campo `cluster_name` (padrão `"caloba"`).
  - Campos: `username` (`first.lastname`), `cluster_name`, `uid_number` (`>= 10000`), `gid_number`, `posix_groups` (ex.: `["lps", "atlas"]`), `kerberos_principal` (`<user>@LPS.UFRJ.BR`), `home_dir` (`/home/<user>`), `slurm_account`, `status`, `expires_at`, `last_synced_at`.
  - **Máquina de Estados:**
    - `PENDING` → `ACTIVE` (provisionada na `auth-server`)
    - `ACTIVE` ↔ `LOCKED` (bloqueio administrativo/temporário)
    - `ACTIVE` → `EXPIRED` (vínculo acadêmico encerrado ou `expires_at` vencida)
    - `ACTIVE | LOCKED | EXPIRED` → `REVOKED` (desligamento definitivo)
  - Ações: `provision`, `update-groups`, `reset-password` (senha temporária efêmera, nunca salva no banco), `lock`, `unlock`, `revoke`.
- **H-02 (Ciclo de Vida de Credenciais VPN — `vpn_credentials`):**
  - Integra diretamente via REST com a `vpn-server` usando o SDK `openvpn_api` do repositório `openvpn`.
  - Campos: `vpn_username` (`first.lastname`), `cert_status` (`PENDING`, `VALID`, `REVOKED`, `EXPIRED`), `valid_from`, `valid_until`, `issued_count` (contador de emissões/recriações), `last_synced_at`, `revoked_at`, `revocation_reason`.
  - Ações:
    - `issue` → chama `POST /clients` na `vpn-server` (política de senha aleatória obrigatória), retorna/envia por e-mail `.ovpn` + senha uma única vez e grava metadados `VALID`.
    - `recreate` → chama `POST /clients/{username}/recreate` quando o usuário esquece a senha da VPN (revoga o cert anterior e incrementa `issued_count`).
    - `revoke` → chama `DELETE /clients/{username}?remove=true` no desligamento ou incidente de segurança.
- **H-03 (Onboarding e Offboarding Unificados):**
  - Operação única para provisionar **Conta HPC + VPN** e enviar e-mail de boas-vindas (`cluster@lps.ufrj.br`) com anexo `.ovpn` e instruções.
  - Operação única de offboarding para encerrar vínculos ativos, bloquear/revogar conta HPC e revogar certificado VPN.
- **H-04 (Detecção de Drift e Reconciliação):**
  - Rotina sob demanda ou agendada comparando `membership` DB × `auth-server` (LDAP) × `vpn-server` (`openvpn_api`).
  - Classifica divergências (`ORPHAN_IN_LDAP`, `ORPHAN_IN_VPN`, `MISSING_IN_LDAP`, `STATUS_MISMATCH`, `EXPIRED_ENROLLMENT_STILL_ACTIVE`) sem exclusão destrutiva automática sem confirmação de `ADMIN`.
- **H-05 (Rastreamento de Jobs — `provisioning_jobs`):**
  - Todo acionamento externo fica registrado com `status` (`QUEUED`, `RUNNING`, `SUCCEEDED`, `FAILED`), erro estruturado e suporte a reexecução.

---

### 2.5 Módulo `publications` — Artigos, Conferências e Teses

- **P-01 (Modelo Normalizado de Trabalho Científico):** Inspirado no *ATLAS Publication Tracking System*:
  - Tabela base `publications` unificando todos os tipos (`work_type`):
    - `JOURNAL_ARTICLE` (Artigo em Periódico)
    - `CONFERENCE_PAPER` (Artigo em Conferência)
    - `THESIS_TCC` (Projeto Final / TCC)
    - `THESIS_MSC` (Dissertação de Mestrado)
    - `THESIS_PHD` (Tese de Doutorado)
    - `TECHNICAL_NOTE` (Nota Técnica / Interna)
    - `BOOK_CHAPTER` (Capítulo de Livro)
    - `DATASET` / `SOFTWARE`
  - Detalhes específicos validados via **Pydantic v2 discriminated union** em `venue_details` (`JSONB`):
    - *Periódico:* `journal_name`, `volume`, `issue`, `pages`, `issn`, `publisher`, `qualis`.
    - *Conferência:* `conference_name`, `acronym`, `location`, `proceedings_title`, `presentation_type` (`ORAL | POSTER | KEYNOTE`).
    - *Tese/Dissertação/TCC:* `degree`, `program` (ex.: `PEE/COPPE`), `institution`, `defense_date`, `pantheon_url`, `committee` (`list[str]`).
    - *Nota Técnica / Software / Dataset:* `report_number`, `version`, `license`, `repository_url`.
- **P-02 (Autoria Ordenada e Coautores Externos):**
  - `publication_authors` vincula `Publication` ↔ `Member` com `author_order` (`1..N`) e `role` (`FIRST_AUTHOR`, `CORRESPONDING`, `CO_AUTHOR`, `ADVISOR`, `CO_ADVISOR`, `COMMITTEE`).
  - Suporta coautores externos (`member_id = NULL`, `external_name`, `external_affiliation`, `external_orcid`).
- **P-03 (Ciclo de Vida e Deduplicação):**
  - Estados: `DRAFT` → `INTERNAL_REVIEW` → `SUBMITTED` → `ACCEPTED` → `PUBLISHED` (ou `DEFENDED` para teses; `WITHDRAWN` para retiradas).
  - Deduplicação por `doi` e `arxiv_id` normalizados (índices parciais únicos case-insensitive).
- **P-04 (Relatórios e Exportação):**
  - Filtros por autor, orientador, tipo, status, grupo de pesquisa, faixa de anos e busca textual.
  - Exportação pronta para **BibTeX (`.bib`)**, **CSV** e **JSON** (apoiando relatórios CNPq/CAPES/Sucupira do LPS).

---

### 2.6 Módulo `audit` — Auditoria Imutável e Autenticação

- **AU-01:** Toda mutação grava registro append-only em `audit_logs` com `before_json` e `after_json` sanitizados.
- **AU-02:** Consultas filtráveis por `entity_type`, `entity_id`, `actor`, `action`, `source` (`web | cli | sync`) e janela de datas (exclusivo `ADMIN`).
- **AU-03:** Login por usuário/senha (Argon2id + JWT) com suporte futuro a bind LDAP na `auth-server`, além de API Keys escopadas para CLI e integrações.

---

## 3. Requisitos Não-Funcionais

| Categoria | Requisito |
| :--- | :--- |
| **Desempenho** | Listagens paginadas (`<= 100` registros) com latência `< 200 ms` p95 no PostgreSQL 16. |
| **Integridade** | Chaves estrangeiras, `UNIQUE` parciais e `CHECK` aplicados diretamente no PostgreSQL além da validação Pydantic. |
| **Deploy** | `docker compose up -d` em Debian 13 (Trixie) com healthchecks em `postgres`, `backend` e `frontend`. |
| **Observabilidade** | Logs JSON estruturados no `backend/` com `request_id`, ator, rota, status HTTP e duração; `/health` e `/ready`. |
| **Testabilidade** | Testes de domínio e aplicação rodando sem infraestrutura externa em `< 5 s`. |

---

## 4. Roadmap de Entregas (IID)

| Fase | Escopo | Critério de Conclusão |
| :--- | :--- | :--- |
| **Fase 0** | `context/` + `docs/references/` | Especificações, arquitetura modular (6 módulos), banco, CLI, UI, modo mock e plano de testes aprovados. |
| **Fase 1** | `backend/` Modular + PostgreSQL 16 + Alembic + Seed Demo | Compose (`postgres` + `backend`), módulos `membership` (incl. `titles`), `projects`, `billing` (ledger de cotas), `hpc` (DB + mocks), `publications` (com BibTeX) e `audit`, auth JWT + API Key, RBAC, `seed_demo.py` e suíte `pytest` passando. |
| **Fase 2** | `api/` SDK + CLI `lps-member` + Adaptadores Reais | Pacote `membership_api`, CLI Typer/Rich completa, integração real com `openvpn_api` (`vpn-server`), `auth_api` (`auth-server`), SMTP e reconciliação de drift. |
| **Fase 3** | `frontend/` Portal Web Plotly Dash (Core + Projetos) | Interface multi-página estilo GLANCE (`Dashboard`, `Membros + Títulos`, `PREG`, `Projetos & Bolsas`, `HPC & VPN`, `Publicações`, `Auditoria`) consumindo `backend/` via `membership_api`. |
| **Fase 4** | `frontend/` Módulo `Billing` Avançado & Prestação de Contas | Folha mensal de competências, painel de burn-rate/projeção de fluxo de caixa, assistente visual de reformulação de projeto e exportação completa de prestação de contas (CSV/JSON/PDF). |
