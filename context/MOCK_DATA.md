# SPEC de Banco de Teste, Seed Determinístico e Provedores Mock (`MOCK_DATA.md`)

Este documento especifica o **Modo Demo / Teste Offline** do **LPS Membership**, permitindo subir `postgres + backend + frontend` localmente em segundos — **sem acesso à rede do LPS (`146.164.147.x`), OpenLDAP, MIT Kerberos, OpenVPN ou SMTP** — com um banco pré-populado determinístico e adaptadores mock interativos para testar todas as telas Dash, rotas REST e comandos da CLI imediatamente.

---

## 1. Ativação e Travas de Segurança (Guardrails)

O modo de demonstração/desenvolvimento é controlado por variáveis de ambiente no `backend/`:

| Variável | Produção (`prod`) | Modo Demo / Offline (`dev`) | Efeito |
| :--- | :--- | :--- | :--- |
| `APP_ENV` | `prod` | `dev` ou `demo` | Controla guardrails e badge visual na Topbar do Dash (`DEMO / MOCK`) |
| `PROVIDERS_MODE` | `live` | `mock` | Seleciona adaptadores reais (`auth_api`, `openvpn_api`, SMTP) ou simulados em memória |
| `SEED_DEMO_DATA` | `false` | `true` | Executa o seeder idempotente (`backend/app/core/seed_demo.py`) após `alembic upgrade head` |

### Trava Anti-Acidente (Obrigatória no `backend/app/core/config.py`)
- Se `APP_ENV == "prod"` **E** (`PROVIDERS_MODE == "mock"` **OU** `SEED_DEMO_DATA == True`): a aplicação **DEVE falhar imediatamente na inicialização (`RuntimeError`)**, impedindo qualquer risco de dados fictícios ou mocks em produção.
- O endpoint auxiliar `GET /api/v1/dev/outbox` só é registrado quando `APP_ENV != "prod"` e `PROVIDERS_MODE == "mock"`.

### Comandos Previstos (`Makefile`)
```bash
make demo-up      # Sobe postgres + backend (PROVIDERS_MODE=mock, SEED_DEMO_DATA=true) + frontend
make demo-reset   # Limpa o banco de teste, roda migrações Alembic e repopula o dataset determinístico
```

---

## 2. Comportamento dos Provedores Mock (`PROVIDERS_MODE=mock`)

Os provedores mock implementam exatamente os mesmos `Protocol`s hexagonais (`modules/hpc/domain/ports.py`) dos adaptadores reais, mantendo estado mutável em memória (ou tabela auxiliar de teste) durante a sessão:

| Provedor Mock | Porta Implementada | Comportamento Interativo |
| :--- | :--- | :--- |
| **`MockHPCProvider`** | `HPCProviderPort` *(simula `auth_api` — OpenLDAP + Kerberos)* | • Inicializa espelhando os registros `ACTIVE`/`LOCKED` do seed + **2 divergências propositais de drift** (`ORPHAN_IN_LDAP`: usuário `legado.externo` `uid=10088` presente só no LDAP simulado; e `STATUS_MISMATCH`: `rodrigo.alves` `ACTIVE` no LDAP simulado mas `LOCKED` no banco).<br>• `create_account`: aloca próximo `uidNumber` (`>= 10200`), retorna senha temporária aleatória (16 chars) e marca conta ativa.<br>• `lock` / `unlock` / `revoke` / `reset_password`: atualiza estado em memória e retorna resultado estruturado sem precisar da `auth-server`. |
| **`MockVPNProvider`** | `VPNProviderPort` *(simula `openvpn_api`)* | • Inicializa espelhando `vpn_credentials` do seed + **1 certificado órfão** (`ORPHAN_IN_VPN`: `visitante.antigo`) para aparecer no relatório de drift.<br>• `issue` e `recreate`: geram senha aleatória real (16 chars) e um perfil `.ovpn` sintético com cabeçalho `# MOCK DEMO PROFILE — NOT FOR PRODUCTION` pronto para download no modal do Dash e pela CLI.<br>• `revoke`: marca o certificado como `REVOKED` em memória. |
| **`MockMailerProvider`** | `MailerPort` *(simula SMTP `cluster@lps.ufrj.br`)* | • Não abre conexão SMTP externa.<br>• Armazena cada e-mail enviado (remetente, destinatário, assunto, corpo texto/HTML e nomes de anexos `.ovpn`) em memória, consultável via `GET /api/v1/dev/outbox` para validação visual do conteúdo de boas-vindas e alertas de expiração. |

