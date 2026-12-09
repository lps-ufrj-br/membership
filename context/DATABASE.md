# Especificação de Banco de Dados (`DATABASE.md`)

O **LPS Membership** utiliza **PostgreSQL 16** com **SQLAlchemy 2.0** (mapeamento tipado) e migrações versionadas via **Alembic**. O modelo é normalizado em **3FN**, eliminando redundâncias de dados pessoais e publicações (seguindo as lições de *ATLAS Publication Tracking* e *ALICE Membership*).

---

## 1. Diagrama Entidade-Relacionamento (ER)

```mermaid
erDiagram
    institutes ||--o{ enrollments : abriga
    research_groups ||--o{ enrollments : organiza
    funding_agencies ||--o{ enrollments : financia
    members ||--o{ enrollments : possui
    members ||--o{ enrollments : orienta
    members ||--o{ pre_registrations : solicita_ou_revisa
    members ||--o{ hpc_accounts : possui
    members ||--o{ vpn_credentials : possui
    members ||--o{ provisioning_jobs : alvo
    members ||--o| users_auth : autentica_como
    users_auth ||--o{ api_keys : possui
    users_auth ||--o{ audit_logs : executa
    research_groups ||--o{ publications : produz
    publications ||--o{ publication_authors : creditado_a
    members ||--o{ publication_authors : assina

    members {
        uuid id PK
        string preferred_username UK
        string first_name
        string last_name
        string display_name
        string email_primary UK
        string orcid UK
        boolean is_active
    }

    enrollments {
        uuid id PK
        uuid member_id FK
        uuid institute_id FK
        uuid research_group_id FK
        uuid funding_agency_id FK
        uuid advisor_id FK
        string role_type
        date start_date
        date end_date
        string status
    }

    pre_registrations {
        uuid id PK
        uuid requested_by_id FK
        uuid reviewed_by_id FK
        uuid created_member_id FK
        string status
        jsonb payload_json
    }

    hpc_accounts {
        uuid id PK
        uuid member_id FK
        string cluster_name
        string username UK
        int uid_number UK
        int gid_number
        string status
        date expires_at
    }

    vpn_credentials {
        uuid id PK
        uuid member_id FK
        string vpn_username UK
        string cert_status
        int issued_count
        timestamp valid_until
    }

    publications {
        uuid id PK
        string work_type
        string title
        string status
        int year
        string doi UK
        string arxiv_id UK
        jsonb venue_details
    }

    publication_authors {
        uuid id PK
        uuid publication_id FK
        uuid member_id FK
        int author_order
        string role
        string external_name
    }

    audit_logs {
        bigint id PK
        timestamp created_at
        uuid actor_user_id FK
        string source
        string entity_type
        string entity_id
        string action
        jsonb before_json
        jsonb after_json
    }
```

---

## 2. Especificação das Tabelas por Módulo

Todas as chaves primárias UUID usam `UUID` (`gen_random_uuid()` / Python `uuid.uuid4`), e timestamps usam `TIMESTAMPTZ` em UTC (`DEFAULT now()`).

### 2.1 Módulo `membership` — Catálogos de Referência

#### `institutes`
| Coluna | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identificador único |
| `short_name` | `VARCHAR(64)` | `UNIQUE NOT NULL` | Ex.: `UFRJ-COPPE`, `UFRJ-Poli`, `CERN`, `LIP` |
| `full_name` | `VARCHAR(255)` | `NOT NULL` | Nome oficial da instituição |
| `country` | `VARCHAR(64)` | `NOT NULL DEFAULT 'Brazil'` | País |
| `city` | `VARCHAR(128)` | `NULL` | Cidade |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Arquivamento lógico |

#### `research_groups`
| Coluna | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identificador único |
| `slug` | `VARCHAR(64)` | `UNIQUE NOT NULL` | Ex.: `atlas`, `alice`, `lhcb`, `sonar`, `ai` |
| `name` | `VARCHAR(160)` | `NOT NULL` | Nome de exibição |
| `description` | `TEXT` | `NULL` | Descrição da linha de pesquisa |
| `default_posix_group` | `VARCHAR(64)` | `NULL` | Grupo POSIX padrão no cluster HPC |

#### `funding_agencies`
| Coluna | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identificador único |
| `acronym` | `VARCHAR(32)` | `UNIQUE NOT NULL` | Ex.: `CNPq`, `CAPES`, `FAPERJ`, `RENAFAE`, `Finep` |
| `name` | `VARCHAR(255)` | `NOT NULL` | Nome completo da agência |

---

### 2.2 Módulo `membership` — Membros, Vínculos e `PREG`

