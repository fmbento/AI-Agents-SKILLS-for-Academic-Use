# scopus-research

A reusable agent skill that runs a complete **Scopus literature research**
from one input — your research topic — through browser-controlled Scopus,
ending with analyzed CSV deliverables, two literature-synthesis matrices and a
written literature review on disk.

Validated end-to-end on 2026-09-08 (topic: *AI for eldercare*, 138,573-doc
result set, 2,000-record export, 74-paper focused subset). Example outputs
from that run live in [`examples/`](examples/README.md).

## What it does

```
TOPIC ("aplicação de IA no cuidado de idosos")
  │
  ├─ 1. Builds an enriched Scopus advanced-search equation
  │      PT→EN + synonyms + wildcards + TITLE-ABS-KEY blocks; shows you first
  ├─ 2. Runs it in Scopus (your Chrome, your institutional session)
  │      and sorts results by RELEVANCE
  ├─ 3. Exports up to 2000 PUBLISHED records as CSV:
  │      Abstract + Author keywords + Indexed keywords + Include references
  ├─ 3b. Searches the PREPRINTS tab separately, relevance-sorted,
  │      and exports the top 10 as CSV
  ├─ 3c. Downloads the PDF of each of those 10 preprints
  │      (arXiv / SSRN / Research Square / … ; no paywall bypass)
  ├─ 4. Analyzes: top-20 most relevant, top-20 most-cited, top journals,
  │      years, keywords + top-10 most-mentioned references (Scopus links)
  ├─ 4c. Builds a literature-synthesis MATRIX for the 20 published papers
  ├─ 4d. Builds a literature-synthesis MATRIX for the 10 preprints
  │      (every row flagged [PREPRINT], not peer-reviewed)
  ├─ 5. Filters a focused subset (your key terms in title/abstract)
  │      → second CSV + stats
  └─ 6b. Writes a literature review (default English) where every claim
         carries its exact source excerpt, preprints are explicitly flagged
         as non-peer-reviewed, and a "Context Sources Used" appendix lists
         every excerpt per source
```

Deliverables land in `./pesquisas/scopus/<YYYY-MM-DD_HH-MM> - <topic>/`:

| File | Content |
|------|---------|
| `scopus_export_full.csv` | Published records (≤ 2000) |
| `scopus_preprints_full.csv` | Preprints (≤ `MAX_PREPRINTS`) |
| `preprints_pdf/#NN - <slug>.pdf` | Downloaded preprint PDFs |
| `preprints_manifest.csv` | Preprint ID, DOI, URL, PDF path, status |
| `scopus_<focus>_subset.csv` | Focused-keyword subset |
| `query.txt` | Final equation used |
| `matrix_published_20.md` | Synthesis matrix — 20 published papers |
| `matrix_preprints_10.md` | Synthesis matrix — 10 preprints (flagged) |
| `literature_review.md` | Literature review + context-sources appendix |
| `analysis_full_export.md` | Statistical analysis report |
| `analysis_subset.md` | Subset analysis report |

Every `.md` above gets a matching `.pdf`.

## The synthesis matrix

Both matrices use the same columns (ready to paste into Excel/Word):

`ID` · `Referência` · `Objetivo Principal` · `Tipo de Estudo` · `Abordagem`
(Quantitativa/Qualitativa/Mista) · `Universo/Amostra` · `Técnicas de Recolha de
Dados` · `Principais Resultados` · `Limitações Indicadas` · `Oportunidades de
Investigação` · `Ligação ao meu estudo` — plus any extra column genuinely
useful for the domain.

Fields that cannot be extracted from the available text are filled with
exactly **`Info ND`** — nothing is invented. Preprint rows additionally carry a
`[PREPRINT]` marker and their server/DOI, and the preprint matrix is titled
**"PREPRINTS — não peer-reviewed"**.

## Requirements

| Need | Details |
|------|---------|
| **Browser with a Scopus session** | Either **browse** (the OpenCode MCP extension, drives your real Chrome) or **Chrome + remote debugging** (`chrome://inspect/#remote-debugging` → tick "Allow remote debugging for this browser instance" → **fully restart Chrome**). The skill uses your real profile so your Scopus/institutional login survives. |
| **browser-harness** *(optional)* | Only if you prefer it over browse: `uv tool install --python 3.12 --upgrade --force browser-harness`, invoked as `browser-harness <<'PY' ... PY`. |
| **Scopus access** | Institutional (IP) or personal sign-in, visible in the user menu. |
| **Python 3** | Stdlib only — no extra packages (CSV analysis, PDF download via `urllib`). |
| **pandoc** *(for PDFs)* | `winget install --id JohnMacFarlane.Pandoc -e`. If xelatex is unavailable, the skill falls back to Chrome headless to print HTML→PDF. |

