# SPEC — Módulo `vpn` (Credenciais OpenVPN via `openvpn_api`)

Especificação funcional do gerenciamento de certificados e perfis OpenVPN integrados diretamente ao repositório `openvpn` (`vpn-server` `146.164.147.6:8080`).

---

## 1. Arquitetura de Integração (`vpn-server`)

- **Modo Produção (`PROVIDERS_MODE=live`):**
  - Consome diretamente o SDK Python **`openvpn_api`** (`OpenVPNClient`) apontando para o endpoint configurado em **Admin → Integrações** ([`SPEC_ADMIN.md`](SPEC_ADMIN.md)) com `X-API-Key` (e `X-CA-Passphrase` opcional).
- **Modo Demo / Offline (`PROVIDERS_MODE=mock`):**
  - Usa `MockVPNProvider`, gerando senha aleatória real (16 chars) e arquivo `.ovpn` sintético (`# MOCK DEMO PROFILE — NOT FOR PRODUCTION`) para testar o fluxo completo de download e envio por e-mail sem `vpn-server`.

---

## 2. Política de Segurança (Random-Password-Only)

- Todo certificado OpenVPN segue rigorosamente o username canônico **`first.lastname`**.
- **Nunca** aceita senha manual ou `nopass` — a senha é sempre gerada aleatoriamente pela API OpenVPN.
- **Zero persistência de segredos:** o PostgreSQL (`vpn_credentials`) e `audit_logs` **NUNCA** armazenam a senha do certificado nem o conteúdo da chave privada `.ovpn`.

---

## 3. Requisitos Funcionais

### V-01 — Inventário e Metadados (`vpn_credentials`)
- Campos: `member_id`, `vpn_username` (`first.lastname`, único), `cert_status` (`PENDING | VALID | REVOKED | EXPIRED`), `valid_from`, `valid_until`, `issued_count` (contador de emissões/recriações), `last_synced_at`, `revoked_at`, `revocation_reason`.

### V-02 — Operações Suportadas
- **`issue` (Emitir VPN):**
  - Chama `POST /clients` na `vpn-server` (`openvpn_api.create_client`).
  - Persiste `cert_status = VALID`, `issued_count += 1` e `provisioning_jobs` (`SUCCEEDED`).
  - Retorna `password` + `ovpn_content` **uma única vez** (para exibição no modal efêmero com download `.ovpn` e/ou envio automático via `cluster@lps.ufrj.br` com o `.ovpn` em anexo + tutorial Tunnelblick/OpenVPN GUI/Linux).
- **`recreate` (Rotacionar / Esqueci minha senha):**
  - Chama `POST /clients/{username}/recreate` (revoga o certificado `VALID` antigo, regenera `crl.pem` e gera novo `.ovpn` + nova senha aleatória).
  - Incrementa `issued_count` e atualiza `valid_from`/`valid_until`.
- **`revoke` (Revogar Acesso):**
  - Chama `DELETE /clients/{username}?remove=true` na `vpn-server`.
  - Atualiza `cert_status = REVOKED`, `revoked_at` e `revocation_reason` obrigatório.

### V-03 — Reconciliação de Drift VPN
- Compara `vpn_credentials` com `GET /clients` da `vpn-server`:
  - Detecta `ORPHAN_IN_VPN` (certificado válido na `vpn-server` sem registro no `membership`), `MISSING_IN_VPN`, `STATUS_MISMATCH` e `EXPIRED_ENROLLMENT_STILL_VALID`.
- Integrada ao comando/botão unificado de reconciliação (`POST /api/v1/hpc/reconcile`).
