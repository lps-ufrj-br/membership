# Índice Mestre de Especificações (`SPECS.md`)

As especificações funcionais do **LPS Membership** são divididas em documentos dedicados por módulo em [`specs/`](specs/), garantindo foco, manutenibilidade e evolução independente.

---

## 1. Catálogo de SPECs por Módulo

| Módulo | Especificação Dedicada | Escopo Resumido |
| :--- | :--- | :--- |
| **`membership`** | [`specs/SPEC_MEMBERSHIP.md`](specs/SPEC_MEMBERSHIP.md) | Membros (`first.lastname`), **Títulos** acadêmicos/customizáveis, catálogos, histórico de vínculos (`enrollments`) e fluxo **`PREG`**. |
| **`projects`** | [`specs/SPEC_PROJECTS.md`](specs/SPEC_PROJECTS.md) | Projetos **multi-fonte** (contas COPPETEC ex. `27.570`/`27.814`), parcelas anuais, orçamento por rubricas (Equipamentos, Serviços, Diárias, DOA/CIP), equipes N:N, **Vagas RH (Bolsas + CLT)**, workflow (`Aguardando nome → Pedido → Implementada`) e **Reformulações** (substituição, split, conversão, sobra, complementação). |
| **`billing`** | [`specs/SPEC_BILLING.md`](specs/SPEC_BILLING.md) | Livro-razão mensal incremental (`hr_payments` + `budget_expenses`), imutabilidade de parcelas `PAID`, estornos (`REVERSAL`), controle `Contratado × Consumido × Empenhado × Resto`, cotas e prestação de contas (CSV/XLSX/JSON). |
| **`cluster` (`hpc`)** | [`specs/SPEC_CLUSTER.md`](specs/SPEC_CLUSTER.md) | Contas HPC (Caloba: OpenLDAP + MIT Kerberos + SLURM via `auth_api`), ciclo de vida, grupos POSIX, propagação de expiração e drift. |
| **`vpn` (`hpc`)** | [`specs/SPEC_VPN.md`](specs/SPEC_VPN.md) | Credenciais OpenVPN via `openvpn_api` (`vpn-server`), senha aleatória obrigatória, emissão/recriação/revogação, exibição única `.ovpn` e drift. |
| **`publications`** | [`specs/SPEC_PUBLICATIONS.md`](specs/SPEC_PUBLICATIONS.md) | Artigos em periódicos, conferências, teses/dissertações/TCCs, notas técnicas, software/datasets, autoria ordenada (internos + externos), vínculo com projetos, deduplicação DOI/arXiv e exportação BibTeX/CSV. |
| **`communications`** | [`specs/SPEC_COMMUNICATIONS.md`](specs/SPEC_COMMUNICATIONS.md) | Envio de e-mails via **`cluster@lps.ufrj.br` (Google SMTP)**, botão **"Enviar E-mail"** com seleção de público (Todos, Grupos, Projetos, Categorias/Títulos, Individuais), preview de destinatários, BCC e histórico `email_dispatches`. |
| **`admin` (`audit`)** | [`specs/SPEC_ADMIN.md`](specs/SPEC_ADMIN.md) | Aba **Admin**: configuração cifrada e teste de conexão dos endpoints (**LDAP**, **Kerberos / `auth_api`**, **OpenVPN**, **Google E-mail**), gestão de usuários/API Keys e auditoria imutável (`audit_logs`). |

---

## 2. Matriz Consolidada de Permissões (RBAC)

| Funcionalidade | `ADMIN` | `PROFESSOR` | `MEMBER` | `SERVICE` | `PUBLIC` |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Membros, Títulos, Vínculos | CRUD total | Lê tudo; estende orientandos | Edita próprios contatos/IDs | Escopo API Key | — |
| Pré-Registros (`PREG`) | Submete, aprova, rejeita | Submete; aprova/rejeita orientandos | — | Escopo `write` | — |
| Projetos, Bolsas/CLT, Reformulações | CRUD total | Gerencia projetos que coordena | Lê próprios projetos/bolsas | Escopo `write` | — |
| `billing` (Folha, Estornos, Prestação) | CRUD total | Consulta/exporta seus projetos | Lê próprias parcelas | Escopo `read` | — |
| Cluster HPC & OpenVPN | Provisiona, bloqueia, revoga, drift | Consulta orientandos | Consulta própria conta/VPN | Escopo `provision` | — |
| Publicações & Teses | CRUD total | CRUD (autor/orientador) | CRUD rascunhos (autor) | Escopo `read/write` | Lê `PUBLISHED`/`DEFENDED` |
| Enviar E-mail (`communications`) | Qualquer público (incl. Todos) | Seus grupos, projetos e orientandos | — | Escopo `write` | — |
| **Admin → Endpoints & Auditoria** | **Total** | — | — | — | — |

---

## 3. Requisitos Não-Funcionais

| Categoria | Requisito |
| :--- | :--- |
| **Desempenho** | Listagens paginadas (`<= 100` registros) com latência `< 200 ms` p95 no PostgreSQL 16. |
| **Precisão & Integridade** | Valores monetários e cotas em `Decimal`/`NUMERIC`; constraints FK/UNIQUE/CHECK direto no PostgreSQL. |
| **Segurança de Segredos** | Zero senhas de usuários HPC/VPN ou `.ovpn` no banco; segredos de integrações (`integration_configs`) cifrados com Fernet (`SETTINGS_ENCRYPTION_KEY`) e write-only na UI/API. |
| **Deploy** | `docker compose up -d` em Debian 13 (Trixie) com healthchecks em `postgres`, `backend` e `frontend`. |
| **Observabilidade** | Logs JSON estruturados no `backend/` com `request_id`, ator, rota, status HTTP e duração; `/health` e `/ready`. |

---

## 4. Roadmap de Entregas (IID)

| Fase | Escopo | Critério de Conclusão |
| :--- | :--- | :--- |
| **Fase 0** | `context/` (8 SPECs modulares) + `docs/references/` + `docs/mockups/` | Documentação completa, validada e sincronizada. |
| **Fase 1** | `backend/` Modular + PostgreSQL 16 + Alembic + Seed Demo | Compose (`postgres` + `backend`), todos os módulos + `integration_configs` cifrada + `email_dispatches` + `seed_demo.py` + `pytest` passando. |
| **Fase 2** | `api/` SDK (`membership_api`) + CLI `lps-member` + Adaptadores Reais | SDK + CLI completos, `auth_api`, `openvpn_api`, Google SMTP (`cluster@lps.ufrj.br`) e reconciliação de drift. |
| **Fase 3** | `frontend/` Portal Web Plotly Dash (Core + Projetos + Comunicações + Admin) | Interface GLANCE multi-página com Dashboard, Membros/Títulos, PREG, Projetos/RH, HPC/VPN, Publicações, **Enviar E-mail** e **Admin → Endpoints & Auditoria**. |
| **Fase 4** | `frontend/` Módulo `Billing` Avançado & Proposta Orçamentária | Folha mensal interativa, burn-rate por fonte, assistente de reformulação (`Split`/`Convert`/`Sobra`) e exportação XLSX/CSV de prestação de contas. |
