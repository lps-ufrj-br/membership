# SPEC — Módulo `communications` (Envio de E-mails, Seleção de Público e Notificações)

Especificação funcional do serviço de **Comunicação e Envio de E-mails Institucionais** via conta **`cluster@lps.ufrj.br`** (Google Workspace SMTP), cobrindo tanto comunicados manuais disparados pela interface quanto notificações automáticas de onboarding/alertas.

---

## 1. Escopo

Oferece um botão **"✉️ Enviar E-mail"** integrado ao portal (Home, Diretório de Membros, Ficha de Projeto e aba dedicada `/communications`) com caixa de texto, título (assunto) e **seleção flexível de destinatários** (todos, grupos de pesquisa, projetos, categorias/títulos ou indivíduos), sempre com preview dos destinatários e registro em auditoria.

---

## 2. Requisitos Funcionais

### CM-01 — Seleção Flexível de Destinatários (Target Audience Resolver)
O remetente (`ADMIN` ou `PROFESSOR`) pode compor o público-alvo combinando **um ou mais critérios** (união deduplicada automaticamente por `email_primary`, ignorando membros sem e-mail ou inativos salvo se explicitamente marcados):
- **`all_active`**: Todos os membros ativos do LPS *(exclusivo `ADMIN`)*.
- **`research_group_ids`**: Membros ativos de um ou mais grupos de pesquisa (ex.: `ATLAS`, `ALICE`, `LHCb`, `Sonar`, `IA`).
- **`project_ids`**: Equipe ativa de um ou mais projetos (ex.: `LPS-MEND-2026`, `27.570`, `27.814`) — *`PROFESSOR` pode enviar aos projetos que coordena*.
- **`role_types` / `title_ids`**: Filtro por categoria ou título (ex.: todos os `PROFESSOR`, todos os `PHD_STUDENT`, todos os bolsistas ativos com `has_active_scholarship=true`).
- **`include_member_ids` / `exclude_member_ids`**: Inclusão de pessoas individuais específicas e exclusão pontual antes do envio.

### CM-02 — Preview de Destinatários e Composição da Mensagem
- Endpoint **`POST /api/v1/communications/preview-recipients`** resolve os filtros e retorna a contagem exata + lista de `(username, display_name, email_primary)` **antes do disparo**, evitando envios acidentais em massa.
- Campos da mensagem:
  - **Título / Assunto (`subject`)**: obrigatório (`3..200` caracteres).
  - **Corpo (`body_markdown`)**: caixa de texto com suporte a texto simples/Markdown leve, renderizado automaticamente em **texto puro + HTML institucional do LPS** (cabeçalho LPS/UFRJ e rodapé padrão).
  - **`delivery_mode`**: `BCC` (padrão obrigatório para envios > 1 destinatário, preservando privacidade) ou `TO` (apenas para 1 destinatário ou envio explícito).
  - **`reply_to`**: opcional (padrão `cluster@lps.ufrj.br` ou e-mail do professor remetente).

### CM-03 — Permissões RBAC de Envio
- **`ADMIN`**: pode enviar para qualquer público (`all_active`, qualquer grupo, projeto ou pessoa).
- **`PROFESSOR`**: pode enviar para seus orientandos, grupos aos quais pertence e equipes dos projetos que coordena (bloqueado `403` para `all_active`).
- **`MEMBER`**: sem permissão de disparo em massa (`403`).

### CM-04 — Provedor Google SMTP (`cluster@lps.ufrj.br`) e Modo Mock
- Usa a configuração central salva e testada em **Admin → Integrações** ([`SPEC_ADMIN.md`](SPEC_ADMIN.md)) — Google Workspace SMTP (`smtp.gmail.com:587` STARTTLS ou `465` SSL, com App Password ou OAuth2 cifrado em repouso).
- Respeita envio em lotes (`batch_size <= 50` destinatários por mensagem BCC) para respeitar limites de rate do Google Workspace.
- Em **`PROVIDERS_MODE=mock`**: não envia SMTP externo; registra o e-mail completo (remetente, destinatários resolvidos, assunto, HTML/texto e anexos) em `MockMailerProvider` consultável em `GET /api/v1/dev/outbox`.

### CM-05 — Histórico e Auditoria de Disparos (`email_dispatches`)
- Todo envio manual ou automático (boas-vindas HPC/VPN, aprovação/rejeição `PREG`, alertas de expiração) grava registro em `email_dispatches`:
  - `id`, `sent_by_user_id`, `dispatch_type` (`MANUAL_BROADCAST | WELCOME_ONBOARDING | PREG_NOTIFICATION | EXPIRATION_ALERT | TEST_EMAIL`)
  - `subject`, `body_preview` (primeiros 500 chars; **nunca armazena senhas/chaves `.ovpn`**), `audience_filter_json`, `recipient_count`, `recipients_json` (lista de e-mails), `status` (`QUEUED | SENT | PARTIAL_FAILED | FAILED`), `error_summary`, `created_at`, `sent_at`.