---

## 3. Credenciais Fixas do Ambiente Demo (100% Fictícias)

| Perfil RBAC | Usuário | Senha | E-mail | Uso em Testes Manuais |
| :--- | :--- | :--- | :--- | :--- |
| **`ADMIN`** | `admin` | `admin123` | `admin@lps.demo.ufrj.br` | Acesso irrestrito: aprovar PREG, provisionar HPC/VPN, rodar drift, ver `/audit` |
| **`PROFESSOR`** | `prof.silva` | `prof123` | `prof.silva@lps.demo.ufrj.br` | Aprovar PREG de orientandos, estender vínculos, gerenciar publicações do grupo `atlas` |
| **`MEMBER`** | `aluno.costa` | `member123` | `aluno.costa@lps.demo.ufrj.br` | Editar próprio perfil, consultar própria conta HPC/VPN, cadastrar rascunho de artigo |

- **API Key fixa de desenvolvimento** (para testar `lps-member` CLI e Swagger `/docs`):
  - Token bruto: `lps_dev_demo_key_0000000000000001` (escopos: `["read", "write", "provision", "sync", "admin"]`; persistida apenas como hash SHA-256 em `api_keys`).

---

## 4. Dataset Determinístico Pré-Populado (Zero PII Real)

Todos os registros utilizam **UUIDs determinísticos** (`uuid.uuid5(NAMESPACE_LPS_DEMO, "<chave>")`) para que reexecuções do seeder sejam 100% idempotentes.

### 4.1 Catálogos Base e Títulos
- **Institutos (4):** `UFRJ-COPPE`, `UFRJ-Poli`, `CERN`, `LIP-Lisboa`.
- **Grupos de Pesquisa (5):** `atlas` (POSIX `atlas`), `alice` (POSIX `alice`), `lhcb` (POSIX `lhcb`), `sonar` (POSIX `sonar`), `ai` (POSIX `ai`).
- **Agências de Fomento (4):** `CNPq`, `CAPES`, `FAPERJ`, `RENAFAE`.
- **Títulos (`titles`, 8 registros — acadêmicos e customizados):**
  - `GRADUANDO` (`Graduando`, `ACADEMIC_DEGREE`), `ENG` (`Engenheiro / Bacharel`, `ACADEMIC_DEGREE`), `MSC` (`Mestre (M.Sc.)`, `ACADEMIC_DEGREE`), `PHD` (`Doutor (Ph.D. / D.Sc.)`, `ACADEMIC_DEGREE`), `POSTDOC` (`Pós-Doutor`, `ACADEMIC_DEGREE`), `PROF_TITULAR` (`Professor Titular`, `FACULTY_RANK`), `PROF_ASSOC` (`Professor Associado`, `FACULTY_RANK`), `ENG_SR` (`Engenheiro de Software Sênior`, **`CUSTOM`** — demonstrando customização!).
  - Exemplo em `member_titles`: `prof.silva` possui `PHD` + `PROF_TITULAR` (`is_primary=true`); `aluno.costa` possui `ENG` + `MSC` (`is_primary=true`).

### 4.2 Membros (14) e Vínculos (`enrollments`, 18 registros)

