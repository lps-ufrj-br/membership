# SPEC — Módulo `billing` (Livro-Razão Incremental, Folha de Bolsas/CLT e Prestação de Contas)

Especificação funcional do domínio financeiro **Billing & Prestação de Contas**, garantindo rastreabilidade contábil completa por projeto, fonte financiadora, vaga/bolsa e beneficiário.

---

## 1. Princípio Fundamental: Contabilidade Incremental e Imutável

- **Nenhum lançamento efetivado (`PAID`) pode ser sobrescrito ou apagado.**
- Toda troca de aluno, mudança de valor, reformulação de cotas ou estorno gera **novos registros incrementais**, garantindo que uma prestação de contas tirada hoje ou daqui a 3 anos reproduza exatamente o centavo pago em cada competência mensal.
- Todos os cálculos financeiros utilizam estritamente `Decimal` em Python e `NUMERIC(12,2)` / `NUMERIC(14,2)` no PostgreSQL.

---

## 2. Requisitos Funcionais

### B-01 — Livro-Razão Mensal de RH (`hr_payments` — Bolsas e CLT)
- Cada competência mensal (`reference_month = YYYY-MM-01`) por atribuição ativa gera um lançamento em `hr_payments`:
  - `project_id`, `funding_source_id`, `position_id`, `assignment_id`, `member_id`, `ccp_code`
  - `reference_month` (`DATE`, 1º dia do mês)
  - `entry_kind`: `REGULAR | ADJUSTMENT | REVERSAL` (`parent_payment_id` obrigatório em `ADJUSTMENT`/`REVERSAL`)
  - `quota_fraction` (`NUMERIC(4,2)`, ex.: `1.00`, `0.50`, ou `-1.00` em estorno)
  - `base_amount` (valor da bolsa ou salário CLT — **snapshot imutável na competência**)
  - `charges_benefits_amount` (encargos + benefícios CLT — `0.00` para bolsas)
  - `total_amount` (`base_amount + charges_benefits_amount`)
  - `status`: `PLANNED | APPROVED | PAID | CANCELLED`
  - `paid_at`, `payment_ref` (nº ordem COPPETEC / comprovante bancário), `notes`.
- **Unicidade:** apenas 1 lançamento `REGULAR` não-cancelado por `(assignment_id, reference_month)`.

### B-02 — Geração de Folha Mensal e Regras de Alteração
- **`generate_payroll(reference_month, project_id?)`:** gera automaticamente parcelas `PLANNED` para todas as `hr_assignments` com status `ACTIVE` na competência, respeitando `remaining_quotas` de cada vaga e aplicando automaticamente a faixa anual vigente (para CLT) ou reajustes efetivos a partir de `effective_month`.
- **Saída / Substituição no meio do projeto:**
  - Parcelas `PAID` do Aluno A permanecem congeladas no histórico.
  - Parcelas `PLANNED` futuras do Aluno A são marcadas `CANCELLED`, devolvendo imediatamente as cotas ao saldo da vaga para o Aluno B.
- **Estorno (`reverse_payment`):** para corrigir um pagamento já marcado `PAID`, cria lançamento `REVERSAL` com `quota_fraction = -original` e `total_amount = -original`, ligado a `parent_payment_id` e exigindo `notes` (justificativa).

### B-03 — Despesas de Rubricas Não-RH (`budget_expenses`)
- Registra empenhos e pagamentos das demais rubricas (`Equipamentos`, `Serviços de Terceiros`, `Material de Consumo`, `Diárias`, `Passagens`, `Protótipos`, `DOA`, `CIP`, `Taxa EMBRAPII`), vinculados a `project_id`, `funding_source_id`, `budget_item_id` e `installment_number`, com `status` (`PLANNED | COMMITTED | PAID | CANCELLED`), `invoice_ref` e `paid_at`.

### B-04 — Consolidação Financeira em Tempo Real (Por Fonte e Total do Projeto)
Para cada `project_funding_source` (ex.: `27.570 Petrobras`, `27.814 EMBRAPII`) e para o projeto consolidado, o módulo calcula:
- **`contracted_amount`**: valor contratado (inicial + soma de `budget_delta` das reformulações).
- **`executed_amount`**: soma de `hr_payments` (`PAID` + `ADJUSTMENT`/`REVERSAL`) + `budget_expenses` (`PAID`).
- **`committed_amount`**: soma de `hr_payments` (`PLANNED`/`APPROVED`) + `budget_expenses` (`COMMITTED`).
- **`remainder_balance` (`Resto`)**: `contracted_amount - executed_amount - committed_amount` (exatamente o controle de "Resto" ao centavo usado nas abas `Embrapii` e `Equipe`!).
- **Resumo de Cotas:** `total_quotas`, `consumed_quotas`, `committed_quotas`, `available_quotas` por vaga, por categoria e por fonte.
- **Projeção / Burn-Rate:** desembolso mensal realizado vs projetado mês a mês até o `end_date` do projeto.

### B-05 — Exportação de Prestação de Contas
- Exportação filtrável por projeto, fonte (`account_code`), intervalo de competências, categoria ou membro em **CSV**, **JSON** e **XLSX**:
  1. **Folha Analítica de RH (Bolsas + CLT):** `CCP`, `ID SIGITEC`, beneficiário, competência, cota, valor, encargos, status, comprovante.
  2. **Histórico de Reformulações & Substituições:** quem entrou, quantas cotas consumiu, quem substituiu, conversões e splits (`R`).
  3. **Sumário por Rubrica e Cronograma de Parcelas:** espelhando as abas `Sumário` e `Parcelas` do planejamento orçamentário.
