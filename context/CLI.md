# Especificação do SDK Python (`membership_api`) e CLI (`CLI.md`)

Seguindo o mesmo padrão do repositório `openvpn/api/`, a pasta `api/` entrega:
1. **SDK Python tipado** (`membership_api`) em **`httpx` + `Pydantic v2` + `typing`**, usado pelo frontend Dash, pelo `datacenter` (`play`) e por scripts internos.
2. **CLI administrativa** (`lps-member`) em **Typer + Rich**, com subcomandos espelhando os módulos (`membership`, `projects`, `billing`, `hpc`, `publications`, `audit`).

---

## 1. Estrutura do Pacote (`api/`)

```text
api/
├── README.md
├── pyproject.toml              # Pacote `membership-api`, binário `lps-member`
├── membership_api/
│   ├── __init__.py             # Exporta MembershipClient, MembershipAPIError e modelos
│   ├── client.py               # Cliente HTTP tipado (JWT + X-API-Key)
│   ├── models.py               # DTOs Pydantic v2 alinhados ao OpenAPI /api/v1
│   └── cli/
│       ├── __init__.py         # App raiz Typer (`lps-member`)
│       ├── membership.py       # member, title, enrollment, preg
│       ├── projects.py         # project, position, scholarship
│       ├── billing.py          # billing (payroll, expenses, summary, report)
│       ├── hpc.py              # cluster, vpn, sync
│       ├── publications.py     # pub
│       ├── communications.py   # mail (preview, send, history)
│       └── admin.py            # auth, integration, audit
└── tests/
    └── test_cli_and_sdk.py
```

---

## 2. Precedência de Configuração e Autenticação

1. Flags explícitas na CLI (`--url`, `--api-key`, `--token`, `--insecure`).
2. Variáveis de ambiente:
   - `MEMBERSHIP_API_URL` (padrão: `http://127.0.0.1:8000`)
   - `MEMBERSHIP_API_KEY` (header `X-API-Key`)
   - `MEMBERSHIP_TOKEN` (header `Authorization: Bearer <jwt>`)
3. Arquivo local: `~/.config/lps-membership/config.env` ou `/etc/lps-membership/.env` (`chmod 0600`).

---

## 3. Árvore de Comandos (`lps-member`)

Todos os comandos `list` e `show` suportam `--json`, `--csv` (quando tabular) e `-o / --output <arquivo>`.

### 3.1 Saúde e Autenticação (`audit`)
```bash
lps-member health
lps-member auth login --username admin
lps-member auth whoami
lps-member auth api-key list
lps-member auth api-key create --name "datacenter-play" --scopes read,provision
lps-member auth api-key revoke <key_id>
```

### 3.2 Membros, Vínculos e Pré-Registros (`membership`)
```bash
# Membros
lps-member member list [--active/--inactive] [--group atlas] [--role PHD_STUDENT] [--search "silva"] [--json|--csv] [-o saida.csv]
lps-member member show <username_ou_id>
lps-member member create --username maria.silva --first-name Maria --last-name Silva --email maria.silva@lps.ufrj.br [--orcid ...]
lps-member member update <username_ou_id> [--email-secondary ...] [--orcid ...] [--lattes ...]

# Vínculos (enrollments)
lps-member enrollment list <username_ou_id>
lps-member enrollment add <username_ou_id> --institute UFRJ-COPPE --group atlas --role PHD_STUDENT --advisor jose.seixas --funding CNPq --start 2026-03-01 --end 2030-03-01
lps-member enrollment extend <enrollment_id> --end 2031-03-01
lps-member enrollment end <enrollment_id> [--date 2026-12-31]

# Títulos (acadêmicos e customizáveis)
lps-member title list [--category ACADEMIC_DEGREE|FACULTY_RANK|CUSTOM]
lps-member title create --code ENG_SR --name "Engenheiro Sênior" --abbr "Eng." --category CUSTOM
lps-member member add-title <username_ou_id> --title PHD --institution "COPPE/UFRJ" --primary

# Pré-registros (PREG)
lps-member preg list [--status PENDING]
lps-member preg show <preg_id>
lps-member preg submit --file novo_aluno.json
lps-member preg approve <preg_id> [--provision-hpc] [--provision-vpn]
lps-member preg reject <preg_id> --reason "Falta confirmação do orientador"
```

### 3.3 Projetos, Reformulações e Bolsas (`projects`)
```bash
# Projetos & Equipe N:N
lps-member project list [--status ACTIVE] [--group atlas] [--json|--csv]
lps-member project show <project_code_ou_id>
lps-member project create --code LPS-ATLAS-2026 --name "ATLAS HL-LHC Upgrade" --coordinator prof.silva --budget 450000.00 --start 2026-01-01 --end 2028-12-31
lps-member project add-member <project_code> <username> --role STUDENT --allocation 50 --start 2026-03-01
lps-member project remove-member <project_code> <username> --end 2026-12-31

# Reformulação de Projeto / Termo Aditivo (altera cotas, valores, prazo e cria novas bolsas)
lps-member project amend <project_code> --file reformulacao_01.json
lps-member project amendments <project_code>

# Modalidades e Cotas de Bolsas
lps-member scholarship type-list
lps-member scholarship type-create --code FAPERJ-PHD --name "Doutorado FAPERJ" --agency FAPERJ --value 3600.00 --months 24
lps-member scholarship grant-list [--project LPS-ATLAS-2026] [--status OPEN|PARTIALLY_USED]
lps-member scholarship grant-create --project LPS-ATLAS-2026 --code ATLAS-PHD-01 --type FAPERJ-PHD --quotas 24 --value 3600.00 --start 2026-03-01

# Atribuição e Substituição de Aluno na Mesma Bolsa
lps-member scholarship assign ATLAS-PHD-01 aluno.costa --quotas 24 --start 2026-03-01
lps-member scholarship substitute <assignment_id> --new-member diego.santos --effective-date 2027-03-01 --reason SUBSTITUTION
lps-member scholarship end <assignment_id> --date 2027-02-28 --reason GRADUATED
```