## Usage

Tell your agent, e.g.:

> Use the scopus-research skill on "digital twins for rehabilitation medicine"
> with focus terms: digital twin, rehabilitation, physiotherapy.

The skill accepts:

| Input | Default | Meaning |
|-------|---------|---------|
| `TOPIC` | — | Research subject; any language (Portuguese is enriched to English) |
| `FOCUS_TERMS` | derived | 3–6 key terms for the focused subset (shown to you first) |
| `MAX_EXPORT` | `2000` | Published-record export cap (Scopus per-run limit) |
| `MAX_PREPRINTS` | `10` | Most-relevant preprints to analyse and whose PDFs to download |
| `REVIEW_LANGUAGE` | `English` | Language of the written literature review |
| `OUT_ROOT` | `./pesquisas/scopus/` | Output root |

The agent shows you the built equation **before searching**, so you can tune
synonyms and blocks. If a search returns very few documents it reports the
count and asks — it does not silently broaden the equation.

## Scopus syntax it uses

- Field codes: `TITLE-ABS-KEY(...)`, `PUBYEAR`, `DOCTYPE`, `LANGUAGE`
- Boolean `AND` / `OR` / `AND NOT`; proximity `W/n` and `PRE/n`
- Wildcards `*` (any chars) and `?` (single char)
- `"exact phrases"` (stemmed) vs `{brace exact form}` (unstemmed)

## Honest limitations

- **2000-record cap per export.** For result sets larger than that, the export
  is a slice (of the current sort — relevance by default). Different sorts
  select different slices; the skill reports this caveat every time.
- **Preprints are not peer-reviewed.** They are searched on Scopus's separate
  *Preprints* tab, flagged `[PREPRINT]` in every matrix and every citation, and
  the review opens with a disclaimer. Treat their findings as provisional.
- **Preprint PDFs** are downloaded only from openly accessible sources
  (arXiv, SSRN, Research Square, Preprints.org, bioRxiv/medRxiv, TechRxiv).
  Paywalled or login-gated PDFs are recorded as `failed` with their landing
  URL — never bypassed.
- The **most-mentioned-references** ranking parses Scopus's textual `References`
  column. Author lists also use `;`, so the parser splits on reference
  boundaries (year-in-parentheses), not naively on `;`; odd formats can still
  over-segment, and fingerprints can false-merge similar titles.
- Scopus's UI changes: DOM ids validated on 2026-09-08 (`#searchfield`
  contenteditable, `#advSearch`, export dialog flow) are re-checkable against
  the "Search tips" panel if a step stops matching. The Export menu's
  `aria-controls` id changes on every load — the skill re-reads it.
- **Matrix extraction is limited by available text.** Without a full text, the
  matrix is built from title/abstract/keywords/references, so many cells become
  `Info ND` by design.

## Files

```
scopus-research/
├── SKILL.md            ← the skill (read this first as the agent)
├── README.md           ← this file
└── examples/
    ├── README.md                       ← example provenance + column reference
    ├── query.txt                       ← the validated equation
    ├── scopus_export_full_HEADER_ONLY.csv   ← first 10 rows of a real export
    ├── scopus_eldercare_subset_SAMPLE.csv   ← complete 74-row focused subset
    ├── analysis_full_export.md         ← Step-4 report from the real run
    └── analysis_subset.md              ← Step-6 report from the real run
```

## Sharing / installing

Copy the whole `scopus-research/` folder into any `.agents/skills/` directory
that your agent harness scans (e.g. `~/.agents/skills/`), then invoke it by
name. No dependencies beyond the requirements table.

---

# scopus-research (Documentação em Português)

Uma skill de agente reutilizável que executa uma **revisão de literatura no
Scopus** completa a partir de um único input — o teu tópico de investigação —
através da Scopus controlada por browser, terminando com ficheiros CSV
analisados, duas matrizes de síntese de literatura e uma revisão de literatura
escrita em disco.

Validada de ponta a ponta em 2026-09-08 (tópico: *IA para cuidado de idosos*,
conjunto de resultados com 138 573 documentos, export de 2 000 registos,
subconjunto focado de 74 artigos). Exemplos dessa execução estão em
[`examples/`](examples/README.md).

## O que faz

