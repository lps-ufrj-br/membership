# Especificações Funcionais e Não-Funcionais (`SPECS.md`)

Este documento define **o que** o sistema **LPS Membership** deve fazer, os perfis de acesso (RBAC), o comportamento de cada módulo (`membership`, `hpc`, `publications`, `audit`), as máquinas de estado e o roadmap incremental.

---

## 1. Perfis de Usuário e Matriz RBAC

| Papel (`role`) | Quem é | Permissões Principais |
| :--- | :--- | :--- |
| **`ADMIN`** | Sysadmins do LPS / Cluster HPC (`cluster`) | CRUD total em todos os módulos; aprovar/rejeitar `PREG`; provisionar/bloquear/desbloquear/revogar contas HPC e VPN; rodar reconciliação de drift; gerenciar catálogos (institutos, grupos, agências); gerenciar API Keys; consultar toda a auditoria. |
| **`PROFESSOR`** | Docentes / Líderes de Grupo / Orientadores | Submeter `PREG` para novos alunos/pesquisadores; aprovar/rejeitar `PREG` de seus orientandos; consultar e estender `end_date` de vínculos de seus orientandos; solicitar provisionamento HPC/VPN; CRUD completo em publicações/teses em que seja autor ou orientador. |
| **`MEMBER`** | Alunos (IC, MSc, PhD), pós-docs, pesquisadores, técnicos | Editar próprios dados complementares (e-mail secundário, ORCID, Lattes, GitHub, foto); consultar próprios vínculos, status da conta HPC e status da VPN; criar/editar rascunhos de publicações/teses em que seja autor; exportar próprio BibTeX/CV. |
| **`SERVICE`** | Integrações automatizadas (`datacenter` / `play`, CLI `lps-member`, crons) | Acesso por `X-API-Key` com escopos granulares (`read`, `write`, `provision`, `sync`, `admin`). |
| **`PUBLIC`** | Visitantes sem login (opcional, configurável) | Leitura somente de endpoints públicos: `GET /api/v1/public/publications` (`PUBLISHED`/`DEFENDED`) e `GET /api/v1/public/research-groups`. |

---

## 2. Especificações por Módulo (Bounded Context)

### 2.1 Módulo `membership` — Pessoas, Vínculos e Pré-Registro (`PREG`)

- **M-01 (Cadastro de Membros):** Registrar e buscar pessoas com `preferred_username` canônico (`first.lastname`), nome completo, nome de exibição em publicações, e-mail institucional/secundário, identificadores acadêmicos (`orcid`, `lattes_url`, `github_username`, `cern_person_id` opcional), sala no laboratório e status ativo.
- **M-02 (Catálogos de Referência):** Manter cadastros normalizados de `institutes` (UFRJ-COPPE, UFRJ-Poli, CERN, LIP), `research_groups` (ATLAS, ALICE, LHCb, Sonar/Radar, IA) e `funding_agencies` (CNPq, CAPES, FAPERJ, RENAFAE, Finep).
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

### 2.2 Módulo `hpc` — Contas do Cluster HPC (Caloba) e Credenciais OpenVPN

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

### 2.3 Módulo `publications` — Artigos, Conferências e Teses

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

### 2.4 Módulo `audit` — Auditoria Imutável e Autenticação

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
| **Fase 0** | `context/` + `docs/references/` | Especificações, arquitetura modular, banco, CLI, UI e plano de testes aprovados. |
| **Fase 1** | `backend/` Modular + PostgreSQL 16 + Alembic | Compose (`postgres` + `backend`), módulos `membership`, `hpc` (DB + mock adapters), `publications` (com BibTeX) e `audit`, auth JWT + API Key, RBAC e suíte `pytest` passando. |
| **Fase 2** | `api/` SDK + CLI `lps-member` + Adaptadores Reais | Pacote `membership_api`, CLI Typer/Rich, integração real com `openvpn_api` (`vpn-server`), `auth-server` (HPC Caloba), SMTP e comando de reconciliação de drift. |
| **Fase 3** | `frontend/` Portal Web Plotly Dash | Interface multi-página inspirada no GLANCE conforme [`UI_DESIGN.md`](UI_DESIGN.md) e [`FRONTEND.md`](FRONTEND.md), consumindo `backend/` 100% via `membership_api`. |
