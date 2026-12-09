# SPEC — Módulo `membership` (Pessoas, Títulos, Vínculos e `PREG`)

Especificação funcional do domínio **Membership** do **LPS / UFRJ**, inspirado diretamente no **ALICE / ATLAS GLANCE Membership** (*CHEP 2023*).

---

## 1. Escopo

Gerencia a identidade única de cada pessoa vinculada ao LPS, seus **títulos acadêmicos ou customizados**, catálogos institucionais, histórico completo de vínculos acadêmicos/profissionais (`enrollments`) e o fluxo de aprovação de novos ingressantes (**Pré-Registro — `PREG`**).

---

## 2. Requisitos Funcionais

### M-01 — Cadastro de Membros (`members`)
- Cada pessoa possui um registro único (SSOT) identificado por `id` (UUID) e `preferred_username` canônico no formato minúsculo **`first.lastname`** (`^[a-z][a-z0-9_-]*\.[a-z][a-z0-9_-]*$`).
- Campos: `first_name`, `last_name`, `display_name`, `email_primary` (único), `email_secondary`, `orcid` (único opcional), `lattes_url`, `github_username`, `cern_person_id` (opcional), `education_summary` (formação), `phone`, `office_room`, `is_active`.
- **RBAC:** `ADMIN` cria/edita qualquer campo; `MEMBER` edita apenas próprios campos complementares (`email_secondary`, `orcid`, `lattes_url`, `github_username`, `phone`).

### M-02 — Catálogos de Referência
- **`institutes`:** UFRJ-COPPE, UFRJ-Poli, IF/UFRJ, EQ/UFRJ, CERN, LIP-Lisboa, etc.
- **`research_groups`:** `atlas`, `alice`, `lhcb`, `sonar`, `ai`, etc., cada um com `default_posix_group`.
- **`funding_agencies`:** Petrobras, EMBRAPII, COPPETEC, CNPq, CAPES, FAPERJ, RENAFAE, Finep.

### M-03 — Títulos Acadêmicos e Customizáveis (`titles` + `member_titles`)
- Catálogo configurável por `ADMIN` (sem enum rígido!), cobrindo tanto a titulação acadêmica quanto os níveis de RH/bolsa usados nos projetos COPPETEC/Petrobras/EMBRAPII:
  - Exemplos padrão: `Nível Médio / Graduação`, `Graduado / Engenheiro`, `Mestre (M.Sc.)`, `Recém Mestre`, `Doutor (Ph.D. / D.Sc.)`, `Recém Doutor`, `Doutor I`, `Doutor II`, `Pós-Doutor`, `Prof. Júnior`, `Prof. Pleno`, `Prof. Sênior`, `Professor Adjunto`, `Professor Associado`, `Professor Titular` + qualquer título **`CUSTOM`**.
- **Associação N:N (`member_titles`):** alunos e professores podem acumular múltiplos títulos (`institution`, `awarded_date`, `notes`) com no máximo 1 título principal (`is_primary = true`) exibido no cabeçalho do perfil e nos relatórios.

### M-04 — Histórico de Vínculos (`enrollments`)
- Registra toda a trajetória do membro no laboratório (ex.: IC → Mestrado → Doutorado → Pós-Doc → Professor) sem sobrescrever vínculos passados.
- `role_type`: `UNDERGRAD_IC`, `MASTER_STUDENT`, `PHD_STUDENT`, `POSTDOC`, `PROFESSOR`, `RESEARCHER`, `TECHNICIAN`, `EXTERNAL_COLLABORATOR`.
- Campos: `institute_id`, `research_group_id`, `funding_agency_id`, `program` (ex.: `PEE/COPPE`, `DEL/Poli`), `advisor_id`, `co_advisor_id`, `start_date`, `end_date`, `status` (`ACTIVE | ENDED | SUSPENDED`).
- **Invariantes:**
  - `end_date >= start_date` quando preenchida.
  - Proibido ter dois vínculos `ACTIVE` simultâneos com mesma combinação `(member_id, institute_id, research_group_id, role_type)`.
- **Eventos de Domínio:**
  - `EnrollmentEndDateChanged` / `EnrollmentEnded` → notifica `hpc` (atualiza expiração da conta Cluster / alerta revogação VPN) e `projects` (sinaliza revisão de bolsas ativas).

### M-05 — Pré-Registro (`pre_registrations` / `PREG`)
- Fluxo inspirado no `PREG` do ATLAS/ALICE GLANCE:
  1. `PROFESSOR` ou `ADMIN` submete `PREG` contendo dados pessoais, vínculo inicial, orientador, título inicial, projeto opcional e flags de acesso (`needs_cluster_account`, `needs_vpn`, `cluster_groups`).
  2. Estado inicial: `PENDING`.
  3. **Aprovação (`APPROVED`):** cria atomicamente `Member` + `Enrollment` (+ `member_titles` / `project_members` se informados), grava `audit_logs` e dispara o evento `PregApproved` para provisionar Cluster HPC e/ou VPN e enviar e-mail de boas-vindas.
  4. **Rejeição (`REJECTED`):** exige `rejection_reason` obrigatório e notifica o solicitante.

### M-06 — Diretório, Busca e Exportação
- Busca textual (nome, username, e-mail, ORCID) e filtros por `is_active`, `role_type`, `title_id`, `research_group_id`, `institute_id`, `project_id`, `advisor_id`, `has_cluster`, `has_vpn`.
- Exportação em JSON e CSV + atalho direto para **Enviar E-mail** aos membros filtrados (integração com [`SPEC_COMMUNICATIONS.md`](SPEC_COMMUNICATIONS.md)).
