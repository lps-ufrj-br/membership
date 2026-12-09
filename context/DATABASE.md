# Database Design & Schema Specification (`DATABASE.md`)

**LPS Membership** uses **PostgreSQL 16** with **SQLAlchemy 2.0** typed ORM mappings and **Alembic** versioned migrations. The schema is normalized to **3NF**, eliminating redundant person/publication fields (applying the lessons from *ATLAS Publication Tracking System* and *ALICE Membership*).

---

## 1. Entity-Relationship Diagram

```mermaid
erDiagram
    institutes ||--o{ enrollments : hosts
    research_groups ||--o{ enrollments : organizes
    funding_agencies ||--o{ enrollments : funds
    members ||--o{ enrollments : holds
    members ||--o{ enrollments : advises
    members ||--o{ pre_registrations : requests_or_reviews
    members ||--o| caloba_accounts : owns
    members ||--o{ vpn_credentials : owns
    members ||--o{ provisioning_jobs : targets
    members ||--o| users_auth : authenticates_as
    users_auth ||--o{ api_keys : owns
    users_auth ||--o{ audit_logs : performs
    research_groups ||--o{ publications : produces
    publications ||--o{ publication_authors : credited_to
    members ||--o{ publication_authors : authors

    members {
        uuid id PK
        string preferred_username UK
        string first_name
        string last_name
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

    caloba_accounts {
        uuid id PK
        uuid member_id FK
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

## 2. Table Specifications

All UUID primary keys use `UUID` (`gen_random_uuid()` / Python `uuid.uuid4`), and all timestamps use `TIMESTAMPTZ` in UTC (`DEFAULT now()`).

### 2.1 Reference Catalogs

#### `institutes`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Surrogate ID |
| `short_name` | `VARCHAR(64)` | `UNIQUE NOT NULL` | e.g., `UFRJ-COPPE`, `UFRJ-Poli`, `CERN`, `LIP` |
| `full_name` | `VARCHAR(255)` | `NOT NULL` | Full official institution name |
| `country` | `VARCHAR(64)` | `NOT NULL DEFAULT 'Brazil'` | Country |
| `city` | `VARCHAR(128)` | `NULL` | City |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Soft archival |

#### `research_groups`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Surrogate ID |
| `slug` | `VARCHAR(64)` | `UNIQUE NOT NULL` | e.g., `atlas`, `alice`, `lhcb`, `sonar`, `ai` |
| `name` | `VARCHAR(160)` | `NOT NULL` | Display name |
| `description` | `TEXT` | `NULL` | Optional scope |
| `default_posix_group` | `VARCHAR(64)` | `NULL` | Default Caloba POSIX group for members |

#### `funding_agencies`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Surrogate ID |
| `acronym` | `VARCHAR(32)` | `UNIQUE NOT NULL` | e.g., `CNPq`, `CAPES`, `FAPERJ`, `RENAFAE`, `Finep` |
| `name` | `VARCHAR(255)` | `NOT NULL` | Full agency name |

---

### 2.2 Membership Context

#### `members`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Surrogate ID |
| `preferred_username` | `VARCHAR(64)` | `UNIQUE NOT NULL`, `CHECK (preferred_username ~ '^[a-z][a-z0-9_-]*\.[a-z][a-z0-9_-]*$')` | Canonical `first.lastname` used across Caloba & VPN |
| `first_name` | `VARCHAR(120)` | `NOT NULL` | Given name |
| `last_name` | `VARCHAR(120)` | `NOT NULL` | Family name |
| `display_name` | `VARCHAR(255)` | `NOT NULL` | Preferred full name for author lists |
| `email_primary` | `VARCHAR(255)` | `UNIQUE NOT NULL` | Institutional / primary email |
| `email_secondary` | `VARCHAR(255)` | `NULL` | Personal / fallback email |
| `orcid` | `VARCHAR(32)` | `UNIQUE NULL` | Normalized `0000-0000-0000-000X` |
| `lattes_url` | `VARCHAR(255)` | `NULL` | CNPq Lattes profile URL |
| `github_username` | `VARCHAR(64)` | `NULL` | GitHub handle |
| `cern_person_id` | `INTEGER` | `UNIQUE NULL` | Optional CERN Foundation person ID |
| `phone` | `VARCHAR(64)` | `NULL` | Optional phone |
| `office_room` | `VARCHAR(64)` | `NULL` | Lab room (e.g., `H-219`, `I-248`) |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Computed/cached active status |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Creation UTC timestamp |
| `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Last update UTC timestamp |