```
TÓPICO ("aplicação de IA no cuidado de idosos")
  │
  ├─ 1. Constrói uma equação de pesquisa avançada da Scopus enriquecida
  │      PT→EN + sinónimos + wildcards + blocos TITLE-ABS-KEY; mostra-ta primeiro
  ├─ 2. Executa-a na Scopus (o teu Chrome, a tua sessão institucional)
  │      e ordena os resultados por RELEVÂNCIA
  ├─ 3. Exporta até 2000 registos PUBLICADOS em CSV:
  │      Abstract + Author keywords + Indexed keywords + Include references
  ├─ 3b. Pesquisa o separador PREPRINTS em separado, ordenado por relevância,
  │      e exporta os 10 mais relevantes em CSV
  ├─ 3c. Descarrega o PDF de cada um desses 10 preprints
  │      (arXiv / SSRN / Research Square / … ; sem contornar paywalls)
  ├─ 4. Analisa: top-20 mais relevantes, top-20 mais citados, principais revistas,
  │      anos, palavras-chave + top-10 referências mais mencionadas (links Scopus)
  ├─ 4c. Constrói uma MATRIZ de síntese de literatura para os 20 artigos publicados
  ├─ 4d. Constrói uma MATRIZ de síntese de literatura para os 10 preprints
  │      (cada linha marcada [PREPRINT], não peer-reviewed)
  ├─ 5. Filtra um subconjunto focado (os teus termos no título/abstract)
  │      → segundo CSV + estatísticas
  └─ 6b. Escreve uma revisão de literatura (inglês por omissão) em que cada
         afirmação leva o excerto-fonte exato, os preprints são explicitamente
         assinalados como não peer-reviewed, e um anexo "Context Sources Used"
         lista todos os excertos por fonte
```

Os ficheiros são gravados em `./pesquisas/scopus/<AAAA-MM-DD_HH-MM> - <tópico>/`:

| Ficheiro | Conteúdo |
|----------|----------|
| `scopus_export_full.csv` | Registos publicados (≤ 2000) |
| `scopus_preprints_full.csv` | Preprints (≤ `MAX_PREPRINTS`) |
| `preprints_pdf/#NN - <slug>.pdf` | PDFs dos preprints descarregados |
| `preprints_manifest.csv` | ID, DOI, URL, caminho do PDF e estado de cada preprint |
| `scopus_<focus>_subset.csv` | Subconjunto focado por palavras-chave |
| `query.txt` | Equação final utilizada |
| `matrix_published_20.md` | Matriz de síntese — 20 artigos publicados |
| `matrix_preprints_10.md` | Matriz de síntese — 10 preprints (assinalados) |
| `literature_review.md` | Revisão de literatura + anexo de fontes de contexto |
| `analysis_full_export.md` | Relatório de análise estatística |
| `analysis_subset.md` | Relatório de análise do subconjunto |

Cada `.md` acima recebe um `.pdf` correspondente.

## A matriz de síntese

Ambas as matrizes usam as mesmas colunas (prontas para copiar para Excel/Word):

`ID` · `Referência` · `Objetivo Principal` · `Tipo de Estudo` · `Abordagem`
(Quantitativa/Qualitativa/Mista) · `Universo/Amostra` · `Técnicas de Recolha de
Dados` · `Principais Resultados` · `Limitações Indicadas` · `Oportunidades de
Investigação` · `Ligação ao meu estudo` — mais qualquer coluna extra
genuinamente útil para a área.

Os campos que não puderem ser extraídos do texto disponível são preenchidos
exatamente com **`Info ND`** — nada é inventado. As linhas de preprints levam
ainda um marcador `[PREPRINT]` e o respetivo servidor/DOI, e a matriz de
preprints tem o título **"PREPRINTS — não peer-reviewed"**.

## Requisitos

| Necessidade | Detalhes |
|-------------|----------|
| **Browser com sessão Scopus** | Ou **browse** (extensão MCP do OpenCode, conduz o teu Chrome real) ou **Chrome + remote debugging** (`chrome://inspect/#remote-debugging` → marcar "Allow remote debugging for this browser instance" → **reiniciar completamente o Chrome**). A skill usa o teu perfil real, para que o login Scopus/institucional se mantenha. |
| **browser-harness** *(opcional)* | Só se o preferires ao browse: `uv tool install --python 3.12 --upgrade --force browser-harness`, invocado como `browser-harness <<'PY' ... PY`. |
| **Acesso à Scopus** | Institucional (IP) ou login pessoal, visível no menu do utilizador. |
| **Python 3** | Apenas biblioteca padrão — sem pacotes extra (análise de CSV, download de PDFs via `urllib`). |
| **pandoc** *(para PDFs)* | `winget install --id JohnMacFarlane.Pandoc -e`. Se o xelatex não estiver disponível, a skill recorre ao Chrome headless para imprimir HTML→PDF. |