#### `members`
| Coluna | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identificador único |
| `preferred_username` | `VARCHAR(64)` | `UNIQUE NOT NULL`, `CHECK (preferred_username ~ '^[a-z][a-z0-9_-]*\.[a-z][a-z0-9_-]*$')` | Username canônico `first.lastname` usado em HPC e VPN |
| `first_name` | `VARCHAR(120)` | `NOT NULL` | Primeiro nome |
| `last_name` | `VARCHAR(120)` | `NOT NULL` | Sobrenome |
| `display_name` | `VARCHAR(255)` | `NOT NULL` | Nome completo para citação/exibição |
| `email_primary` | `VARCHAR(255)` | `UNIQUE NOT NULL` | E-mail institucional/principal |
| `email_secondary` | `VARCHAR(255)` | `NULL` | E-mail pessoal/secundário |
| `orcid` | `VARCHAR(32)` | `UNIQUE NULL` | ORCID normalizado (`0000-0000-0000-000X`) |
| `lattes_url` | `VARCHAR(255)` | `NULL` | Link do currículo Lattes |
| `github_username` | `VARCHAR(64)` | `NULL` | Usuário GitHub |
| `cern_person_id` | `INTEGER` | `UNIQUE NULL` | ID opcional no CERN Foundation |
| `phone` | `VARCHAR(64)` | `NULL` | Telefone opcional |
| `office_room` | `VARCHAR(64)` | `NULL` | Sala no laboratório (ex.: `H-219`, `I-248`) |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Indica se possui vínculo ativo |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Auditoria temporal |

#### `enrollments` (Histórico de Vínculos)
| Coluna | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identificador único |
| `member_id` | `UUID` | `FK -> members(id) ON DELETE RESTRICT NOT NULL` | Pessoa |
| `institute_id` | `UUID` | `FK -> institutes(id) NOT NULL` | Instituto |
| `research_group_id` | `UUID` | `FK -> research_groups(id) NULL` | Grupo/Experimento |
| `funding_agency_id` | `UUID` | `FK -> funding_agencies(id) NULL` | Agência de bolsa/fomento |
| `advisor_id` | `UUID` | `FK -> members(id) NULL` | Orientador principal |
| `co_advisor_id` | `UUID` | `FK -> members(id) NULL` | Coorientador opcional |
| `role_type` | `VARCHAR(32)` | `NOT NULL` | `UNDERGRAD_IC \| MASTER_STUDENT \| PHD_STUDENT \| POSTDOC \| PROFESSOR \| RESEARCHER \| TECHNICIAN \| EXTERNAL_COLLABORATOR` |
| `program` | `VARCHAR(120)` | `NULL` | Ex.: `PEE/COPPE`, `DEL/Poli`, `IF/UFRJ` |
| `start_date` | `DATE` | `NOT NULL` | Data de início |
| `end_date` | `DATE` | `NULL`, `CHECK (end_date IS NULL OR end_date >= start_date)` | Data prevista/efetiva de término |
| `status` | `VARCHAR(16)` | `NOT NULL DEFAULT 'ACTIVE'` | `ACTIVE \| ENDED \| SUSPENDED` |
| `notes` | `TEXT` | `NULL` | Observações administrativas |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Timestamps |

- **Índice Único Parcial:** `UNIQUE (member_id, institute_id, research_group_id, role_type) WHERE status = 'ACTIVE'`.
- **Índices:** `(member_id, status)`, `(advisor_id)`, `(end_date) WHERE status = 'ACTIVE'`.

#### `pre_registrations` (Fluxo `PREG`)
| Coluna | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identificador único |
| `requested_by_id` | `UUID` | `FK -> members(id) NULL` | Professor/admin solicitante |
| `status` | `VARCHAR(16)` | `NOT NULL DEFAULT 'PENDING'` | `PENDING \| APPROVED \| REJECTED` |
| `payload_json` | `JSONB` | `NOT NULL` | `PregPayload` validado por Pydantic (membro, vínculo, `needs_hpc_account`, `needs_vpn`, `hpc_groups`) |
| `reviewed_by_id` | `UUID` | `FK -> members(id) NULL` | Revisor |
| `reviewed_at` | `TIMESTAMPTZ` | `NULL` | Data da decisão |
| `rejection_reason` | `TEXT` | `NULL` | Obrigatório se `status = 'REJECTED'` |
| `created_member_id` | `UUID` | `FK -> members(id) NULL` | Membro criado após aprovação |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Data da solicitação |

---

### 2.3 Módulo `hpc` — Contas do Cluster HPC (Caloba) e OpenVPN

