---
name: scopus-research
description: >
  Full Scopus literature-research workflow: build an enriched advanced-search
  equation from a research topic (any language, PT→EN enrichment), run the
  search relevance-sorted in Scopus via browser control, export up to 2000
  published records as CSV with abstracts, keywords and references, also
  search the Preprints tab and download the PDFs of the 10 most relevant
  preprints, analyze the CSV (top-cited papers, journals, years, keywords,
  most-mentioned references), produce two literature-synthesis matrices
  (one for the 20 published papers, one for the 10 preprints), write a
  literature review with inline source-context citations (preprints flagged
  as non-peer-reviewed), and save a focused-keyword subset CSV. Outputs go to
  ./pesquisas/scopus/<day-time> - <topic>/.
---

# Scopus Research Skill

End-to-end literature research on Scopus driven through browser control, from a
research topic (pergunta de investigação) to analyzed CSV deliverables, a
literature-synthesis matrix and a written literature review.

## Inputs

| Input | Required | Meaning |
|-------|----------|---------|
| `TOPIC` | yes | The research question subject. May be in Portuguese or any language; enrich to English. |
| `FOCUS_TERMS` | optional | Key terms that define the specific sub-field (e.g. a technique). Used only in Step 6 filtering. If not given, derive 3-6 terms from the TOPIC and confirm with the user. |
| `MAX_EXPORT` | optional | Export ceiling for published documents, default **2000** (Scopus CSV export maximum per run). |
| `MAX_PREPRINTS` | optional | Number of most-relevant preprints to analyse and whose PDFs to download, default **10**. |
| `REVIEW_LANGUAGE` | optional | Language of the written literature review, default **English** (pt-PT only on request). |
| `OUT_ROOT` | optional | Output root, default `./pesquisas/scopus/`. |

## Tools Required

