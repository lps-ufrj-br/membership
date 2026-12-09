# SPEC de Desenho das Páginas (`UI_DESIGN.md`) — Inspiração CERN GLANCE

Este documento define o **sistema visual, estrutura de navegação, wireframes e comportamento de cada página** do portal web **LPS Membership** (implementado em Plotly Dash + Dash Bootstrap Components + Dash AG Grid), inspirado diretamente na interface modernizada do **ALICE / ATLAS GLANCE** (ver Figuras 5 e 6 em [`../docs/references/2024_alice_membership_system.pdf`](../docs/references/2024_alice_membership_system.pdf)).

---

## 1. Princípios Visuais (DNA GLANCE)

1. **Busca Primeiro (*Search-First*, Fig. 6 do ALICE GLANCE):** a tela inicial abre com uma barra de busca global em destaque capaz de localizar instantaneamente membros, grupos, contas HPC, VPNs, artigos e teses.
2. **Navegação Clara e Previsível (Fig. 5 do ALICE GLANCE):**
   - **Barra Superior (Topbar) fixa:** botão de recolher sidebar (`☰`), badge de ambiente (`DEV` / `PROD`), nome do sistema (`LPS Membership`), seletor rápido de módulo, sino de alertas (PREGs pendentes + vínculos expirando) e menu do usuário logado.
   - **Menu Lateral (Sidebar) fixo à esquerda (recolhível em tablet/mobile):** agrupado exatamente pelos módulos do sistema (`Início`, `Membership`, `HPC & VPN`, `Publicações`, `Auditoria`).
   - **Breadcrumbs no topo de cada tela:** ex. `Início > Membros > Maria Silva`, permitindo voltar a qualquer nível com 1 clique.
3. **Densidade Científica Limpa:** fundo neutro claro (`#F8FAFC`), cards brancos (`#FFFFFF`) com bordas suaves (`#E2E8F0`), tabelas AG Grid com filtros por coluna, badges semânticos consistentes e zero poluição visual.
4. **Responsividade Multi-Viewport (Fig. 6 do ALICE GLANCE):**
   - **Desktop (`>= 1200px`):** sidebar fixa (240px) + área principal fluida.
   - **Tablet (`768px–1199px`):** sidebar recolhida por padrão (abre em overlay via `☰`).
   - **Mobile (`< 768px`):** topbar compacta, cards empilhados (1 coluna) e rolagem horizontal suave em tabelas.

---

## 2. Design Tokens (Paleta, Tipografia e Badges)

| Token | Valor | Uso |
| :--- | :--- | :--- |
| `--lps-primary` | `#0F3D6E` (Azul Institucional UFRJ/LPS) | Topbar, botões primários, links ativos |
| `--lps-accent` | `#1D6FA5` | Hover de links, gráficos principais |
| `--lps-bg` | `#F8FAFC` | Fundo geral da área de trabalho |
| `--lps-surface` | `#FFFFFF` | Cards, tabelas, modais, sidebar |
| `--lps-border` | `#E2E8F0` | Divisórias, bordas de cards e inputs |
| `--lps-text` | `#0F172A` / `--lps-muted`: `#64748B` | Tipografia principal e metadados |
| **Tipografia** | `Inter`, `system-ui`, `sans-serif`; `JetBrains Mono` para usernames, UIDs, DOIs e BibTeX | Legibilidade em tabelas densas |

### Badges de Status Padronizados

| Status | Cor de Fundo / Texto | Onde aparece |
| :--- | :--- | :--- |
| `ACTIVE` / `VALID` / `PUBLISHED` / `DEFENDED` / `APPROVED` | Verde (`#DCFCE7` / `#166534`) | Vínculos, Contas HPC, VPN, Publicações, PREG |
| `PENDING` / `DRAFT` / `INTERNAL_REVIEW` / `SUBMITTED` | Âmbar (`#FEF3C7` / `#92400E`) | PREG, Jobs em fila, Publicações em revisão |
| `LOCKED` / `SUSPENDED` / `EXPIRED` | Laranja (`#FFEDD5` / `#9A3412`) | Contas HPC bloqueadas/expiradas, VPN expirada |
| `REVOKED` / `REJECTED` / `FAILED` / `WITHDRAWN` | Vermelho (`#FEE2E2` / `#991B1B`) | Revogações, PREG rejeitado, erros de sync |
| `DEV` (Badge na Topbar) | Branco com texto `#0F3D6E` (ou vermelho em `STAGING`) | Alerta visual claro de ambiente não-produção |

