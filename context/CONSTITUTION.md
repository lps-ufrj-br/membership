# Constituição do Projeto — LPS Membership

Este documento define os **princípios inegociáveis de engenharia, tecnologias obrigatórias, limites arquiteturais e invariantes de segurança** da plataforma **LPS / UFRJ Membership**. Todo pull request, migração de banco, endpoint REST, comando CLI e tela Dash deve obedecer a estas regras.

---

## 1. Missão e Inspiração

Inspirado em mais de 20 anos do projeto **CERN GLANCE** (ALICE, ATLAS e LHCb — desenvolvido em parceria com o próprio LPS/UFRJ), o **LPS Membership** é a **Fonte Única de Verdade (Single Source of Truth — SSOT)** do laboratório para:

1. **Membros, Títulos e Vínculos Acadêmicos (`membership`):** alunos (IC, Mestrado, Doutorado, Pós-doc), professores, pesquisadores, técnicos, colaboradores externos, títulos acadêmicos/customizáveis, histórico de vínculos, orientações e pré-registros (`PREG`).
2. **Projetos e Cotas de Bolsas (`projects`):** cadastro de projetos de P&D, associação N:N de alunos e professores em múltiplos projetos, reformulações/aditivos de projeto, modalidades de bolsa, bolsas com código e cotas fixas e histórico de substituição de bolsistas.
3. **Billing e Prestação de Contas (`billing`):** livro-razão incremental mensal de cotas/pagamentos de bolsas, controle de orçamento (previsto × empenhado × executado × saldo), reajustes não-retroativos, estornos auditáveis e relatórios de prestação de contas.
4. **Acesso Computacional e Rede (`hpc`):** gerenciamento de contas do cluster HPC (Caloba: OpenLDAP, Kerberos, SLURM) e credenciais OpenVPN (`vpn-server` via `openvpn_api`).
5. **Produção Científica (`publications`):** registro normalizado de artigos em periódicos, artigos em conferências, teses, dissertações, TCCs, notas técnicas, datasets e software, com autoria ordenada, vínculo opcional a projetos e exportação BibTeX/CSV.
6. **Comunicação Institucional (`communications`):** disparo auditado de comunicados e notificações via `cluster@lps.ufrj.br` (Google SMTP) com seleção de público (todos, grupos, projetos, categorias/títulos ou indivíduos) e privacidade via BCC.
7. **Administração, Integrações e Auditoria (`admin` / `audit`):** configuração segura (cifrada em repouso) e teste de conexão dos endpoints externos (LDAP, Kerberos/`auth_api`, OpenVPN, Google SMTP), RBAC, API Keys e histórico imutável de alterações.

---

## 2. Stack Tecnológica Obrigatória

Todo o repositório deve padronizar nas tecnologias abaixo (sem proliferação de frameworks paralelos):

| Camada | Tecnologias Obrigatórias | Observações |
| :--- | :--- | :--- |
| **Linguagem & Tipagem** | Python **3.12+**, `typing` (`Protocol`, `Annotated`, `Literal`, `Optional`, `Sequence`) | Tipagem estrita em todas as funções, entidades, portas, repositórios e rotas. |
| **Validação & Contratos** | **Pydantic v2** (`BaseModel`, `Field`, uniões discriminadas, `pydantic-settings`) | Obrigatório para DTOs HTTP, Value Objects, validação de JSONB, modelos do SDK e configuração. |
| **Backend REST** | **FastAPI** + **Uvicorn** | API REST versionada (`/api/v1/*`) com documentação OpenAPI completa (`/docs`, `/redoc`). |
| **Banco de Dados** | **PostgreSQL 16** + **SQLAlchemy 2.0** (ORM tipado) + **Alembic** | Toda alteração de schema **DEVE** ser versionada via Alembic (nunca `create_all` em produção). |
| **SDK Python & CLI** | **Typer** + **Rich** + **httpx** + **Pydantic v2** | Empacotados em `api/` (`membership_api` + CLI `lps-member`). |
| **Frontend Web** | **Plotly Dash** (multi-página) + **Dash Bootstrap Components** + **Dash AG Grid** | Cliente HTTP puro consumindo `backend/` exclusivamente via `membership_api`. |
| **Testes** | **pytest**, **FastAPI TestClient**, **httpx.MockTransport**, **Typer CliRunner** | Cobertura obrigatória por módulo de negócio e migração. |
| **Empacotamento & Deploy** | **Docker** + **Docker Compose v2**, `pyproject.toml`, dependências pinadas | Imagens reprodutíveis em `python:3.12-slim` com wheels binários (`--only-binary=:all:`). |

---

## 3. Regras Arquiteturais Inegociáveis

### 3.1 Separação Estrita Backend / Frontend (Padrão GLANCE CHEP 2023)
- `frontend/` (**Dash**) **NUNCA** importa código de `backend/`, nunca acessa PostgreSQL diretamente e nunca chama LDAP, SSH ou OpenVPN.
- `frontend/` comunica-se **exclusivamente** com `backend/` via HTTP/JSON utilizando o SDK tipado `api/` (`membership_api`).
- `backend/` (**FastAPI**) concentra **100% das regras de negócio, autorização (RBAC), validação, persistência, auditoria e integrações externas**.

### 3.2 Segregação por Módulos de Domínio (Monólito Modular + Hexagonal/DDD)
Os serviços do sistema são segregados em **pastas verticais por Bounded Context** (`membership`, `projects`, `billing`, `hpc`, `publications`, `communications`, `admin`) dentro de `backend/app/modules/`, espelhados em `api/` e `frontend/` (com `hpc/` subdividido internamente em `cluster` e `vpn`, e `admin/` concentrando integrações, auth e auditoria):

