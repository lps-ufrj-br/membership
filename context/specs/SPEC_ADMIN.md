# SPEC — Módulo `admin` (Configuração de Endpoints, Integrações, Usuários, API Keys e Auditoria)

Especificação funcional da **Aba Admin**, responsável pela configuração centralizada e segura dos endpoints externos (**LDAP**, **Kerberos / `auth_api`**, **OpenVPN**, **Google E-mail `cluster@lps.ufrj.br`**), gestão de acessos do portal e auditoria imutável.

---

## 1. Escopo (Exclusivo `ADMIN`)

Todas as rotas sob `/api/v1/admin/*` e `/api/v1/audit-logs` exigem papel **`ADMIN`** (retornando `403 FORBIDDEN` para `PROFESSOR` e `MEMBER`).

---

## 2. Requisitos Funcionais

### AD-01 — Configuração Dinâmica e Segura de Endpoints (`integration_configs`)
A aba **Admin → Integrações & Endpoints (`/admin/integrations`)** permite visualizar, editar, salvar e testar em 1 clique as 4 integrações oficiais do LPS:

| `provider_key` | Serviço | Campos Não-Sensíveis (`config_json`) | Segredos Cifrados (`secrets_encrypted`) | Botão de Teste (`POST .../test`) |
| :--- | :--- | :--- | :--- | :--- |
| **`ldap`** | **OpenLDAP (`auth-server`)** | `uri` (`ldap://146.164.147.3` ou `ldaps://`), `base_dn` (`dc=lps,dc=ufrj,dc=br`), `people_dn` (`ou=People,...`), `group_dn` (`ou=group,...`), `bind_dn`, `use_starttls`, `verify_tls`, `timeout_sec` | `bind_password` | Executa bind + busca `ou=People` e retorna latência + total de contas visíveis |
| **`kerberos_api`** | **Kerberos / Auth API (`auth-server`)** | `realm` (`LPS.UFRJ.BR`), `kdc_host` (`146.164.147.3`), `auth_api_url` (`http://146.164.147.3:8081`), `verify_tls`, `timeout_sec` | `auth_api_key` | Chama `GET /health` da `auth_api` e verifica prontidão LDAP + Kerberos |
| **`openvpn_api`** | **OpenVPN (`vpn-server`)** | `vpn_api_url` (`http://146.164.147.6:8080`), `verify_tls`, `timeout_sec` | `vpn_api_key`, `ca_passphrase` (opcional) | Chama `GET /health` da `openvpn_api` e retorna `pki_ready`, `crl_present`, `clients_total` |
| **`smtp_google`** | **Google Workspace E-mail (`cluster@lps.ufrj.br`)** | `smtp_host` (`smtp.gmail.com`), `smtp_port` (`587`), `use_starttls` (`true`), `sender_email` (`cluster@lps.ufrj.br`), `sender_name` (`LPS / UFRJ Cluster`), `auth_mode` (`APP_PASSWORD \| OAUTH2`), `batch_size` (`50`) | `smtp_app_password` (ou `oauth_client_secret` + `oauth_refresh_token`) | Abre conexão TLS + autentica no Google SMTP e envia e-mail de teste para endereço informado |

### AD-02 — Segurança e Precedência de Segredos
- **Criptografia em Repouso:** `secrets_encrypted` é cifrado no backend com **Fernet (AES-128-CBC + HMAC-SHA256)** usando a chave mestra `SETTINGS_ENCRYPTION_KEY` injetada exclusivamente via variável de ambiente no container `backend` (nunca gravada no banco).
- **Write-Only na API/UI:** após salvar um segredo (`bind_password`, `vpn_api_key`, `smtp_app_password`), o endpoint `GET /api/v1/admin/integrations` **NUNCA retorna o segredo em texto puro** — retorna apenas `has_secret: true` e máscara curta (ex.: `••••••89ab`). Deixar o campo de segredo vazio ao editar preserva o segredo atual.
- **Fallback para Variáveis de Ambiente:** se um provedor ainda não foi salvo no banco, o backend usa os valores padrão de `config.env`/ambiente; se `PROVIDERS_MODE=mock`, a aba exibe claramente o banner **`Modo DEMO / MOCK ativo — testes usam adaptadores simulados`**.
- **Registro de Saúde:** cada teste atualiza `last_tested_at`, `last_test_status` (`OK | ERROR | MOCK`) e `last_test_message`.

### AD-03 — Gestão de Usuários do Portal e API Keys (`users_auth` + `api_keys`)
- Criar/desativar contas de acesso ao portal, promover/rebaixar papel RBAC (`ADMIN | PROFESSOR | MEMBER`), definir provedor de login (`LOCAL` Argon2id ou `LDAP`), resetar senha local.
- Emitir API Keys escopadas (`read`, `write`, `provision`, `sync`, `admin`) para CLI `lps-member` e `datacenter` (exibidas 1 única vez; salvas apenas como SHA-256) e revogá-las instantaneamente.

### AD-04 — Auditoria Imutável (`audit_logs`)
- Consulta paginada por `entity_type`, `entity_id`, `action`, `actor`, `source` (`web | cli | sync | system`) e intervalo de datas.
- Inclui toda alteração de configuração de integração (registrando apenas campos não-sensíveis alterados + `"secret_rotated": true`, nunca o valor do segredo!).
- Visualização de diff `before_json` vs `after_json` lado a lado na UI.