#### `enrollments`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Surrogate ID |
| `member_id` | `UUID` | `FK -> members(id) ON DELETE RESTRICT NOT NULL` | Person |
| `institute_id` | `UUID` | `FK -> institutes(id) NOT NULL` | Home/host institute |
| `research_group_id` | `UUID` | `FK -> research_groups(id) NULL` | Lab group / experiment |
| `funding_agency_id` | `UUID` | `FK -> funding_agencies(id) NULL` | Scholarship / grant source |
| `advisor_id` | `UUID` | `FK -> members(id) NULL` | Primary advisor (professor) |
| `co_advisor_id` | `UUID` | `FK -> members(id) NULL` | Optional co-advisor |
| `role_type` | `VARCHAR(32)` | `NOT NULL` | `UNDERGRAD_IC \| MASTER_STUDENT \| PHD_STUDENT \| POSTDOC \| PROFESSOR \| RESEARCHER \| TECHNICIAN \| EXTERNAL_COLLABORATOR` |
| `program` | `VARCHAR(120)` | `NULL` | e.g., `PEE/COPPE`, `DEL/Poli`, `IF/UFRJ` |
| `start_date` | `DATE` | `NOT NULL` | Enrollment start |
| `end_date` | `DATE` | `NULL`, `CHECK (end_date IS NULL OR end_date >= start_date)` | Enrollment end (nullable for permanent faculty) |
| `status` | `VARCHAR(16)` | `NOT NULL DEFAULT 'ACTIVE'` | `ACTIVE \| ENDED \| SUSPENDED` |
| `notes` | `TEXT` | `NULL` | Administrative notes |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Timestamps |

- **Partial Unique Index:** `UNIQUE (member_id, institute_id, research_group_id, role_type) WHERE status = 'ACTIVE'` (prevents duplicate concurrent identical enrollments).
- **Indexes:** `(member_id, status)`, `(advisor_id)`, `(end_date) WHERE status = 'ACTIVE'`.

