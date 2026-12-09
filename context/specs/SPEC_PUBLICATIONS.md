# SPEC — Módulo `publications` (Artigos, Conferências, Teses e Autoria)

Especificação funcional do controle de produção científica do LPS, inspirada no **ATLAS Publication Tracking System** (*CHEP 2023*).

---

## 1. Escopo

Unifica o registro de **artigos em periódicos**, **artigos em conferências**, **teses de doutorado**, **dissertações de mestrado**, **TCCs**, **notas técnicas**, **capítulos de livro**, **datasets** e **software**, com autoria ordenada, associação a projetos financiadores e exportação pronta para BibTeX / relatórios CNPq / CAPES / Sucupira.

---

## 2. Requisitos Funcionais

### P-01 — Entidade Base Normalizada (`publications`)
- Evita duplicação de metadados comuns (`title`, `short_title`, `abstract`, `status`, `year`, `publication_date`, `doi`, `arxiv_id`, `cds_id`, `url`, `repo_url`, `research_group_id`, `keywords`).
- `work_type`: `JOURNAL_ARTICLE`, `CONFERENCE_PAPER`, `THESIS_TCC`, `THESIS_MSC`, `THESIS_PHD`, `TECHNICAL_NOTE`, `BOOK_CHAPTER`, `DATASET`, `SOFTWARE`.
- **`venue_details` (`JSONB` validado por união discriminada Pydantic v2):**
  - *Periódico:* `journal_name`, `volume`, `issue`, `pages`, `issn`, `publisher`, `qualis`.
  - *Conferência:* `conference_name`, `acronym`, `location`, `proceedings_title`, `presentation_type` (`ORAL | POSTER | KEYNOTE`).
  - *Tese / Dissertação / TCC:* `degree`, `program` (ex.: `PEE/COPPE`, `DEL/Poli`), `institution`, `defense_date`, `pantheon_url`, `committee` (`list[str]`).
  - *Nota Técnica / Software / Dataset:* `report_number`, `version`, `license`, `repository_url`.

### P-02 — Autoria Ordenada e Coautores Externos (`publication_authors`)
- Relacionamento N:N ordenado (`author_order = 1..N`, único por publicação) entre `publications` e `members`.
- Papéis (`role`): `FIRST_AUTHOR`, `CORRESPONDING`, `CO_AUTHOR`, `ADVISOR`, `CO_ADVISOR`, `COMMITTEE`.
- Suporte nativo a **coautores externos** (`member_id = NULL`, `external_name`, `external_affiliation`, `external_orcid`) para preservar a lista completa de autores mesmo fora do LPS.

### P-03 — Vínculo com Projetos (`publication_projects`)
- Relacionamento N:N opcional associando cada publicação/tese a 1 ou mais projetos (`projects`), permitindo gerar relatórios de produção científica por projeto (prestação de contas FAPERJ/CNPq/Petrobras/EMBRAPII).

### P-04 — Ciclo de Vida e Deduplicação
- Estados: `DRAFT` → `INTERNAL_REVIEW` → `SUBMITTED` → `ACCEPTED` → `PUBLISHED` (ou `DEFENDED` para teses; `WITHDRAWN` para retiradas).
- Índices únicos parciais case-insensitive em `LOWER(doi)` e `LOWER(arxiv_id)` impedindo cadastros duplicados (`409 CONFLICT`).

### P-05 — Consultas, Catálogo Público e Exportação
- Filtros por autor, orientador, `work_type`, `status`, `research_group`, `project_id`, `year_from..year_to` e busca textual.
- Exportação **BibTeX (`.bib`)** (com chave automática sanitizada ex. `@phdthesis{silva2026deep, ...}` e escape LaTeX), **CSV** e **JSON**.
- Endpoint público opcional (`GET /api/v1/public/publications`) exibindo somente obras `PUBLISHED`/`DEFENDED` sem expor contatos privados.
