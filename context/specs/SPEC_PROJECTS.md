# SPEC — Módulo `projects` (Projetos Multi-Fonte, Orçamento, Vagas RH/Bolsas/CLT e Reformulações)

Especificação funcional do domínio **Projetos, Equipes e Cotas de RH/Bolsas**, modelada diretamente a partir dos documentos reais do LPS/COPPETEC (`01 - Planejamento Orçamentário.xlsx`, `Plan Executivo-RH-27.570 e 27.814.xlsx` e `Tabela de Bolsas.pdf`).

---

## 1. Escopo

Cobre todo o ciclo de vida de projetos de pesquisa e P&D — **desde a proposta orçamentária inicial até a execução da equipe, gestão de bolsas/CLT por cotas e reformulações (termos aditivos)** — eliminando planilhas fragmentadas e erros de fórmula (`#REF!`).

---

## 2. Requisitos Funcionais

### PR-01 — Cadastro de Projetos Multi-Fonte (`projects` + `project_funding_sources`)
- Um projeto possui `code` único (ex.: `LPS-MEND-2026`), `name`, `description`, `coordinator_id`, `vice_coordinator_id`, `research_group_id`, `start_date`, `end_date`, `status` (`PLANNED | ACTIVE | PAUSED | COMPLETED | CANCELLED`).
- **Múltiplas Fontes / Contas COPPETEC (`project_funding_sources`):**
  - Um mesmo projeto pode combinar várias fontes financiadoras (ex.: **Petrobras — conta `27.570`** + **EMBRAPII — conta `27.814`**).
  - Cada fonte possui: `source_name`, `funding_agency_id`, `account_code` (ex.: `27.570`), `contracted_amount` (`NUMERIC(14,2)`), `is_fixed_cap` (`bool` — ex.: teto fixo EMBRAPII), `doa_rate` (`%` DOA), `cip_rate` (`%` CIP) e `fixed_monthly_fee` (ex.: Taxa EMBRAPII).

### PR-02 — Cronograma de Parcelas e Planejamento Orçamentário por Rubricas (`project_installments` + `project_budget_items`)
- Suporta o planejamento completo igual ao `01 - Planejamento Orçamentário.xlsx`:
  - **Parcelas Anuais/Periódicas (`project_installments`):** Parcela 1, 2, 3, 4... com valor previsto por fonte e consolidado.
  - **Rubricas Orçamentárias (`project_budget_items`):**
    - `EQUIPMENT` (Equipamentos e material permanente: item, descrição, quantidade, valor unitário, justificativa, rateio `%` por parcela);
    - `THIRD_PARTY_SERVICE` (Serviços de terceiros / consultoria / suporte TI / suporte ADM / parcerias internacionais);
    - `CONSUMABLES` (Material de consumo);
    - `TRAVEL_PER_DIEM` (Diárias) e `TRAVEL_TICKETS` (Passagens);
    - `PROTOTYPE` (Protótipo / unidade piloto);
    - `OVERHEAD_FEE` (DOA, CIP, Taxa EMBRAPII e outras despesas).
  - Gera automaticamente o **Sumário Contratado** e o **Cronograma de Desembolso** por fonte e total geral (exportável em CSV/JSON/XLSX).

### PR-03 — Equipe do Projeto N:N (`project_members`)
- Alunos, professores, pesquisadores e técnicos podem estar associados a **um ou mais projetos simultaneamente**.
- Campos: `project_id`, `member_id`, `project_role` (`COORDINATOR | VICE_COORDINATOR | RESEARCHER | STUDENT | DEVELOPER | COLLABORATOR`), `allocation_percent` (`0..100`), `start_date`, `end_date`, `status` (`ACTIVE | ENDED`).

### PR-04 — Modalidades de Bolsa e Planos de Benefícios CLT (`scholarship_types` + `clt_benefit_plans`)
- **`scholarship_types`:** catálogo configurável (`BOLSA_POS_DOC`, `PESQUISADOR_F_RECEM_MESTRE`, `PESQUISADOR_I_PROF_JR`, `BOLSA_IC`, `BOLSA_DOUTOR_I`, `BOLSA_DOUTOR_II`, `BOLSA_SERVIDOR`, `BOLSA_MESTRADO`, `CLT_JUNIOR`, `CLT_PLENO`, `CLT_SENIOR`, customizadas) com valor de referência, nível de titulação sugerido (`required_title_id`) e duração padrão.
- **`clt_benefit_plans`:** planos reutilizáveis (ex.: `Plano 1` com Vale-Transporte, `Plano 2` sem VT) armazenando `work_days_month`, `health_plan_value`, `meal_allowance_daily`, `transport_tickets_day`, `transport_ticket_value` e `encargos_rate` (`%`, ex.: `80.071%`).