---

## 3. Shell Global (Presente em Todas as Páginas Autenticadas)

```text
+----------------------------------------------------------------------------------+
| [☰]  [DEV]  LPS Membership ▾    [✉️ Enviar E-mail]  [🔔 3] [👤 admin]  [Sair]    |
+---------------------+------------------------------------------------------------+
|  🏠 Início          |  Início > Membros > Maria Silva                            |
|                     |  --------------------------------------------------------  |
|  MEMBROS            |                                                            |
|   👥 Diretório      |                                                            |
|   🏷️ Títulos        |                                                            |
|   📝 Pré-Registros  |                  CONTEÚDO DA PÁGINA ATUAL                  |
|      (PREG) [2]     |                                                            |
|                     |                                                            |
|  PROJETOS & BOLSAS  |                                                            |
|   📁 Projetos       |                                                            |
|   🎓 Vagas RH/Bolsas|                                                            |
|   💰 Billing        |                                                            |
|                     |                                                            |
|  HPC & REDE         |                                                            |
|   🖥️ Cluster (HPC)  |                                                            |
|   🔐 Credenciais VPN|                                                            |
|   🔄 Sync & Drift   |                                                            |
|                     |                                                            |
|  PRODUÇÃO           |                                                            |
|   📚 Publicações    |                                                            |
|      & Teses        |                                                            |
|                     |                                                            |
|  COMUNICAÇÃO        |                                                            |
|   ✉️ Enviar E-mail  |                                                            |
|                     |                                                            |
|  ADMIN              |                                                            |
|   🔌 Integrações    |                                                            |
|   👤 Usuários & Keys|                                                            |
|   🛡️ Auditoria      |                                                            |
+---------------------+------------------------------------------------------------+
```

---

## 4. Especificação Tela por Tela (Wireframes e Interações)

### 4.1 Tela de Login (`/login`)
- Card centralizado (`max-width: 420px`) sobre fundo neutro com logotipo do **LPS / UFRJ**, título *"LPS Membership"*, badge de ambiente (`DEV` quando não for `PROD`), campos **Usuário (`first.lastname` ou e-mail)** e **Senha**, botão **Entrar** e alerta de erro amigável (`401`).
- Rodapé discreto com link somente leitura para o **Catálogo Público de Publicações** (`/publications?public=1`, se habilitado).

---

### 4.2 Home / Dashboard (`/`) — Inspirada na Fig. 6 do ALICE GLANCE

![Mockup — Home / Dashboard LPS Membership](../docs/mockups/01_home_dashboard.jpg)

```text
+----------------------------------------------------------------------------+
|                              [ LOGO LPS ]                                  |
|                            LPS Membership                                  |
|   [ 🔍 Buscar membros, grupos, contas HPC, VPN, artigos, teses...       ]  |
|        Atalhos: [+ Novo PREG]  [+ Nova Publicação]  [🔄 Checar Drift]      |
+----------------------------------------------------------------------------+
| [ Membros Ativos ]  [ Contas HPC ]  [ VPNs Válidas ]  [ PREGs ]  [ Pubs ]  |
|       142                118              94              3        27      |
+------------------------------------+---------------------------------------+
|  Membros por Categoria & Grupo     |  Publicações & Teses por Ano          |
|  (Gráfico Plotly barras empilh.)   |  (Gráfico Plotly barras: Art/Conf/Tes)|
+------------------------------------+---------------------------------------+
|  ⚠️ Vínculos Expirando nos Próximos 60 Dias                                 |
|  Membro           | Grupo  | Orientador     | Término    | HPC    | Ação   |
|  carlos.souza     | ATLAS  | jose.seixas    | 2026-12-30 | ACTIVE | [Ver]  |
+----------------------------------------------------------------------------+
```

