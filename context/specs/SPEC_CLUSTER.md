# SPEC — Módulo `cluster` (Contas HPC — Caloba: OpenLDAP, MIT Kerberos e SLURM)

Especificação funcional do gerenciamento de contas computacionais do cluster HPC do LPS (atualmente **Caloba**, preparado para múltiplos clusters via `cluster_name`).

---

## 1. Arquitetura de Integração (`auth-server`)

O gerenciamento de contas HPC exige atomicidade entre **OpenLDAP** (`posixAccount`, `uidNumber`, `gidNumber`, grupos POSIX) e **MIT Kerberos** (`<user>@LPS.UFRJ.BR`, senhas, `allow_tix` lock/unlock).

- **Modo Produção (`PROVIDERS_MODE=live`):**
  - Toda operação de escrita/administração comunica-se via REST com a **`auth_api`** (serviço FastAPI no repositório `authenticator` rodando localmente na `auth-server` `146.164.147.3`, que executa `ldapi:///` SASL EXTERNAL + `kadmin.local` sob lock exclusivo, protegida por `X-API-Key` + UFW).
  - Leituras auxiliares ou autenticação direta de login podem opcionalmente utilizar o cliente Python **`ldap3`** configurado em **Admin → Integrações** ([`SPEC_ADMIN.md`](SPEC_ADMIN.md)).
  - **Nunca** abre `kadmind` (`749/tcp`) nem distribui keytab de admin Kerberos fora da `auth-server`.
- **Modo Demo / Offline (`PROVIDERS_MODE=mock`):**
  - Utiliza `MockClusterProvider` com alocação sequencial de `uidNumber` (`>= 10200`) e divergências propositais de drift ([`../MOCK_DATA.md`](../MOCK_DATA.md)).

---

## 2. Requisitos Funcionais

### CL-01 — Registro e Ciclo de Vida de Contas HPC (`hpc_accounts`)
- Campos: `member_id`, `cluster_name` (padrão `caloba`), `username` (`first.lastname`), `uid_number` (`>= 10000`), `gid_number`, `posix_groups` (`JSONB`, ex.: `["lps", "atlas"]`), `kerberos_principal` (`<user>@LPS.UFRJ.BR`), `home_dir` (`/home/<user>`), `slurm_account`, `status`, `expires_at`, `last_synced_at`, `sync_error`.
- **Máquina de Estados:**
  - `PENDING` → `ACTIVE` (provisionada na `auth-server`)
  - `ACTIVE` ↔ `LOCKED` (bloqueio administrativo/suspensão via `-allow_tix`)
  - `ACTIVE` → `EXPIRED` (vínculo acadêmico encerrado ou `expires_at` vencida)
  - `ACTIVE | LOCKED | EXPIRED` → `REVOKED` (desligamento definitivo)

### CL-02 — Operações Suportadas
- **`provision`:** cria usuário no OpenLDAP + principal no Kerberos (via `auth_api`), gera senha temporária efêmera, grava metadados `ACTIVE` (nunca salva senha no banco!) e opcionalmente dispara e-mail de boas-vindas via `cluster@lps.ufrj.br`.
- **`update-groups`:** adiciona/remove grupos POSIX (`lps`, `atlas`, `alice`, `lhcb`, `sonar`, `ai`) e `slurm_account`.
- **`reset-password`:** gera nova senha temporária efêmera (exibida 1 vez no modal ou enviada por e-mail).
- **`lock` / `unlock`:** bloqueia/desbloqueia login Kerberos/SSH preservando `/home/<user>` e arquivos no storage.
- **`revoke`:** revoga acesso definitivamente com registro obrigatório de motivo em `audit_logs`.

### CL-03 — Propagação de Expiração por Evento de Domínio
- Ao receber `EnrollmentEndDateChanged` / `EnrollmentEnded` do módulo `membership`:
  - Recalcula `expires_at` para a maior `end_date` entre vínculos `ACTIVE` do membro.
  - Se não restar vínculo `ACTIVE`, sinaliza a conta para revisão/expiração e notifica os administradores.

### CL-04 — Detecção de Drift e Reconciliação (`reconcile`)
- Compara `hpc_accounts` no PostgreSQL com o inventário vivo da `auth-server` (via `auth_api` / `ldap3`).
- Classifica divergências sem exclusão automática destrutiva:
  - `ORPHAN_IN_LDAP` (existe na `auth-server`, não existe no `membership`)
  - `MISSING_IN_LDAP` (está `ACTIVE` no `membership`, ausente na `auth-server`)
  - `STATUS_MISMATCH` (ex.: `LOCKED` no banco mas ativo no Kerberos/LDAP)
  - `EXPIRED_ENROLLMENT_STILL_ACTIVE` (vínculo acadêmico encerrado mas conta HPC ainda `ACTIVE`).
- Todas as execuções ficam registradas em `provisioning_jobs`.