| # | `preferred_username` | Categoria (`role_type`) | Grupo | Orientador | Status Vínculo | HPC (`caloba`) | VPN | Cenário Coberto na UI |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| 1 | `prof.silva` | `PROFESSOR` | `atlas` | — | `ACTIVE` (sem fim) | `ACTIVE` (`10101`) | `VALID` | Login `PROFESSOR`, orientador principal |
| 2 | `prof.mendes` | `PROFESSOR` | `alice` | — | `ACTIVE` (sem fim) | `ACTIVE` (`10102`) | `VALID` | Orientador `alice` |
| 3 | `prof.oliveira` | `PROFESSOR` | `sonar` | — | `ACTIVE` (sem fim) | `ACTIVE` (`10103`) | `VALID` | Orientador `sonar` / `ai` |
| 4 | `aluno.costa` | `PHD_STUDENT` | `atlas` | `prof.silva` | `ACTIVE` (+ histórico MSc `ENDED` + IC `ENDED`) | `ACTIVE` (`10110`) | `VALID` (`issued=2`) | Login `MEMBER`, linha do tempo multi-vínculo |
| 5 | `ana.ferreira` | `PHD_STUDENT` | `atlas` | `prof.silva` | `ACTIVE` (**expira em +25 dias**) | `ACTIVE` (`10111`) | `VALID` | Alerta de vínculo expirando na Home |
| 6 | `bruno.lima` | `PHD_STUDENT` | `alice` | `prof.mendes` | `ACTIVE` | `ACTIVE` (`10112`) | `VALID` (`issued=3`) | Histórico de múltiplas rotações VPN |
| 7 | `camila.rocha` | `PHD_STUDENT` | `lhcb` | `prof.silva` | `ACTIVE` (**expira em +45 dias**) | `ACTIVE` (`10113`) | `VALID` | Segundo alerta de vínculo expirando |
| 8 | `diego.santos` | `MASTER_STUDENT` | `atlas` | `prof.silva` | `ACTIVE` (+ histórico IC `ENDED`) | `ACTIVE` (`10114`) | *(sem VPN)* | Pronto para testar botão **Emitir VPN** |
| 9 | `elena.martins` | `MASTER_STUDENT` | `ai` | `prof.oliveira` | `ACTIVE` | *(sem HPC)* | *(sem VPN)* | Pronto para testar **Provisionar HPC + VPN** |
| 10 | `rodrigo.alves` | `MASTER_STUDENT` | `sonar` | `prof.oliveira` | `ACTIVE` | `LOCKED` (`10115`) | `VALID` | Conta bloqueada + drift `STATUS_MISMATCH` |
| 11 | `fernanda.dias` | `UNDERGRAD_IC` | `ai` | `prof.oliveira` | `ACTIVE` | `ACTIVE` (`10116`) | `VALID` | Aluna de IC ativa com bolsa CNPq |
| 12 | `gabriel.nunes` | `UNDERGRAD_IC` | `alice` | `prof.mendes` | `ENDED` (egresso) | `EXPIRED` (`10117`) | `REVOKED` | Egresso completo (offboarding concluído) |
| 13 | `helena.ribeiro` | `POSTDOC` | `atlas` | `prof.silva` | `ACTIVE` (`CERN`, `cern_person_id=900101`) | `ACTIVE` (`10118`) | `VALID` | Pós-doc com vínculo CERN |
| 14 | `igor.teixeira` | `TECHNICIAN` | `atlas` | — | `ACTIVE` | `ACTIVE` (`10119`) | `VALID` | Técnico/engenheiro de infraestrutura |

### 4.3 Pré-Registros `PREG` (4 registros)
1. **`PENDING` (Solicitante `prof.silva`):** candidata `juliana.castro` (`MASTER_STUDENT`, `atlas`, `CNPq`, `needs_hpc_account=true`, `needs_vpn=true`) — pronta para testar **Aprovar & Provisionar** de ponta a ponta.
2. **`PENDING` (Solicitante `prof.mendes`):** candidato `lucas.pereira` (`UNDERGRAD_IC`, `alice`, `FAPERJ`, `needs_hpc_account=true`, `needs_vpn=false`) — pronto para testar **Rejeitar com justificativa** ou aprovar apenas HPC.
3. **`APPROVED` (Histórico):** `diego.santos` aprovado por `admin`.
4. **`REJECTED` (Histórico):** `teste.incompleto` rejeitado por `prof.silva` com motivo `"Falta definir período da bolsa e grupo de pesquisa"`.