- **Busca Global:** ao digitar e pressionar Enter (ou selecionar no dropdown), exibe resultados agrupados por categoria (`Membros`, `Contas HPC/VPN`, `Publicações/Teses`) com navegação direta.
- **KPIs clicáveis:** cada card leva à lista já filtrada (ex.: clicar em `PREGs: 3` abre `/membership/preg?status=PENDING`).

---

### 4.3 Diretório de Membros (`/membership/members`)

```text
Início > Membros
+----------------------------------------------------------------------------+
|  Diretório de Membros                    [⬇ Exportar CSV]  [+ Novo Membro] |
+----------------------------------------------------------------------------+
|  Filtros: [Buscar nome/user/ORCID...] [Grupo ▾] [Categoria ▾] [Status ▾]   |
|           [✓ Com HPC]  [✓ Com VPN]  [Limpar Filtros]                       |
+----------------------------------------------------------------------------+
|  AG Grid:                                                                  |
|  Username       | Nome             | Categoria    | Grupo | HPC    | VPN   |
|  maria.silva    | Maria Silva      | Doutorado    | ATLAS | ACTIVE | VALID |
|  jose.seixas    | José M. Seixas   | Professor    | ATLAS | ACTIVE | VALID |
|  carlos.souza   | Carlos Souza     | Mestrado     | ALICE | LOCKED | —     |
+----------------------------------------------------------------------------+
```

- Clique na linha abre `/membership/members/<username>`.
- Botão `[+ Novo Membro]` visível apenas para `ADMIN` (para `PROFESSOR`, exibe `[+ Solicitar Pré-Registro (PREG)]`).

---

### 4.4 Ficha Detalhada do Membro (`/membership/members/<username>`) — Inspirada na Fig. 5 do ALICE GLANCE

```text
Início > Membros > Maria Silva
+----------------------------------------------------------------------------+
|  [Foto/Avatar]   M.Sc. Maria Silva   [ACTIVE]  [Mestre]  [Editar Perfil]   |
|  `maria.silva` • maria.silva@lps.ufrj.br • ORCID: 0000-0002-... • H-219    |
|  Vínculo Atual: Doutorado (PEE/COPPE) • ATLAS • Orientador: Prof. Dr. Silva|
+----------------------------------------------------------------------------+
| [Perfil] [Vínculos (3)] [Projetos & Bolsas (2)] [HPC] [VPN] [Publicações]  |
+----------------------------------------------------------------------------+
|  (Conteúdo da aba selecionada)                                             |
|  • Aba Perfil: dados pessoais + lista de Títulos (com [+ Adicionar Título] |
|    e estrela de Título Principal)                                          |
|  • Aba Vínculos: linha do tempo com start/end, bolsa, botão [+ Novo] /     |
|    [Estender Prazo] / [Encerrar Vínculo]                                   |
|  • Aba Projetos & Bolsas: projetos ativos/passados (N:N com papel e %) +   |
|    bolsas ativas/históricas (código da cota, valor mensal, cotas pagas)    |
|  • Aba Conta HPC: cluster=caloba, uid=10110, grupos=[lps,atlas], status,   |
|    expiração, botões [Provisionar] [Bloquear] [Resetar Senha] [Revogar]    |
|  • Aba VPN: cert_status=VALID, validade, emissões=2, botões                |
|    [Emitir VPN] [Recriar (Nova Senha)] [Revogar]                           |
|  • Aba Publicações: tabela de artigos/teses como autor ou orientador +     |
|    [⬇ Exportar BibTeX do Autor]                                            |
+----------------------------------------------------------------------------+
```

---

### 4.5 Pré-Registros `PREG` (`/membership/preg`)

- **Aba 1 — Fila de Aprovação (`PENDING` / Histórico):** tabela com solicitante, candidato (`first.lastname`), categoria, grupo, orientador, badges `[Solicita HPC]` `[Solicita VPN]` e botões **[Aprovar & Provisionar]** (abre modal de confirmação com checkboxes para disparar HPC + VPN + e-mail de boas-vindas) e **[Rejeitar]** (modal exigindo justificativa).
- **Aba 2 — Novo Pré-Registro:** formulário em 3 seções claras (1. Dados Pessoais e Acadêmicos; 2. Vínculo e Orientação; 3. Acessos Solicitados: Conta HPC Caloba + grupos POSIX + VPN).

