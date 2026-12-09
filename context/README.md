# Índice de Contexto de Engenharia (`context/`)

Este diretório centraliza o **contexto oficial, constituição, especificações funcionais, arquitetura modular, banco de dados, CLI, frontend, design de telas (UI) e estratégia de testes** do **LPS Membership**.

Tanto desenvolvedores quanto agentes de IA **DEVEM** consultar estes documentos antes de implementar funcionalidades, alterar migrações de banco ou modificar contratos REST/UI.

---

## Ordem Recomendada de Leitura

1. **[`CONSTITUTION.md`](CONSTITUTION.md)** — Princípios inegociáveis, stack obrigatória (`typer`, `typing`, `pydantic`, `fastapi`, `dash`), arquitetura modular por serviço (`membership`, `projects`, `billing`, `hpc`, `publications`, `communications`, `admin`), separação estrita Backend/Frontend e invariantes de segurança e imutabilidade contábil.
2. **[`SPECS.md`](SPECS.md)** — Índice mestre das **8 SPECs modulares** em [`specs/`](specs/) (`SPEC_MEMBERSHIP`, `SPEC_PROJECTS`, `SPEC_BILLING`, `SPEC_CLUSTER`, `SPEC_VPN`, `SPEC_PUBLICATIONS`, `SPEC_COMMUNICATIONS`, `SPEC_ADMIN`), matriz RBAC e roadmap em fases.
3. **[`ARCHITECTURE.md`](ARCHITECTURE.md)** — Arquitetura Hexagonal + DDD organizada em **Monólito Modular**, eventos de domínio, contratos REST `/api/v1/*` e adaptadores externos (`auth_api`, `openvpn_api`, Google SMTP).
4. **[`DATABASE.md`](DATABASE.md)** — Diagrama ER (PostgreSQL 16), especificação completa das tabelas, índices, `venue_details` em JSONB tipado e política de migrações Alembic.
5. **[`CLI.md`](CLI.md)** — Especificação do SDK Python (`membership_api`) e da CLI Typer/Rich (`lps-member`).
6. **[`FRONTEND.md`](FRONTEND.md)** — Arquitetura técnica do portal web em Plotly Dash (multi-página, cliente HTTP puro via `membership_api`, estado e segurança).
7. **[`UI_DESIGN.md`](UI_DESIGN.md)** — **SPEC de Desenho das Páginas** inspirada no **CERN GLANCE** (wireframes, navegação sidebar + breadcrumbs, busca global, paleta, badges e fluxos de tela).
8. **[`MOCK_DATA.md`](MOCK_DATA.md)** — **SPEC de Banco de Teste & Provedores Mock** (`PROVIDERS_MODE=mock` + dataset determinístico offline para interação imediata com a interface).
9. **[`TESTS.md`](TESTS.md)** — Pirâmide de testes automatizados, doubles/mocks, casos obrigatórios por módulo e critérios de aceite.

---

## Referências Científicas (CERN GLANCE)

Veja [`../docs/references/README.md`](../docs/references/README.md) para os 6 artigos oficiais do CERN Document Server (ALICE, ATLAS e LHCb) usados como inspiração direta.