### 3.4 Billing e Prestação de Contas (`billing`)
```bash
# Folha mensal incremental de bolsas
lps-member billing payroll generate --month 2026-03 [--project LPS-ATLAS-2026]
lps-member billing payments list --month 2026-03 [--project LPS-ATLAS-2026] [--status PLANNED|PAID]
lps-member billing payments approve <payment_id>
lps-member billing payments mark-paid <payment_id> --ref "COPPETEC-202603-042"
lps-member billing payments reverse <payment_id> --reason "Desligamento retroativo comunicado após fechamento"

# Resumo financeiro & Prestação de Contas
lps-member billing summary <project_code> [--json]
lps-member billing report <project_code> --from 2026-01 --to 2026-12 --format csv -o prestacao_atlas_2026.csv
```

### 3.5 Contas HPC (Caloba) e OpenVPN (`hpc`)
```bash
# Contas HPC (cluster Caloba / auth-server)
lps-member hpc list [--cluster caloba] [--status ACTIVE] [--group atlas]
lps-member hpc provision <username> [--cluster caloba] [--groups lps,atlas] [--slurm-account lps] [--send-email]
lps-member hpc lock <username> --reason "Vínculo encerrado"
lps-member hpc unlock <username>
lps-member hpc reset-password <username> [--send-email]
lps-member hpc revoke <username> --force

# Credenciais VPN (vpn-server via openvpn_api)
lps-member vpn list [--status VALID]
lps-member vpn issue <username> [-o ./maria.silva.ovpn] [--send-email]
lps-member vpn recreate <username> [-o ./maria.silva.ovpn] [--send-email]
lps-member vpn revoke <username> --reason "Desligamento"

# Reconciliação de drift e jobs
lps-member sync reconcile [--dry-run] [--json]
lps-member sync jobs [--limit 20]
```

### 3.6 Artigos, Publicações e Teses (`publications`)
```bash
lps-member pub list [--author maria.silva] [--advisor jose.seixas] [--type THESIS_PHD] [--year 2026] [--group atlas] [--status PUBLISHED]
lps-member pub show <pub_id>
lps-member pub create --type JOURNAL_ARTICLE --title "..." --year 2026 --doi "10.1051/..." --authors "maria.silva:FIRST_AUTHOR,jose.seixas:CO_AUTHOR"
lps-member pub create-thesis --degree PHD --title "..." --student maria.silva --advisor jose.seixas --program "PEE/COPPE" --defense-date 2026-11-20
lps-member pub update <pub_id> --status PUBLISHED
lps-member pub export --format bibtex [--author maria.silva] [--year-from 2024] -o refs.bib
lps-member pub export --format csv [--group atlas] -o publicacoes.csv
```

### 3.7 Comunicações / E-mail (`communications`)
```bash
# Preview de destinatários antes de disparar
lps-member mail preview --group atlas --project LPS-MEND-2026
lps-member mail preview --all-active

# Enviar e-mail via cluster@lps.ufrj.br (BCC por padrão)
lps-member mail send --group atlas --subject "Manutenção programada Caloba" --body-file aviso.md
lps-member mail send --project LPS-MEND-2026 --subject "Reunião de acompanhamento" --body "Sexta às 14h."
lps-member mail history [--limit 20]
```

### 3.8 Admin — Integrações & Auditoria (`admin`)
```bash
lps-member admin integration list
lps-member admin integration set ldap --uri ldap://146.164.147.3 --base-dn dc=lps,dc=ufrj,dc=br
lps-member admin integration set kerberos_api --url http://146.164.147.3:8081 --realm LPS.UFRJ.BR
lps-member admin integration set openvpn_api --url http://146.164.147.6:8080
lps-member admin integration set smtp_google --sender cluster@lps.ufrj.br --host smtp.gmail.com --port 587
lps-member admin integration test <ldap|kerberos_api|openvpn_api|smtp_google> [--to admin@lps.ufrj.br]

lps-member audit list [--entity member] [--actor admin] [--since 2026-12-01] [--limit 50] [--json]
```

---

## 4. Exemplo de Uso em Python (`membership_api`)

```python
from membership_api import MembershipClient

with MembershipClient.from_env() as client:
    membros = client.list_members(group="atlas", active=True)
    for m in membros.items:
        print(m.preferred_username, m.display_name)

    bibtex = client.export_publications_bibtex(author="maria.silva")
    print(bibtex)
```

---

## 5. Códigos de Saída Padronizados

| Código | Significado |
| :--- | :--- |
| `0` | Sucesso |
| `1` | Erro genérico de cliente ou erro `5xx` na API |
| `2` | Erro de validação (`422` ou argumentos CLI inválidos) |
| `3` | Erro de autenticação ou permissão (`401` / `403`) |
| `4` | Recurso não encontrado (`404`) ou conflito (`409`) |