---

### 4.6 Projetos, Reformulações e Bolsas (`/projects`, `/projects/<code>` e `/projects/scholarships`)

#### Ficha do Projeto (`/projects/LPS-ATLAS-2026`)
```text
Início > Projetos > LPS-ATLAS-2026
+----------------------------------------------------------------------------+
|  LPS-ATLAS-2026 — ATLAS HL-LHC Trigger Upgrade   [ACTIVE]  [+ Reformular]  |
|  Coord.: Prof. Dr. Silva • Agência: FAPERJ • Vigência: 2026-01 a 2028-12   |
+----------------------------------------------------------------------------+
|  [ Orçamento Total ]   [ Executado ]   [ Empenhado ]   [ Saldo Livre ]     |
|     R$ 450.000,00      R$ 112.400,00   R$ 216.000,00    R$ 121.600,00      |
+----------------------------------------------------------------------------+
|  [ Equipe (6) ]  [ Bolsas & Cotas (4) ]  [ Reformulações (1) ]  [ Pubs ]   |
+----------------------------------------------------------------------------+
|  Bolsas & Cotas do Projeto:                                                |
|  Código         | Tipo       | Cotas (Cons/Tot) | Valor/Mês | Titular Atual|
|  ATLAS-PHD-01   | FAPERJ-PhD | [████░░░░] 12/24 | R$ 3.600  | diego.santos |
|                 |            | ↳ Histórico: aluno.costa (12 cotas, saiu)   |
|  ATLAS-MSC-02   | CAPES-MSc  | [██░░░░░░]  6/18 | R$ 2.100  | elena.martins|
+----------------------------------------------------------------------------+
```
- **Modal de Substituição de Bolsista (`[Substituir Bolsista]`):** mostra `cotas já consumidas` pelo Aluno A (congeladas para prestação de contas), `cotas restantes` disponíveis na mesma bolsa, seletor do novo Aluno B, data de início e motivo (`SUBSTITUTION`, `GRADUATED`, `SWITCHED_GRANT`).
- **Assistente de Reformulação de Projeto (`[+ Reformular Projeto]`):** registra nº sequencial do aditivo, justificativa, `budget_delta`, nova data final, ajustes de cotas/valor em bolsas existentes (com validação visual impedindo reduzir abaixo do já consumido!) e criação de novas bolsas na mesma operação.

---

### 4.7 Painel de Billing & Prestação de Contas (`/billing` e `/billing/payroll`)

```text
Início > Billing > Visão Geral & Prestação de Contas
+----------------------------------------------------------------------------+
|  Billing & Prestação de Contas        [⚙ Gerar Folha Mês] [⬇ Exportar CSV] |
+----------------------------------------------------------------------------+
|  Filtros: [Projeto: Todos ▾] [Competência: 2026-03 ▾] [Status: Todos ▾]    |
+----------------------------------------------------------------------------+
|  Gráfico Plotly: Desembolso Mensal (Executado vs Projetado por Projeto)    |
+----------------------------------------------------------------------------+
|  Folha Mensal Incremental (Competência 2026-03):                           |
|  Projeto        | Bolsa        | Bolsista      | Cota | Valor    | Status  |
|  LPS-ATLAS-2026 | ATLAS-PHD-01 | diego.santos  | 1.00 | R$ 3.600 | PAID    |
|  LPS-ATLAS-2026 | ATLAS-MSC-02 | elena.martins | 1.00 | R$ 2.100 | APPROVED|
|  LPS-AI-2026    | AI-COMP-01   | aluno.costa   | 0.50 | R$ 1.200 | PLANNED |
|  ↳ Ações: [Aprovar] [Marcar Pago (Informar Ref.)] [Estornar (Reversal)]    |
+----------------------------------------------------------------------------+
```
- Parcelas `PAID` exibem cadeado (imutáveis) com botão **[Estornar]** (cria lançamento negativo `REVERSAL` auditável).
- **Gestão de Títulos (`/membership/titles`):** tabela simples AG Grid + modal `[+ Novo Título]` para cadastrar títulos acadêmicos ou customizados (`code`, `name`, `abbreviation`, `category`).