- **browser control** — either `browse` (MCP tools under `tools.browse.*`, drives
  the user's real Chrome with their existing Scopus session) or
  **browser-harness** (`uv tool install --python 3.12 --upgrade --force
  browser-harness`, invoked as `browser-harness <<'PY' ... PY`). Helpers used:
  open/navigate, snapshot, click, fill, eval, wait_for, console.
- **python** (standard library only: `csv`, `re`, `collections`, `pathlib`,
  `datetime`, `urllib.request`) for CSV analysis, subset filtering, reference
  ranking, preprint PDF download and matrix generation.
- **pandoc** (+ `xelatex`, or Chrome/Edge headless as fallback) for the PDF
  companion of every Markdown report.
- **web_search / read_url** (backend search tools) — only to confirm Scopus
  operator syntax if unsure; do not use for the literature search itself
  (Scopus requires the institutional session).

## Prerequisites (validated on this machine)

1. A browser is connected and the user is authenticated on Scopus
   ("Signed in" or institution branding; the user menu shows their initials).
   - With **browse**: run the installer once (`irm
     https://opencode.ai/browse/install.ps1 | iex`), then `tools.browse.status`
     must report `connected: true`. If the login page appears, use
     `tools.browse.handoff` and wait for the user to sign in.
   - With **browser-harness**: Chrome must run with remote debugging enabled
     (`chrome://inspect/#remote-debugging` → tick "Allow remote debugging for
     this browser instance" → **full restart of Chrome**). If the daemon fails
     with `DevToolsActivePort not found`, guide the user through this. Never
     use a fresh/isolated profile unless the user accepts losing the session.
2. On Windows/PowerShell, heredocs (`<<'PY'`) do not work — write Python
   scripts to a file in the temp dir and run `python <file>`, or use
   `python -c` with carefully escaped quoting.

## Step 0 — Output directory

Create and remember the run directory (kebab-case topic slug):

```
python -c "from pathlib import Path; from datetime import datetime; d = Path('./pesquisas/scopus') / f'{datetime.now():%Y-%m-%d_%H-%M} - internal-self-monitoring-deceptive-alignment-llms'; d.mkdir(parents=True, exist_ok=True); print(d.resolve())"
```

All deliverables go here. Report the path to the user at the end.

## Step 1 — Build the search equation (do NOT search yet)

Produce a Scopus **advanced search** equation. Rules (Scopus syntax,
<https://dev.elsevier.com/documentation/ScopusSearchAPI.wadl> and the
"Search tips" panel on the advanced-search page):

- Field codes: `TITLE-ABS-KEY(...)` for topical blocks; `PUBYEAR`, `DOCTYPE`,
  `LANGUAGE` as optional limiters.
- Boolean: `AND`, `OR`, `AND NOT`; proximity: `W/n` (within n words, ordered),
  `PRE/n` (precede within n); wildcards `*` (any chars) and `?` (one char).
- **Exact phrases in double quotes**; multi-word expressions can also be
  braced (`{exact form}`) to disable stemming — prefer quotes for normal use.
- Enrichment (do this explicitly, then show the user before searching):
  1. Translate the TOPIC to English if given in Portuguese; keep PT synonyms
     only if the corpus may contain PT (Scopus is overwhelmingly English —
     add PT terms only on request).
  2. Add technical synonyms and variants: singular/plural, wildcarded stems,
     abbreviations and spellings (e.g. `artificial intelligence` OR `AI` —
     beware `AI` over-matching; test counts), British/American spellings,
     related techniques.
  3. Structure: 2-4 concept blocks of OR-groups joined by `AND` — e.g.
     `(concept-technology block) AND (population block) AND (context block)`.
  4. Show the equation + rationale to the user; let them adjust before
     running. Note the count from each block if useful.
- Example shape (from the validated session, topic "AI for elderly care"):

```
TITLE-ABS-KEY("artificial intelligence" OR "machine learning" OR "deep learning"
  OR robotics OR "assistive technology" OR "smart home")
AND TITLE-ABS-KEY(elderly OR "older adults" OR senior* OR geriatric*
  OR "aged population")
AND TITLE-ABS-KEY(eldercare OR "assisted living" OR healthcare
  OR "independent living" OR caregiving)
```

Save the final equation to `query.txt` in the run directory.

## Step 2 — Run the search, sorted by relevance (browser)

1. Open `https://www.scopus.com/search/form.uri?display=advanced`.
2. The query box is a **contenteditable div** `#searchfield`, NOT a textarea.
   Insert text with `execCommand` (raw value assignment does not register):

```js
const f = document.getElementById('searchfield');
f.focus();
document.execCommand('selectAll', false, null);
document.execCommand('insertText', false, QUERY_STRING);
f.dispatchEvent(new Event('input', {bubbles: true}));
```

3. Verify `document.getElementById('searchfield').innerText` equals the
   equation before submitting.
4. Click the submit button `button#advSearch` (`.click()` via eval, or the
   "Search" button in the accessible snapshot).
5. Wait for load; confirm URL starts with
   `https://www.scopus.com/results/results.uri` and read the document count
   from `document.body.innerText` ("N documents found").
6. **Sort by relevance** (the skill default): the sort control is a `<select>`
   whose options include `Relevance=r-f` — set `value='r-f'` + dispatch
   `change`, or navigate to the same URL with `sort=r-f` replacing
   `sort=plf-f`. Confirm the results header shows "Relevance". Relevance is
   the export order basis and the basis for the top-20 selection.
7. Screenshot evidence (optional, cheap): `Page.captureScreenshot`.

## Step 3 — Export published CSV (max 2000) with Abstract & keywords + references

UI path (validated): results toolbar → **Export** (button with
`aria-haspopup="menu"`) → format tiles **CSV** / RIS / BibTeX / Plain text →
panel "What information do you want to export?":

1. Click the toolbar **Export** button (it has `aria-haspopup="menu"` and an
   `aria-controls` pointing to the menu; there are other `aria-haspopup="menu"`
   buttons — pick the one whose text is exactly "Export"). It may be below the
   fold: scroll into view before clicking.
2. Click the **CSV** tile inside the opened menu.
3. Scope radio: choose **"Documents"** (not "All documents on this page"),
   then fill the visible `input[type=number]` (aria-label **"To"**) with
   `MAX_EXPORT`, and **also fill `input[aria-label="from"]` with `1`** — if
   "from" is empty the final Export button stays disabled.
4. Tick **all** checkboxes under **"Abstract & keywords"**: Abstract, Author
   keywords, Indexed keywords.
5. Tick **"Include references"** under **"Other information"** — this adds
   the References field used in Step 5 for the most-mentioned-references
   ranking.
6. Click the dialog's **Export** button — it is the button whose first text
   line is exactly "Export" (the panel header button also contains the word
   Export — do not click that). Check `disabled` via eval before clicking.
7. The dialog may show "You need a valid selection to be able to export"
   inside the button while remaining enabled — that is a quirk; the export
   proceeds. **But** if the button is `disabled: true`, the range is invalid:
   the "To" value must not exceed the result count (e.g. 6 results → use
   "from 1, to 6"); fix the inputs, not the click.
8. Poll the browser's download directory (usually `~/Downloads`) for
   `scopus_export_*.csv` until no `*.crdownload` remains (large exports take a
   minute or two).
9. Move the CSV into the run directory (Step 0) as `scopus_export_full.csv`
   and validate: header + N rows, 22-23 columns, `Abstract` and `References`
   headers present. Read with `encoding='utf-8-sig'` (Scopus emits BOM).

Known export quirks:
- Dialog panels use `position:fixed` → `offsetParent` is null; detect
  visibility via `getBoundingClientRect().width > 0` instead.
- Persistent JS contexts: wrap snippets in IIFEs and never redeclare
  top-level `const`.
- The menu's `aria-controls` id changes between page loads — re-read it from
  the Export button before clicking instead of hard-coding it.
- If the panel closes between actions, re-open Export → CSV and configure
  everything (radio, from/to, checkboxes) in one eval call.

## Step 3b — Search and export PREPRINTS (top `MAX_PREPRINTS`, default 10)

Scopus exposes preprints on a separate results tab (**"Preprints Beta"**) that
is not included in the published Documents export.

1. On the results page, switch to the **"Preprints"** tab (in the accessible
   snapshot it is a `tab` element next to "Documents" / "Secondary documents").
   If the tab does not exist, report to the user that this Scopus tenant has no
   preprint coverage and skip Steps 3b/3c/4d (keep a note in the report).
2. Read the preprint count from the page.
3. **Sort by relevance** exactly as in Step 2 (`sort=r-f`) — the top 10 must be
   the most relevant, not the newest.
4. Export a CSV of the preprints with the same fields as Step 3 (CSV →
   Documents → from `1` to `MAX_PREPRINTS` → Abstract, Author keywords,
   Indexed keywords, Include references) and save as
   `scopus_preprints_full.csv` in the run directory.
5. Validate the file (header + rows, `Abstract` present). If the export panel
   refuses a range larger than the preprint count, clamp to the count.

## Step 3c — Download the preprint PDFs

For the top `MAX_PREPRINTS` preprints (relevance order):

1. Determine the PDF source for each row, in this priority:
   - `Link` column (Scopus full-text link), when it resolves to a PDF;
   - an explicit PDF URL in the record page;
   - a preprint-server landing page (arXiv, SSRN, Research Square, Preprints.org,
     bioRxiv/medRxiv, TechRxiv) found from the DOI/`Link`/record page, then its
     `/pdf` or "Download PDF" link;
   - if the record is an arXiv DOI (`10.48550/arXiv.*`), the canonical PDF is
     `https://arxiv.org/pdf/<id>`.
2. Download with `urllib.request` (stdlib) into
   `<run dir>/preprints_pdf/#NN - <short-slug>.pdf`. Set a normal browser
   `User-Agent`; follow redirects. For arXiv add a small delay between requests.
3. Validate each file: `%PDF` magic bytes and size > 20 KB. Record
   `downloaded` / `failed` / `paywalled` per preprint.
4. Never bypass paywalls or login walls: if the PDF needs authentication, mark
   it `failed (auth)` and record the landing-page URL instead.
5. Write `preprints_manifest.csv` with: ID, title, authors, year, DOI, landing
   URL, PDF path, status. Report the manifest to the user.

## Step 4 — Analyze the full export (python, stdlib only)

Read with `encoding='utf-8-sig'`. Produce a written summary for the user:

0. **Top 20 most relevant FIRST** — when the export is relevance-sorted,
   the first 20 rows of the CSV are Scopus's own relevance ranking. Report
   them as a table **before** the most-cited table, noting that relevance
   favors dense term matches (recent conference papers with 0 citations
   appear) — it is a matching-quality ranking, not an impact ranking. These
   are the 20 published papers used in Step 4c.
1. **Top 20 most-cited** (sort by `Cited by` desc, tie-break `Year` desc).
   For each: title, year, journal, citations, and links (Step 4b).
2. **Most frequent journals** (`Source title` counter, top 15).
3. **Publication years** (`Year` counter sorted by year).
4. **Keywords**: split `Author Keywords` and `Index Keywords` on `;`,
   lowercase, trim, count separately (top 15 each).
5. **Document types** and **Open Access** split.
6. Note the sort caveat honestly: a relevance-sorted 2000-slice covers the
   most relevant records, not the full corpus; say so in the report.

### 4b — Permanent links (exact formats, validated)

- **Scopus record link:** `https://scopus.com/record/display.uri?eid=<EID>`
  (EID column, e.g. `2-s2.0-85064016092`).
- **Full text / source link:** the DOI column → `https://doi.org/<DOI>`
  (strip anything after the first whitespace and trailing dots). Only emit
  a DOI link when a DOI actually exists in the row; conference/book rows
  often have none.

## Step 4c — Synthesis matrix for the 20 published papers

Build a **literature-synthesis matrix** (Markdown table, ready to paste into
Excel/Word) for the **top 20 most relevant published records** (first 20 rows
of the relevance-sorted `scopus_export_full.csv`).

For each record analyse metadata **and content** (title, abstract, keywords,
references, and — where already available — the full text/PDF) and fill:

| Column | Content |
|--------|---------|
| **ID** | Sequential code `#01`, `#02`, … |
| **Referência** | Author(s), Year and Title |
| **Objetivo Principal** | Central purpose of the study |
| **Tipo de Estudo** | Generic methodology (Estudo de caso, Experimental, Revisão, Sondagem/Inquérito, Benchmark, Survey, Estudo teórico, …) |
| **Abordagem** | Quantitativa / Qualitativa / Mista |
| **Universo/Amostra** | What or who was analysed (e.g. 200 participants, 18 LLMs, 14,381 samples, 50 documents) |
| **Técnicas de Recolha de Dados** | Instruments (Questionário, Entrevistas, Benchmarks, Dados secundários, Simulações, Anotação manual, …) |
| **Principais Resultados** | Most important findings and figures |
| **Limitações Indicadas** | Weaknesses stated by the authors themselves |
| **Oportunidades de Investigação** | Research opportunities identified by the authors (extra to the work done) |
| **Ligação ao meu estudo** | Analytical cross-reference with the user's TOPIC and objective: theoretical grounding, hypothesis validation, replicable methodology, or comparison baseline for future results |

Rules:
- Extract **rigorously**; do not invent. If a field cannot be extracted from the
  available text, write exactly **`Info ND`**.
- Add any extra column genuinely useful for this domain (e.g. *Métricas*,
  *Modelos/LLMs avaliados*, *Dataset*, *Dimensões de análise*) — but keep the
  required columns above, in that order.
- One row per paper, IDs matching the CSV row order (relevance order).
- Include the DOI/Scopus link under the reference cell when available.
- Save the table as `matrix_published_20.md` in the run directory.

## Step 4d — Synthesis matrix for the `MAX_PREPRINTS` preprints

Same matrix structure and same `Info ND` rule, for the **top `MAX_PREPRINTS`
(10) most relevant preprints** from `scopus_preprints_full.csv` (relevance
order). Use the downloaded PDFs (Step 3c) as the primary source when available;
otherwise use abstract + keywords.

Additional rules for preprints:
- Prefix the table title with **"PREPRINTS — não peer-reviewed"** and add a
  `Preprint` note row/badge per record (e.g. server name + DOI/URL).
- Every row must carry a visible marker `[PREPRINT]` in the Referência cell.
- If a PDF was not downloaded, say so in the reference cell and derive fields
  from the abstract only (marking uncertain fields as `Info ND`).
- Save as `matrix_preprints_10.md` in the run directory.

## Step 5 — Most-mentioned references (top 10)

Use the `References` column (only present if Step 3.5 was done). Scopus
reference strings look like:

```
Author, Year, Title, Journal, Volume(Issue), Pages, Publisher. DOI, [etc]
```

Strategy (heuristic but robust):
1. Scopus separates references with `;` but **author lists also use `;`** — do
   not split naively. Split on reference boundaries instead: `), ` / `);` /
   `). ` (end of the year-in-parentheses), or parse with a regex that captures
   `Author list, Title, (Year)` units. Accept minor over-segmentation.
2. Normalize each reference string: lowercase, strip numbers/punctuation,
   collapse whitespace; fingerprint by the quoted title when present, else
   first 80 chars.
3. Count across all rows; report the **top 10 most-mentioned references**
   with: reference string, count of citing papers in this corpus, and a
   **"Resolve via" column with TWO links** built from the reference's title
   fragment:
   - Google exact-title search:
     `https://www.google.com/search?q=<url-encoded "title fragment">`
   - Scopus title search (relevance-sorted):
     `https://www.scopus.com/results/results.uri?sort=r-f&src=s&sot=a&sdt=a&s=TITLE-ABS-KEY%28%22<url-encoded fragment>%22%29`
   **Only emit `doi.org` links when a DOI is literally present in the
   reference string** — validated runs showed Scopus reference strings carry
   **no DOIs**; never fabricate `doi.org` URLs.
4. State the method + caveats in the report (over-segmentation, fingerprint
   false-merges, missing DOIs → resolve links instead).

## Step 6 — Focused subset CSV

Filter rows whose **Title or Abstract** mentions the `FOCUS_TERMS`
(word-boundary regex, case-insensitive; include inflections):

```python
import re
terms = {
  'eldercare': r'\belder[\s-]?care\b',
  'assisted living': r'\bassisted\s+living\b',
}
blob = (r['Title'] + ' ' + (r['Abstract'] or '')).lower()
matched = [r for r in rows if any(re.search(rx, blob) for rx in terms.values())]
```

Write `scopus_<focus>_subset.csv` in the run dir (same columns), and report:
- match counts per term (explicitly flag terms with **0 matches**),
- top 10 cited in subset,
- top journals / years / doc types / OA split / top author keywords,
- always `subset N of M papers` framing.

## Step 6b — Literature review document

Write `literature_review.md` in the run directory, in `REVIEW_LANGUAGE`
(default **English**), synthesising the published papers **and** the preprints
from the matrices of Steps 4c/4d.

Hard requirements:
1. **Every claim carries an inline citation with the source context** — quote
   the exact fragment used, e.g. *"captures the key dimensions of variation
   for LLM deception"* (Dung, 2026, Abstract). Never paraphrase without the
   supporting excerpt.
2. **Preprints are always flagged**: every citation of a preprint must state
   `[PREPRINT — não peer-reviewed]` inline, and the review must open with a
   short disclaimer that preprints have not undergone peer review and may
   contain errors.
3. **Section "Context Sources Used"** at the end of the document: list every
   excerpt used, grouped by source, with a clear `PREPRINT` / `PUBLISHED`
   badge per source and its DOI/URL.
4. Structure: Introduction → thematic sections → Synthesis (cross-cutting
   themes, gaps, future directions) → References (DOIs/EIDs) → Context
   Sources Used.
5. Do not overstate: separate what published peer-reviewed work supports from
   what only preprints suggest.

## Step 7 — Deliverables checklist (report to user)

In the run directory `./pesquisas/scopus/<day-time> - <topic>/`:
- [ ] `scopus_export_full.csv` (published, ≤2000 records)
- [ ] `scopus_preprints_full.csv` (preprints, ≤MAX_PREPRINTS)
- [ ] `preprints_pdf/#NN - <slug>.pdf` + `preprints_manifest.csv`
- [ ] `scopus_<focus>_subset.csv` (focused filter)
- [ ] `query.txt` (final equation used)
- [ ] `matrix_published_20.md` (synthesis matrix, 20 published)
- [ ] `matrix_preprints_10.md` (synthesis matrix, 10 preprints, flagged)
- [ ] `literature_review.md` (+ PDF)
- [ ] analysis summary in chat (top-20, journals, years, keywords,
      top-10 references with links, subset stats, preprint download status)

Report all file paths, the record counts, the preprint PDF success/failure
tally, and the caveats about the 2000-record ceiling vs. the full result count
and about preprints not being peer-reviewed.

## Analysis deliverables as markdown plus PDF

Every final Markdown report (`analysis_full_export.md`, `analysis_subset.md`,
`matrix_published_20.md`, `matrix_preprints_10.md`, `literature_review.md`)
gets a matching PDF in the same run directory.

PDF route (validated on Windows):
1. `pandoc <file>.md -o <file>.html --standalone --toc --toc-depth=3`
   (pandoc installs via `winget install --id JohnMacFarlane.Pandoc -e`; on
   Windows the binary lands in `%LOCALAPPDATA%\Pandoc\pandoc.exe` and needs an
   explicit PATH entry in the current shell).
2. If `xelatex` is available but a `.sty` is missing (e.g. `caption.sty` from an
   outdated TinyTeX), do **not** block: fall back to a headless browser:
   `chrome --headless=new --disable-gpu --no-sandbox --print-to-pdf=<file>.pdf "file:///<url-encoded path>/<file>.html"`.
   Use `%20` for spaces in the file URL; give the browser a few seconds.
3. `Utils/scripts/generate_pdf.py` (pandoc + xelatex) may be used when the TeX
   distribution is complete. If no route works, keep the Markdown and record
   the PDF as **pending** rather than silently skipping.

Do not generate PDFs while the analysis is still in progress or while waiting
for a substantive user decision about scope, focus terms or export size.

## Session-validated pitfalls

- **File-tool vs shell CWD divergence:** in some agent harnesses the file
  write tool resolves relative paths against the **project root**, while
  shell commands run in the session CWD. Write run artifacts with absolute
  paths and verify.
- Relevance sort control: a `<select>` with `Relevance=r-f` — set `value='r-f'`
  + dispatch `change`; URL then shows `sort=r-f`. Options observed: `plf-f`
  (Date newest), `plf-t` (Date oldest), `cp-f` (Cited by highest), `r-f`
  (Relevance).
- Enrichment can over-match: `rehabilitat*` pulled bridge/infrastructure
  "rehabilitation" into a clinical corpus; `patient-specific model*` pulled
  pre-DT vascular modeling. Check the top-20 for off-domain papers and propose
  `AND NOT` blocks or subject-area limiters to the user.
- Small result sets are normal for narrow topics: do not "fix" a 6-result
  search by silently broadening it — report the count and ask.
- `#searchfield` is contenteditable — `execCommand('insertText')` only.
- Submit button is `button#advSearch` (or the "Search" button in the snapshot).
- Export: the toolbar button has `aria-haspopup="menu"`; several buttons share
  that attribute, so select by exact text "Export". Its `aria-controls` id
  changes per load.
- Export dialog: CSV tile → radio "Documents" → `input[aria-label="from"]` = 1
  → `input[aria-label="To"]` = min(MAX, result count) → checkboxes by exact
  label → dialog "Export" button (first line exactly "Export"). A `disabled`
  button means the range is invalid, not that the export is broken.
- `offsetParent` lies inside `position:fixed` dialogs; use bounding rect.
- Downloads land in the user's Downloads folder as
  `scopus_export_<Mon D-YYYY>_<uuid>.csv`; move them into the run dir.
- Always `encoding='utf-8-sig'` for Scopus CSVs.
- Preprints tab ("Preprints Beta") must be searched and exported separately —
  they never appear in the Documents export.
- Preprint PDFs: arXiv DOI `10.48550/arXiv.*` → `https://arxiv.org/pdf/<id>`.
  Respect paywalls; mark failures instead of retrying loops.
- 138k+ result sets export at most 2000/run — do not try to loop exports to
  beat the cap without the user asking; different sorts select different
  slices (say this in the report).