#### `hpc_accounts`
| Coluna | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identificador único |
| `member_id` | `UUID` | `FK -> members(id) NOT NULL` | Titular |
| `cluster_name` | `VARCHAR(64)` | `NOT NULL DEFAULT 'caloba'` | Nome do cluster HPC (`caloba`, etc.) |
| `username` | `VARCHAR(64)` | `NOT NULL` | `uid` POSIX/LDAP (`first.lastname`) |
| `uid_number` | `INTEGER` | `NULL` | `uidNumber` no OpenLDAP (`>= 10000`) |
| `gid_number` | `INTEGER` | `NULL` | `gidNumber` primário |
| `posix_groups` | `JSONB` | `NOT NULL DEFAULT '[]'` | Grupos POSIX suplementares (ex.: `["lps", "atlas"]`) |
| `kerberos_principal` | `VARCHAR(128)` | `UNIQUE NULL` | Ex.: `maria.silva@LPS.UFRJ.BR` |
| `home_dir` | `VARCHAR(255)` | `NOT NULL` | Ex.: `/home/maria.silva` |
| `slurm_account` | `VARCHAR(64)` | `NULL` | Conta de accounting SLURM |
| `status` | `VARCHAR(16)` | `NOT NULL DEFAULT 'PENDING'` | `PENDING \| ACTIVE \| LOCKED \| EXPIRED \| REVOKED` |
| `expires_at` | `DATE` | `NULL` | Sincronizada com a maior `end_date` ativa |
| `last_synced_at` | `TIMESTAMPTZ` | `NULL` | Última sincronização com `auth-server` |
| `sync_error` | `TEXT` | `NULL` | Último erro de provisionamento/sync |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Timestamps |

- **Restrições:** `UNIQUE (cluster_name, username)`, `UNIQUE (cluster_name, uid_number)` (quando não nulo) e `UNIQUE (member_id, cluster_name) WHERE status IN ('PENDING', 'ACTIVE', 'LOCKED')`.

#### `vpn_credentials`
| Coluna | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identificador único |
| `member_id` | `UUID` | `FK -> members(id) NOT NULL` | Titular |
| `vpn_username` | `VARCHAR(64)` | `UNIQUE NOT NULL` | Common Name na OpenVPN (`first.lastname`) |
| `cert_status` | `VARCHAR(16)` | `NOT NULL DEFAULT 'PENDING'` | `PENDING \| VALID \| REVOKED \| EXPIRED` |
| `valid_from` | `TIMESTAMPTZ` | `NULL` | Início de validade do certificado |
| `valid_until` | `TIMESTAMPTZ` | `NULL` | Expiração do certificado |
| `issued_count` | `INTEGER` | `NOT NULL DEFAULT 0` | Total de emissões/recriações |
| `last_synced_at` | `TIMESTAMPTZ` | `NULL` | Último sync com `vpn-server` (`openvpn_api`) |
| `revoked_at` | `TIMESTAMPTZ` | `NULL` | Data de revogação |
| `revocation_reason` | `TEXT` | `NULL` | Motivo da revogação |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Timestamps |

#### `provisioning_jobs`
| Coluna | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identificador único |
| `member_id` | `UUID` | `FK -> members(id) NULL` | Membro alvo (nulo para `RECONCILE_DRIFT` global) |
| `job_type` | `VARCHAR(32)` | `NOT NULL` | `CREATE_HPC \| UPDATE_HPC \| LOCK_HPC \| UNLOCK_HPC \| REVOKE_HPC \| ISSUE_VPN \| RECREATE_VPN \| REVOKE_VPN \| RECONCILE_DRIFT` |
| `status` | `VARCHAR(16)` | `NOT NULL DEFAULT 'QUEUED'` | `QUEUED \| RUNNING \| SUCCEEDED \| FAILED` |
| `request_payload` | `JSONB` | `NOT NULL DEFAULT '{}'` | Parâmetros sanitizados (nunca segredos) |
| `result_payload` | `JSONB` | `NULL` | Resumo sem segredos |
| `error_message` | `TEXT` | `NULL` | Erro detalhado |
| `triggered_by_user_id` | `UUID` | `FK -> users_auth(id) NULL` | Ator |
| `created_at` / `finished_at` | `TIMESTAMPTZ` | `NOT NULL / NULL` | Linha do tempo |

---

### 2.4 Módulo `publications` — Artigos, Conferências e Teses