### PR-05 — Vagas de RH / Cotas Fixas (`hr_positions` — Bolsas e CLT)
- Unifica **Bolsas** e **Posições CLT** vinculadas a uma `project_funding_source`:
  - Identificação: `item_code` / `sigitec_id` único no projeto (ex.: `Item 1`, `MEND 2`, `MEND 20`, `CFF 20`, `CFF 27R`), `responsible_professor_id` (professor responsável pela indicação/vaga), `required_title_id`, `education_requirement`, `weekly_hours` (`10h`, `20h`, `40h`).
  - `remuneration_type`: `BOLSA_ALUNO`, `BOLSA_PESQUISADOR`, `BOLSA_SERVIDOR`, `RESSARCIMENTO_BOLSA`, `COMPLEMENTACAO`, `CLT`.
  - **Cotas:** `initial_quotas`, `total_quotas` (após reformulações), `current_monthly_value`, `current_charges_benefits_monthly` (para CLT), `currency`.
  - **Complementação Multi-Fonte:** `complements_position_id` + `target_monthly_value` (ex.: vaga na EMBRAPII complementa a bolsa base na Petrobras até atingir o `Valor Target` de `Doutor II`).
  - **Progressão Anual CLT (`clt_yearly_schedule` JSONB):** suporta `hourly_rate` (HH), `monthly_hours`, `encargos_rate`, `benefit_plan_id` e reajuste previsto por ano do projeto (Ano 1, 2, 3, 4).
  - *Invariante:* `consumed_quotas <= total_quotas`; `remaining_quotas = total_quotas - consumed_quotas >= 0`.

### PR-06 — Workflow de Alocação, Substituição e Múltiplas Bolsas (`hr_assignments`)
- Vincula um `member_id` a uma `hr_position` com `ccp_code` (ex.: `CCP.75`), `start_date`, `planned_end_date`, `actual_end_date`, `allocated_quotas`, `monthly_value_override`, `weekly_hours_override`, `handler_note` (ex.: `"Pedido realizado (Secretaria)"`).
- **Máquina de Estados Real:**
  - Na vaga (`hr_positions.status`): `AWAITING_NOMINEE` (*Aguardando nome*) → `REQUESTED` (*Pedido realizado*) → `ACTIVE` (*Implementada*) → `EXHAUSTED` / `CANCELLED`.
  - Na atribuição (`hr_assignments.status`): `REQUESTED` → `ACTIVE` → `ENDED` / `CANCELLED` (com `end_reason`: `COMPLETED | SUBSTITUTION | GRADUATED | SWITCHED_GRANT | VALUE_CHANGE | DROPPED | SPLIT | PROJECT_AMENDMENT`).
- **Cenários Obrigatórios Suportados:**
  1. **Substituição na mesma cota:** Aluno A consome `N` cotas e sai (`ENDED`/`CANCELLED`) → a vaga retorna para `AWAITING_NOMINEE` com `remaining_quotas` intactas → Aluno B entra em nova `hr_assignment` (`replaced_by_assignment_id`) consumindo apenas o saldo restante!
  2. **Troca de faixa/valor do mesmo beneficiário:** encerra atribuição anterior (preservando cotas já pagas no valor antigo) e abre nova atribuição com novo valor a partir da competência futura.
  3. **Múltiplas bolsas por pessoa:** um mesmo aluno ou professor pode ter **1 ou mais `hr_assignments` ativas** em vagas distintas (ex.: bolsa base + complementação multi-fonte).

### PR-07 — Reformulações / Termos Aditivos (`project_amendments` + `hr_position_lineage`)
- Reformulações numeradas (`amendment_number = 1, 2, ...`) executadas em transação atômica, suportando:
  - **`QUOTA_ADJUST`**: somar ou reduzir cotas de vaga existente (bloqueado se resultar em `total_quotas < consumed_quotas`).
  - **`VALUE_ADJUST`**: alterar valor da cota a partir de `effective_month` (nunca retroativo em parcelas `PAID`).
  - **`CONVERT`**: converter uma vaga (ex.: Pós-Doc → 2 Mestrados com sufixo `R`) registrando origem → destino em `hr_position_lineage`.
  - **`SPLIT`**: dividir uma vaga cancelada/parcial em 2 ou mais novas vagas (ex.: divisão de cotas de um professor que saiu entre 2 novos professores).
  - **`NEW_FROM_REMAINDER`**: criar nova vaga consumindo saldo financeiro remanescente (`Resto`) de uma fonte.
  - **Prorrogação de vigência e ajuste orçamentário** (`new_end_date`, `budget_delta` por fonte).