## Utilização

Diz ao teu agente, por exemplo:

> Usa a skill scopus-research sobre "digital twins for rehabilitation medicine"
> com termos de foco: digital twin, rehabilitation, physiotherapy.

A skill aceita:

| Input | Omissão | Significado |
|-------|---------|-------------|
| `TOPIC` | — | Tópico de investigação; qualquer língua (o português é enriquecido para inglês) |
| `FOCUS_TERMS` | derivados | 3–6 termos-chave para o subconjunto focado (mostrados primeiro) |
| `MAX_EXPORT` | `2000` | Limite de export de registos publicados (limite por execução da Scopus) |
| `MAX_PREPRINTS` | `10` | Preprints mais relevantes a analisar e cujos PDFs serão descarregados |
| `REVIEW_LANGUAGE` | `English` | Língua da revisão de literatura escrita |
| `OUT_ROOT` | `./pesquisas/scopus/` | Raiz de saída |

O agente mostra-te a equação construída **antes de pesquisar**, para poderes
ajustar sinónimos e blocos. Se uma pesquisa devolver muito poucos documentos,
reporta o número e pergunta — não alarga a equação silenciosamente.

## Sintaxe Scopus utilizada

- Códigos de campo: `TITLE-ABS-KEY(...)`, `PUBYEAR`, `DOCTYPE`, `LANGUAGE`
- Booleanos `AND` / `OR` / `AND NOT`; proximidade `W/n` e `PRE/n`
- Wildcards `*` (quaisquer caracteres) e `?` (um caractere)
- `"frases exatas"` (com stemming) vs `{forma exata entre chavetas}` (sem stemming)

## Limitações honestas

- **Limite de 2000 registos por export.** Para conjuntos maiores, o export é
  uma fatia (da ordenação atual — relevância por omissão). Ordenações
  diferentes selecionam fatias diferentes; a skill reporta este aviso sempre.
- **Os preprints não são peer-reviewed.** São pesquisados no separador
  *Preprints* da Scopus, assinalados `[PREPRINT]` em cada matriz e em cada
  citação, e a revisão abre com um aviso. Trata os seus resultados como
  provisórios.
- **Os PDFs de preprints** só são descarregados de fontes abertamente
  acessíveis (arXiv, SSRN, Research Square, Preprints.org, bioRxiv/medRxiv,
  TechRxiv). PDFs com paywall ou login ficam registados como `failed` com o
  URL da página — nunca são contornados.
- O ranking de **referências mais mencionadas** interpreta a coluna textual
  `References` da Scopus. As listas de autores também usam `;`, por isso o
  parser divide em fronteiras de referência (ano entre parênteses) e não
  ingenuamente em `;`; formatos estranhos podem ainda sobre-segmentar, e as
  fingerprints podem fundir títulos semelhantes.
- A UI da Scopus muda: os ids do DOM validados em 2026-09-08 (`#searchfield`
  contenteditable, `#advSearch`, fluxo do diálogo de export) são re-verificáveis
  no painel "Search tips" se um passo deixar de corresponder. O `aria-controls`
  do menu Export muda a cada carregamento — a skill volta a lê-lo.
- **A extração das matrizes é limitada pelo texto disponível.** Sem texto
  integral, a matriz é construída a partir de título/abstract/palavras-chave/
  referências, pelo que muitas células ficam `Info ND` por desenho.

## Ficheiros

```
scopus-research/
├── SKILL.md            ← a skill (lê este primeiro enquanto agente)
├── README.md           ← este ficheiro
└── examples/
    ├── README.md                       ← proveniência do exemplo + referência de colunas
    ├── query.txt                       ← a equação validada
    ├── scopus_export_full_HEADER_ONLY.csv   ← primeiras 10 linhas de um export real
    ├── scopus_eldercare_subset_SAMPLE.csv   ← subconjunto focado completo de 74 linhas
    ├── analysis_full_export.md         ← relatório do Passo 4 da execução real
    └── analysis_subset.md              ← relatório do Passo 6 da execução real
```

## Partilha / instalação

Copia a pasta `scopus-research/` inteira para qualquer diretório `.agents/skills/` que o teu harness de agente analise (por exemplo `~/.agents/skills/`) e invoca-a pelo nome. Sem dependências além da tabela de
requisitos.