---

### 4.8 Painel HPC & VPN (`/hpc/accounts` e `/hpc/vpn`)

#### `/hpc/accounts` (Contas do Cluster HPC — Caloba)
- **Topo:** KPIs (`Ativas`, `Bloqueadas`, `Expiradas`, `Com Drift`) + botão **[🔄 Executar Reconciliação de Drift]**.
- **Tabela AG Grid:** `username`, `cluster`, `uidNumber`, `grupos POSIX`, `SLURM`, `status`, `expires_at`, `último sync` e menu de ações (`Bloquear/Desbloquear`, `Resetar Senha`, `Editar Grupos`, `Revogar`).
- **Painel de Drift (expansível após reconciliação):** destaca contas `ORPHAN_IN_LDAP`, `STATUS_MISMATCH` e `EXPIRED_ENROLLMENT_STILL_ACTIVE` com ações recomendadas.

#### `/hpc/vpn` (Credenciais OpenVPN)

![Mockup — Painel HPC/VPN e Modal de Credencial Efêmera](../docs/mockups/02_hpc_vpn_modal.jpg)

- **Tabela AG Grid:** `vpn_username`, `membro`, `cert_status`, `valid_from`, `valid_until`, `issued_count`, ações (`Emitir`, `Recriar`, `Revogar`).
- **Modal de Credencial Efêmera (Emissão / Recriação):**
  ```text
  +---------------------------------------------------------------+
  |  🔐 Credencial OpenVPN Gerada — maria.silva                   |
  +---------------------------------------------------------------+
  |  ⚠️ Esta senha NÃO fica armazenada no servidor.                |
  |                                                               |
  |  Senha Aleatória:  [ Kx9m4pQv7nRw2bHt ]   [📋 Copiar]         |
  |  Arquivo .ovpn  :  [⬇ Baixar maria.silva.ovpn]                |
  |                                                               |
  |  Status E-mail  :  ✔ Enviado para maria.silva@lps.ufrj.br     |
  |                                                  [ Fechar ]   |
  +---------------------------------------------------------------+
  ```

---

### 4.9 Catálogo de Publicações & Teses (`/publications`)

- **Topo:** filtros (`Tipo`: Artigo / Conferência / Tese PhD / Dissertação MSc / TCC, `Status`, `Ano`, `Grupo`, `Autor/Orientador`, busca textual) + botões **[⬇ Exportar BibTeX]**, **[⬇ Exportar CSV]** e **[+ Nova Publicação / Tese]**.
- **Tabela AG Grid:** `Ano`, `Tipo` (badge), `Título`, `Autores (ordenados)`, `Veículo / Programa`, `DOI / arXiv`, `Status`.
- **Modal de Criação / Edição Dinâmica:**
  - Bloco 1 (Comum): `work_type`, `title`, `status`, `year`, `doi`, `arxiv_id`, `url`, `repo_url`, `research_group`, `abstract`, `keywords`.
  - Bloco 2 (**Dinâmico conforme `work_type`**):
    - *Periódico:* revista, volume, número, páginas, ISSN, Qualis.
    - *Conferência:* conferência, sigla, cidade, proceedings, tipo (`ORAL/POSTER`).
    - *Tese / Dissertação / TCC:* grau (`TCC/MSc/PhD`), programa (`PEE/COPPE`), data da defesa, link Pantheon UFRJ, membros da banca.
  - Bloco 3 (**Lista Ordenada de Autores**): seletor de membros internos do LPS + opção *"+ Adicionar Coautor Externo"*, com papel (`FIRST_AUTHOR`, `CO_AUTHOR`, `ADVISOR`, `CO_ADVISOR`, `COMMITTEE`) e reordenação (`↑`/`↓`).

---

### 4.10 Envio de E-mail & Comunicações (`/communications` + Botão Global `✉️ Enviar E-mail`)

Acessível pelo botão **`[✉️ Enviar E-mail]`** na Topbar, no Diretório de Membros, na Ficha de Projeto ou na página `/communications`:

```text
Início > Comunicações > Enviar E-mail Institucional
+----------------------------------------------------------------------------+
|  ✉️ Enviar E-mail via cluster@lps.ufrj.br (Google SMTP)                     |
+----------------------------------------------------------------------------+
|  Destinatários (Seleção Combinada):                                        |
|   [ ] Todos os Membros Ativos (Admin)                                      |
|   Grupos    : [ ATLAS × ] [ ALICE × ]  [+ Selecionar grupo ▾]              |
|   Projetos  : [ LPS-MEND-2026 (27.570 / 27.814) × ]  [+ Projeto ▾]         |
|   Categoria : [ Doutorado × ]  [+ Categoria / Título ▾]                    |
|   Individuais: [+ Adicionar pessoa...]   Excluir: [+ Excluir pessoa...]    |
|   -> [👁 Visualizar Destinatários (24 pessoas únicas — envio via BCC)]      |
+----------------------------------------------------------------------------+
|  Título / Assunto : [ Manutenção programada no cluster Caloba — Sexta 18h ]|
|  Responder para   : [ cluster@lps.ufrj.br ▾ ]                              |
|  Mensagem (Texto / Markdown):                                              |
|  +----------------------------------------------------------------------+  |
|  | Olá equipe,                                                          |  |
|  | Informamos que nesta sexta-feira realizaremos atualização do SLURM...|  |
|  +----------------------------------------------------------------------+  |
|                                   [Pré-visualizar HTML]  [✉️ Enviar Agora] |
+----------------------------------------------------------------------------+
|  Histórico Recente de Disparos (email_dispatches):                         |
|  Data       | Remetente  | Assunto                   | Dest. | Status      |
|  2026-12-08 | admin      | Boas-vindas VPN + HPC     | 1     | SENT        |
|  2026-12-05 | prof.silva | Reunião ATLAS — Q4        | 18    | SENT        |
+----------------------------------------------------------------------------+
```

---

### 4.11 Admin — Integrações & Endpoints (`/admin/integrations`, Exclusivo `ADMIN`)

```text
Início > Admin > Integrações & Endpoints
+----------------------------------------------------------------------------+
|  🔌 Configuração de Endpoints Externos     [Modo Atual: DEMO / MOCK]       |
+----------------------------------------------------------------------------+
|  +-----------------------------------+ +---------------------------------+ |
|  | 📁 OpenLDAP (auth-server)  [● OK] | | 🔑 Kerberos / Auth API   [● OK] | |
|  | URI     : ldap://146.164.147.3    | | Realm  : LPS.UFRJ.BR            | |
|  | Base DN : dc=lps,dc=ufrj,dc=br    | | API URL: http://146.164.147.3:80| |
|  | Bind DN : cn=admin,dc=lps...      | | API Key: ••••••••••4f9a (salva) | |
|  | Senha   : •••••••••••• (cifrada)  | | [💾 Salvar]  [🧪 Testar Conexão]| |
|  | [💾 Salvar]  [🧪 Testar Bind]     | +---------------------------------+ |
|  +-----------------------------------+                                     |
|  +-----------------------------------+ +---------------------------------+ |
|  | 🔐 OpenVPN (vpn-server)    [● OK] | | ✉️ Google E-mail (SMTP)  [● OK] | |
|  | API URL : http://146.164.147.6:80 | | Host  : smtp.gmail.com : 587    | |
|  | API Key : ••••••••••8c21 (salva)  | | Conta : cluster@lps.ufrj.br     | |
|  | CA Pass : •••••••• (opcional)     | | Auth  : App Password (cifrada)  | |
|  | [💾 Salvar]  [🧪 Testar /health]  | | [💾 Salvar]  [✉️ E-mail Teste]  | |
|  +-----------------------------------+ +---------------------------------+ |
+----------------------------------------------------------------------------+
```

---

### 4.12 Auditoria (`/admin/audit` — Exclusivo `ADMIN`)

- Filtros por `Entidade`, `Ação`, `Ator`, `Origem` (`web | cli | sync`) e período.
- Tabela AG Grid cronológica decrescente; clicar em uma linha abre drawer/modal com visualização lado a lado de **`before_json`** vs **`after_json`** destacando os campos alterados.