#### `publications`
| Coluna | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identificador único |
| `work_type` | `VARCHAR(32)` | `NOT NULL` | `JOURNAL_ARTICLE \| CONFERENCE_PAPER \| THESIS_TCC \| THESIS_MSC \| THESIS_PHD \| TECHNICAL_NOTE \| BOOK_CHAPTER \| DATASET \| SOFTWARE` |
| `title` | `TEXT` | `NOT NULL` | Título completo |
| `short_title` | `VARCHAR(128)` | `NULL` | Título curto interno |
| `abstract` | `TEXT` | `NULL` | Resumo / Abstract |
| `status` | `VARCHAR(24)` | `NOT NULL DEFAULT 'DRAFT'` | `DRAFT \| INTERNAL_REVIEW \| SUBMITTED \| ACCEPTED \| PUBLISHED \| DEFENDED \| WITHDRAWN` |
| `year` | `INTEGER` | `NOT NULL CHECK (year BETWEEN 1950 AND 2100)` | Ano de publicação ou defesa |
| `publication_date` | `DATE` | `NULL` | Data exata de publicação/defesa |
| `doi` | `VARCHAR(255)` | `NULL` | DOI normalizado (índice único parcial em `LOWER(doi)`) |
| `arxiv_id` | `VARCHAR(64)` | `NULL` | arXiv ID normalizado (índice único parcial em `LOWER(arxiv_id)`) |
| `cds_id` | `VARCHAR(64)` | `NULL` | ID opcional no CERN Document Server |
| `url` | `VARCHAR(512)` | `NULL` | Link canônico |
| `repo_url` | `VARCHAR(512)` | `NULL` | Repositório Git / código associado |
| `research_group_id` | `UUID` | `FK -> research_groups(id) NULL` | Grupo do LPS |
| `keywords` | `JSONB` | `NOT NULL DEFAULT '[]'` | Lista de palavras-chave |
| `venue_details` | `JSONB` | `NOT NULL DEFAULT '{}'` | Metadados validados via Pydantic discriminado por `work_type` |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Timestamps |

#### `publication_authors`
| Coluna | Tipo | Restrições | Descrição |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Identificador único |
| `publication_id` | `UUID` | `FK -> publications(id) ON DELETE CASCADE NOT NULL` | Trabalho |
| `member_id` | `UUID` | `FK -> members(id) ON DELETE RESTRICT NULL` | Autor interno do LPS (nulo se externo) |
| `external_name` | `VARCHAR(255)` | `NULL` | Nome do coautor externo (obrigatório se `member_id IS NULL`) |
| `external_affiliation` | `VARCHAR(255)` | `NULL` | Instituição do coautor externo |
| `external_orcid` | `VARCHAR(32)` | `NULL` | ORCID externo |
| `author_order` | `INTEGER` | `NOT NULL CHECK (author_order >= 1)` | Ordem na lista de autores |
| `role` | `VARCHAR(24)` | `NOT NULL DEFAULT 'CO_AUTHOR'` | `FIRST_AUTHOR \| CORRESPONDING \| CO_AUTHOR \| ADVISOR \| CO_ADVISOR \| COMMITTEE` |
| `is_lps_affiliated` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Indica se assinou com afiliação LPS/UFRJ |

- **Restrições:** `UNIQUE (publication_id, author_order)` e `CHECK (member_id IS NOT NULL OR external_name IS NOT NULL)`.

---

### 2.5 Módulo `audit` — Autenticação, API Keys e Auditoria

- **`users_auth`**: `id`, `member_id` (FK unique nullable), `username` (unique), `email` (unique), `password_hash` (Argon2id), `auth_provider` (`LOCAL | LDAP`), `role` (`ADMIN | PROFESSOR | MEMBER`), `is_active`, `last_login_at`.
- **`api_keys`**: `id`, `user_id` (FK), `name`, `key_prefix`, `key_hash` (`CHAR(64)` SHA-256 unique), `scopes` (`JSONB`), `expires_at`, `revoked_at`, `last_used_at`.
- **`audit_logs`**: `id` (`BIGSERIAL PK`), `created_at`, `actor_user_id`, `actor_label`, `source` (`web | cli | sync | system`), `entity_type`, `entity_id`, `action`, `before_json` (`JSONB`), `after_json` (`JSONB`).

---

## 3. Migrações, Seed e Backup

- **Alembic Obrigatório:** toda alteração de schema entra via `alembic revision` com `upgrade()` e `downgrade()` testados.
- **Seed Idempotente:** popula catálogos padrão do LPS (`UFRJ-COPPE`, `UFRJ-Poli`, `CERN`, `CNPq`, `CAPES`, `FAPERJ`, `ATLAS`, `ALICE`, `LHCb`) e conta `admin` inicial.
- **Backups:** `pg_dump -Fc` diário em `/mnt/market_place/backups/membership/` com checksum SHA-256.