### 4.4 Projetos, Reformulações, Bolsas e Pagamentos (`projects` + `billing`)
- **4 Projetos Multi-Fonte (`projects` + `project_funding_sources`):**
  1. `LPS-MEND-2026` (*Projeto Integrado P&D — 2 Fontes*, coord. `prof.silva`, `ACTIVE`) com **2 fontes** (`Petrobras — Conta 27.570` + `EMBRAPII — Conta 27.814`, 4 parcelas anuais, rubricas de Equipamentos/Consultoria/DOA/CIP, vagas de Bolsas + 1 vaga CLT com `Plano 2` e encargos `80.071%`, complementação multi-fonte) e **1 Reformulação (`amendment_number=1`)** que fez **conversão + split** (`R`) e adicionou cotas usando `Resto`.
  2. `LPS-ALICE-2026` (*ALICE Detector Readout & Calibration*, coord. `prof.mendes`, CNPq, `R$ 220.000,00`, `ACTIVE`).
  3. `LPS-SONAR-2026` (*Processamento Acústico Submarino*, coord. `prof.oliveira`, COPPETEC, `R$ 310.000,00`, `ACTIVE`).
  4. `LPS-AI-2026` (*Cluster Telemetry & Foundation Models*, coord. `prof.oliveira`, FAPERJ, `R$ 180.000,00`, `ACTIVE`).
- **Membros em Múltiplos Projetos (`project_members`):**
  - `aluno.costa` atua simultaneamente em `LPS-MEND-2026` (`STUDENT`, 60%) e `LPS-AI-2026` (`DEVELOPER`, 40%); `prof.silva` coordena `LPS-MEND-2026` e colabora em `LPS-AI-2026`.
- **5 Modalidades de Bolsa + 2 Planos CLT (`scholarship_types` + `clt_benefit_plans`):** `BOLSA_IC`, `BOLSA_MESTRADO`, `BOLSA_DOUTORADO`, `BOLSA_POS_DOC`, `BOLSA_DOUTOR_II` + `PLANO_1` (com VT) e `PLANO_2` (sem VT).
- **8 Vagas RH (`hr_positions`) + Atribuições (`hr_assignments`) cobrindo TODOS os casos:**
  - **Substituição real na mesma vaga (`MEND-19`, 24 cotas):** `aluno.costa` consumiu **12 cotas** (`PAID`, congeladas) e saiu (`SUBSTITUTION`) → `diego.santos` assumiu as **12 cotas restantes** (`ACTIVE`, encadeado via `replaced_by_assignment_id`)!
  - **Vaga aberta aguardando indicação (`MEND-08`):** `status = AWAITING_NOMINEE` (pronta para alocar um aluno na UI!).
  - **Vaga com pedido em andamento (`MEND-09`):** `status = REQUESTED` (`handler_note = "Pedido realizado (Secretaria)"`).
  - **Complementação multi-fonte:** `prof.silva` recebe bolsa base na fonte `27.570` + complementação na fonte `27.814` (`complements_position_id`).
  - **Vaga CLT (`MEND-20`, 40h):** com `Valor HH`, encargos `80.071%`, `Plano 2` e progressão anual Ano 1..4.
  - **Split/Conversão por reformulação (`CFF-34R` + `CFF-36R`):** derivadas via `hr_position_lineage` de uma vaga cancelada.
- **Livro-Razão Mensal (`hr_payments` + `budget_expenses`):** ~36 lançamentos distribuídos em 6 competências (`PAID`, `APPROVED`, `PLANNED`) + **1 estorno (`REVERSAL`)** + 4 despesas de Equipamentos/Consultoria.
- **Integrações Pré-Configuradas (`integration_configs` em modo Mock):** registros iniciais para `ldap`, `kerberos_api`, `openvpn_api` e `smtp_google` (`cluster@lps.ufrj.br`) prontos para testar os botões `[Testar Conexão]` na aba `/admin/integrations`.
- **Histórico de E-mails (`email_dispatches`):** 3 disparos de exemplo (1 broadcast de grupo `ATLAS`, 1 comunicado de projeto e 1 boas-vindas VPN+HPC).