#### `pre_registrations`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Surrogate ID |
| `requested_by_id` | `UUID` | `FK -> members(id) NULL` | Professor/admin submitting PREG (nullable if self-registered) |
| `status` | `VARCHAR(16)` | `NOT NULL DEFAULT 'PENDING'` | `PENDING \| APPROVED \| REJECTED` |
| `payload_json` | `JSONB` | `NOT NULL` | Pydantic-validated `PregPayload` (member fields, enrollment, `needs_caloba_account`, `needs_vpn`, `caloba_groups`) |
| `reviewed_by_id` | `UUID` | `FK -> members(id) NULL` | Approver/rejector |
| `reviewed_at` | `TIMESTAMPTZ` | `NULL` | Review timestamp |
| `rejection_reason` | `TEXT` | `NULL` | Required when `status = 'REJECTED'` |
| `created_member_id` | `UUID` | `FK -> members(id) NULL` | Linked member created upon approval |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL` | Submission timestamp |

---

### 2.3 Accounts Context (Caloba & OpenVPN)

#### `caloba_accounts`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Surrogate ID |
| `member_id` | `UUID` | `FK -> members(id) NOT NULL` | Owner |
| `username` | `VARCHAR(64)` | `UNIQUE NOT NULL` | POSIX/LDAP `uid` (`first.lastname`) |
| `uid_number` | `INTEGER` | `UNIQUE NULL` | LDAP `uidNumber` (`>= 10000`) |
| `gid_number` | `INTEGER` | `NULL` | Primary POSIX `gidNumber` |
| `posix_groups` | `JSONB` | `NOT NULL DEFAULT '[]'` | List of supplementary POSIX groups (`["lps", "atlas"]`) |
| `kerberos_principal` | `VARCHAR(128)` | `UNIQUE NULL` | e.g., `maria.silva@LPS.UFRJ.BR` |
| `home_dir` | `VARCHAR(255)` | `NOT NULL` | e.g., `/home/maria.silva` |
| `slurm_account` | `VARCHAR(64)` | `NULL` | SLURM accounting group |
| `status` | `VARCHAR(16)` | `NOT NULL DEFAULT 'PENDING'` | `PENDING \| ACTIVE \| LOCKED \| EXPIRED \| REVOKED` |
| `expires_at` | `DATE` | `NULL` | Synced from max active enrollment `end_date` |
| `last_synced_at` | `TIMESTAMPTZ` | `NULL` | Last verified sync against `auth-server` |
| `sync_error` | `TEXT` | `NULL` | Last provisioning/sync failure message |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Timestamps |

- **Partial Unique Index:** `UNIQUE (member_id) WHERE status IN ('PENDING', 'ACTIVE', 'LOCKED')`.

#### `vpn_credentials`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Surrogate ID |
| `member_id` | `UUID` | `FK -> members(id) NOT NULL` | Owner |
| `vpn_username` | `VARCHAR(64)` | `UNIQUE NOT NULL` | OpenVPN Common Name (`first.lastname`) |
| `cert_status` | `VARCHAR(16)` | `NOT NULL DEFAULT 'PENDING'` | `PENDING \| VALID \| REVOKED \| EXPIRED` |
| `valid_from` | `TIMESTAMPTZ` | `NULL` | Certificate `notBefore` from `openvpn_api` |
| `valid_until` | `TIMESTAMPTZ` | `NULL` | Certificate `notAfter` from `openvpn_api` |
| `issued_count` | `INTEGER` | `NOT NULL DEFAULT 0` | Incremented on each initial issue or `recreate` |
| `last_synced_at` | `TIMESTAMPTZ` | `NULL` | Last verified sync against `vpn-server` |
| `revoked_at` | `TIMESTAMPTZ` | `NULL` | Revocation timestamp |
| `revocation_reason` | `TEXT` | `NULL` | Reason for revocation |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Timestamps |

#### `provisioning_jobs`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Surrogate ID |
| `member_id` | `UUID` | `FK -> members(id) NULL` | Target member (nullable for global `RECONCILE_DRIFT`) |
| `job_type` | `VARCHAR(32)` | `NOT NULL` | `CREATE_CALOBA \| UPDATE_CALOBA \| LOCK_CALOBA \| UNLOCK_CALOBA \| REVOKE_CALOBA \| ISSUE_VPN \| RECREATE_VPN \| REVOKE_VPN \| RECONCILE_DRIFT` |
| `status` | `VARCHAR(16)` | `NOT NULL DEFAULT 'QUEUED'` | `QUEUED \| RUNNING \| SUCCEEDED \| FAILED` |
| `request_payload` | `JSONB` | `NOT NULL DEFAULT '{}'` | Redacted input parameters (never secrets) |
| `result_payload` | `JSONB` | `NULL` | Non-secret execution summary |
| `error_message` | `TEXT` | `NULL` | Failure details |
| `triggered_by_user_id` | `UUID` | `FK -> users_auth(id) NULL` | Actor |
| `created_at` / `finished_at` | `TIMESTAMPTZ` | `NOT NULL / NULL` | Execution timeline |

---

### 2.4 Publications Context

#### `publications`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Surrogate ID |
| `work_type` | `VARCHAR(32)` | `NOT NULL` | `JOURNAL_ARTICLE \| CONFERENCE_PAPER \| THESIS_TCC \| THESIS_MSC \| THESIS_PHD \| TECHNICAL_NOTE \| BOOK_CHAPTER \| DATASET \| SOFTWARE` |
| `title` | `TEXT` | `NOT NULL` | Full title |
| `short_title` | `VARCHAR(128)` | `NULL` | Short internal identifier |
| `abstract` | `TEXT` | `NULL` | Abstract / summary |
| `status` | `VARCHAR(24)` | `NOT NULL DEFAULT 'DRAFT'` | `DRAFT \| INTERNAL_REVIEW \| SUBMITTED \| ACCEPTED \| PUBLISHED \| DEFENDED \| WITHDRAWN` |
| `year` | `INTEGER` | `NOT NULL CHECK (year BETWEEN 1950 AND 2100)` | Publication / defense year |
| `publication_date` | `DATE` | `NULL` | Exact publication or defense date |
| `doi` | `VARCHAR(255)` | `NULL` | Normalized lowercase DOI (partial unique index on `LOWER(doi)`) |
| `arxiv_id` | `VARCHAR(64)` | `NULL` | Normalized arXiv ID (partial unique index on `LOWER(arxiv_id)`) |
| `cds_id` | `VARCHAR(64)` | `NULL` | CERN Document Server ID (optional) |
| `url` | `VARCHAR(512)` | `NULL` | Canonical external URL |
| `repo_url` | `VARCHAR(512)` | `NULL` | Git repository / artifact URL |
| `research_group_id` | `UUID` | `FK -> research_groups(id) NULL` | Associated LPS group |
| `keywords` | `JSONB` | `NOT NULL DEFAULT '[]'` | List of tags/keywords |
| `venue_details` | `JSONB` | `NOT NULL DEFAULT '{}'` | Pydantic-validated subtype metadata (journal / conference / thesis / note) |
| `created_at` / `updated_at` | `TIMESTAMPTZ` | `NOT NULL` | Timestamps |

#### `publication_authors`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Surrogate ID |
| `publication_id` | `UUID` | `FK -> publications(id) ON DELETE CASCADE NOT NULL` | Parent work |
| `member_id` | `UUID` | `FK -> members(id) ON DELETE RESTRICT NULL` | Internal LPS author (NULL for external co-author) |
| `external_name` | `VARCHAR(255)` | `NULL` | External co-author display name (required if `member_id IS NULL`) |
| `external_affiliation` | `VARCHAR(255)` | `NULL` | External affiliation |
| `external_orcid` | `VARCHAR(32)` | `NULL` | External ORCID |
| `author_order` | `INTEGER` | `NOT NULL CHECK (author_order >= 1)` | Display order on paper/thesis |
| `role` | `VARCHAR(24)` | `NOT NULL DEFAULT 'CO_AUTHOR'` | `FIRST_AUTHOR \| CORRESPONDING \| CO_AUTHOR \| ADVISOR \| CO_ADVISOR \| COMMITTEE` |
| `is_lps_affiliated` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Whether authored under LPS/UFRJ affiliation |

- **Constraints:**
  - `UNIQUE (publication_id, author_order)`
  - `CHECK (member_id IS NOT NULL OR external_name IS NOT NULL)`

---

### 2.5 Auth & Audit Context

#### `users_auth`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Surrogate ID |
| `member_id` | `UUID` | `FK -> members(id) UNIQUE NULL` | Linked member profile (nullable for bootstrap `admin`) |
| `username` | `VARCHAR(64)` | `UNIQUE NOT NULL` | Login username (`first.lastname` or `admin`) |
| `email` | `VARCHAR(255)` | `UNIQUE NOT NULL` | Login email |
| `password_hash` | `VARCHAR(255)` | `NULL` | Argon2id hash (nullable if LDAP-only auth) |
| `auth_provider` | `VARCHAR(16)` | `NOT NULL DEFAULT 'LOCAL'` | `LOCAL \| LDAP` |
| `role` | `VARCHAR(16)` | `NOT NULL DEFAULT 'MEMBER'` | `ADMIN \| PROFESSOR \| MEMBER` |
| `is_active` | `BOOLEAN` | `NOT NULL DEFAULT TRUE` | Account enabled flag |
| `last_login_at` | `TIMESTAMPTZ` | `NULL` | Last login timestamp |

#### `api_keys`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `UUID` | `PK` | Surrogate ID |
| `user_id` | `UUID` | `FK -> users_auth(id) ON DELETE CASCADE NOT NULL` | Owner |
| `name` | `VARCHAR(120)` | `NOT NULL` | Human label (e.g., `datacenter-play`, `cli-jodafons`) |
| `key_prefix` | `VARCHAR(16)` | `NOT NULL` | First 8 chars for identification |
| `key_hash` | `CHAR(64)` | `UNIQUE NOT NULL` | SHA-256 hex digest of raw token |
| `scopes` | `JSONB` | `NOT NULL DEFAULT '["read"]'` | `["read", "write", "provision", "admin"]` |
| `expires_at` | `TIMESTAMPTZ` | `NULL` | Optional expiration |
| `revoked_at` | `TIMESTAMPTZ` | `NULL` | Revocation timestamp |
| `last_used_at` | `TIMESTAMPTZ` | `NULL` | Telemetry |

#### `audit_logs`
| Column | Type | Constraints | Description |
| :--- | :--- | :--- | :--- |
| `id` | `BIGSERIAL` | `PK` | Monotonic audit ID |
| `created_at` | `TIMESTAMPTZ` | `NOT NULL DEFAULT now()` | Event timestamp |
| `actor_user_id` | `UUID` | `FK -> users_auth(id) NULL` | Authenticated actor |
| `actor_label` | `VARCHAR(120)` | `NOT NULL` | Username or service key label |
| `source` | `VARCHAR(16)` | `NOT NULL` | `web \| cli \| sync \| system` |
| `entity_type` | `VARCHAR(64)` | `NOT NULL` | e.g., `member`, `enrollment`, `caloba_account`, `vpn_credential`, `publication` |
| `entity_id` | `VARCHAR(64)` | `NOT NULL` | Stringified UUID |
| `action` | `VARCHAR(32)` | `NOT NULL` | `CREATE \| UPDATE \| DELETE \| APPROVE \| REJECT \| PROVISION \| REVOKE \| LOCK \| UNLOCK` |
| `before_json` | `JSONB` | `NULL` | Redacted snapshot before change |
| `after_json` | `JSONB` | `NULL` | Redacted snapshot after change |

---

## 3. Migration & Backup Policy

- **Alembic Only:** Every schema modification is authored via `alembic revision --autogenerate -m "..."` and reviewed before merging. Both `upgrade()` and `downgrade()` MUST be implemented and tested.
- **Seed Data:** Idempotent seed command (`lps-member` / backend CLI) populates default LPS catalogs (`UFRJ-COPPE`, `UFRJ-Poli`, `CERN`, `CNPq`, `CAPES`, `FAPERJ`, `ATLAS`, `ALICE`, `LHCb`) and bootstrap `ADMIN` account.
- **Backups:** Daily `pg_dump -Fc` to `/mnt/market_place/backups/membership/` with SHA-256 checksums and retention rotation.