- Cada módulo encapsula seu próprio `domain/`, `application/`, `infrastructure/`, `schemas.py` e `router.py`.
- Dentro de cada módulo, as dependências apontam **sempre para dentro** (`router` → `application` → `domain`; `infrastructure` implementa `Protocol`s do `domain`).
- `domain/` tem **zero imports** de FastAPI, SQLAlchemy, httpx ou Dash.
- Um módulo **não acessa tabelas internas** de outro módulo diretamente para contornar invariantes — a comunicação entre módulos ocorre por **casos de uso públicos** ou **Eventos de Domínio (`Domain Events`)**.
- Essa estrutura entrega simplicidade operacional (1 banco PostgreSQL, transações ACID, 1 compose) mantendo caminho limpo para extrair qualquer módulo (ex.: `hpc`) como serviço independente no futuro se necessário.

### 3.3 Fonte Única de Verdade (SSOT) e Normalização
- Nunca duplicar atributos mutáveis de pessoas ou publicações em múltiplas tabelas (lições de *ATLAS Publication Tracking* e *ATLAS HR Sync*).
- O estado técnico externo (LDAP `uidNumber`, OpenVPN `cert_status`) é mantido coerente via adaptadores e rotina de reconciliação de drift.

---

## 4. Invariantes de Segurança, Privacidade e Integridade

1. **Zero Segredos em Texto Puro no Banco:**
   - **NUNCA** persistir senhas de usuários HPC, chaves Kerberos, senhas de clientes OpenVPN ou chaves privadas `.ovpn` no PostgreSQL ou em `audit_logs`.
   - Credenciais geradas no provisionamento são exibidas uma única vez sob TLS ou enviadas diretamente por e-mail SMTP e descartadas imediatamente.
   - Senhas do portal usam hash **Argon2id**; API Keys são armazenadas apenas como hash **SHA-256** com prefixo curto para identificação.
   - Credenciais de endpoints configurados na aba **Admin → Integrações** (`ldap`, `kerberos_api`, `openvpn_api`, `smtp_google`) são cifradas em repouso com **Fernet (AES+HMAC)** usando `SETTINGS_ENCRYPTION_KEY` do ambiente e **nunca** retornadas em texto puro pela API (`write-only`).
2. **Autenticação Fail-Closed e RBAC:**
   - Todos os endpoints exigem autenticação, exceto os explicitamente marcados como públicos somente leitura (`/health`, `/api/v1/public/*`).
   - Ausência de chave secreta JWT (`JWT_SECRET_KEY`) deve falhar fechado (`503`), nunca liberar acesso.
3. **Auditoria Imutável (`audit_logs`):**
   - Toda operação de escrita (`POST`, `PUT`, `PATCH`, `DELETE`, aprovação de `PREG`, provisionamento/revogação HPC ou VPN) deve gravar um registro append-only com `actor`, `source` (`web | cli | sync`), `entity_type`, `entity_id`, `action` e snapshots `before_json` / `after_json` sanitizados.
4. **Username Canônico:**
   - Todo identificador técnico no LPS (`preferred_username`, conta HPC `uid`, CN da OpenVPN) segue rigorosamente o formato minúsculo **`first.lastname`** (`^[a-z][a-z0-9_-]*\.[a-z][a-z0-9_-]*$`), compatível com os repositórios `authenticator` e `openvpn`.
5. **Vínculos Ativos Sem Sobreposição:**
   - Um membro não pode ter dois vínculos `ACTIVE` simultâneos com a mesma combinação `(institute_id, research_group_id, role_type)`, e `end_date` (quando preenchida) deve ser `>= start_date`.
6. **Imutabilidade Contábil e Integridade de Cotas (`projects` + `billing`):**
   - **Nunca sobrescrever histórico financeiro:** parcelas já pagas (`status = PAID`) em `scholarship_payments` são imutáveis; correções posteriores exigem lançamento de estorno/ajuste incremental (`ADJUSTMENT`/`REVERSAL`).
   - **Troca de bolsista ou de valor é sempre incremental:** quando um aluno sai consumindo parte das cotas de uma bolsa, sua atribuição (`scholarship_assignments`) é encerrada preservando `quotas_consumed`, e o novo aluno entra em uma nova atribuição consumindo apenas o saldo restante (`remaining_quotas`).
   - **Reformulação de projeto nunca reduz cotas abaixo do já consumido:** `total_quotas >= consumed_quotas` é invariante obrigatório de domínio e banco.
   - **Precisão monetária exata:** todos os valores monetários usam `Decimal` em Python e `NUMERIC(12,2)` / `NUMERIC(14,2)` no PostgreSQL (nunca `float`).

---

## 5. Disciplina de Desenvolvimento

- **Desenvolvimento Iterativo e Incremental (IID):** entregar fatias verticais completas (migração + domínio + REST + testes + CLI + UI).
- **Idioma:** toda a documentação em `context/` é mantida em **Português (PT-BR)**; identificadores de código, schemas SQL, OpenAPI e `README.md` de pacotes seguem **Inglês técnico**.
- **Documentação Viva:** qualquer mudança de tabela, rota, comando CLI ou tela deve atualizar o documento correspondente em `context/`.
- **Segredos Fora do Git:** apenas `config.env.example` é versionado; `.env`, `config.env` e `*.key` são sempre ignorados no `.gitignore`.