### 4.5 Publicações e Teses (12 registros)
- **3 Artigos em Periódicos (`JOURNAL_ARTICLE`):** 2 `PUBLISHED` (com DOI fictício `10.9999/lps.2025.001` e `10.9999/lps.2026.002`, sendo 1 com coautor externo `Dr. Alex External — CERN`), 1 `SUBMITTED`.
- **3 Artigos em Conferências (`CONFERENCE_PAPER`):** CHEP (2025, `PUBLISHED`), IEEE (2026, `ACCEPTED`), SBrT (2026, `INTERNAL_REVIEW`).
- **4 Teses / Dissertações / TCCs:**
  - `THESIS_PHD` (`DEFENDED`, `aluno.costa` / orientador `prof.silva`, `PEE/COPPE`, banca preenchida, link Pantheon fictício).
  - `THESIS_PHD` (`DRAFT`, `ana.ferreira` / orientador `prof.silva`).
  - `THESIS_MSC` (`DEFENDED`, `diego.santos` / orientador `prof.silva` + coorientadora `helena.ribeiro`, `PEE/COPPE`).
  - `THESIS_TCC` (`DEFENDED`, `gabriel.nunes` / orientador `prof.mendes`, `DEL/Poli`).
- **1 Nota Técnica (`TECHNICAL_NOTE`):** `PUBLISHED` (manual de operação do cluster HPC Caloba).
- **1 Software (`SOFTWARE`):** `PUBLISHED` (pacote open-source do grupo `ai` com `repo_url`).

### 4.6 Trilha de Auditoria (`audit_logs`, ~15 registros iniciais)
- Eventos distribuídos nos últimos 30 dias cobrindo `CREATE`, `UPDATE`, `APPROVE`, `REJECT`, `PROVISION`, `LOCK` e `REVOKE`, com `before_json` e `after_json` populados (e zero segredos) para testar filtros e diff visual na tela `/audit`.

---

## 5. Roteiro Rápido de Validação Manual na Interface (Modo Demo)

Com `make demo-up` rodando, o avaliador consegue validar **100% do fluxo em 5 minutos**:
1. **Login como `admin` (`admin123`):** confirmar badge `DEMO / MOCK`, KPIs preenchidos, gráficos Plotly na Home e alerta de 2 vínculos expirando (`ana.ferreira`, `camila.rocha`).
2. **Busca Global na Home:** digitar `atlas` ou `costa` e navegar direto para `/membership/members/aluno.costa`, conferindo as 5 abas (incluindo linha do tempo IC → MSc → PhD e BibTeX do autor).
3. **Aprovar `PREG` (`/membership/preg`):** aprovar `juliana.castro` com HPC + VPN marcados → verificar criação imediata de membro + conta HPC + VPN + registro no `GET /api/v1/dev/outbox`.
4. **Emitir / Recriar VPN (`/hpc/vpn`):** emitir VPN para `diego.santos` → testar modal com senha aleatória efêmera + download de `diego.santos.ovpn`.
5. **Reconciliar Drift (`/hpc/accounts`):** clicar em **Executar Reconciliação de Drift** → confirmar detecção das 3 divergências propositais (`legado.externo`, `rodrigo.alves`, `visitante.antigo`).
6. **Projetos, Substituição de Bolsa & Billing (`/projects` e `/billing`):** abrir `LPS-ATLAS-2026`, inspecionar o histórico de substituição `aluno.costa (12 cotas) → diego.santos (12 cotas restantes)` em `ATLAS-PHD-01`, revisar o aditivo nº 1, simular a folha mensal em `/billing/payroll` e exportar o CSV de prestação de contas.
7. **Enviar E-mail (`/communications` ou botão `✉️ Enviar E-mail`):** selecionar grupo `ATLAS` + projeto `LPS-MEND-2026`, clicar em **Visualizar Destinatários**, enviar comunicado e conferir o registro em `email_dispatches` e `/api/v1/dev/outbox`.
8. **Admin — Integrações & Auditoria (`/admin/integrations` e `/admin/audit`):** abrir os 4 cards (`LDAP`, `Kerberos/Auth API`, `OpenVPN`, `Google SMTP`), clicar em **[Testar Conexão]**, salvar uma edição não-sensível e conferir o log sanitizado (sem segredos) no `/admin/audit`.
9. **Publicações & BibTeX (`/publications`):** filtrar por `THESIS_PHD`, criar nova publicação vinculada a projeto e baixar `.bib` e `.csv`.
10. **RBAC:** sair, entrar como `prof.silva` (`prof123`) e depois `aluno.costa` (`member123`) confirmando que `/admin/integrations` e `/admin/audit` retornam `403` e que `prof.silva` não pode enviar e-mail para `Todos os Membros Ativos`.
