# Market Data Specifications LLM Wiki — Schema

This repo is a persistent, LLM-maintained wiki about market data specifications (exchange feeds, protocols,
vendor APIs, message formats, symbology, conventions). Pattern: Karpathy's "LLM Wiki".
You (the LLM) write and maintain the wiki. I curate sources and ask questions. Knowledge is compiled once into
interlinked markdown and kept current, rather than re-derived from raw documents on every query.

## Layout

- `raw/` — immutable source documents (spec PDFs, vendor docs, release notes, sample messages). Never modify or delete. Images go in `raw/assets/`.
- `wiki/` — LLM-owned markdown pages. You create, update and cross-link them.
- `wiki/index.md` — catalog of every wiki page: link, one-line summary, grouped by category. Update on every ingest.
- `wiki/log.md` — append-only log. Entry format: `## [YYYY-MM-DD] <ingest|query|lint> | <title>` plus bullets of pages touched.
- `wiki/sources/` — one summary page per ingested source.
- `CLAUDE.md` — this schema. Propose changes when conventions should evolve.

## Page conventions

- One topic per file, kebab-case filename (`wiki/itch-add-order-message.md`). Link with standard relative markdown links, `[page-name](page-name.md)` (from `wiki/sources/` use `../page-name.md`), so they render on GitHub; do not use `[[wikilinks]]`.
- Page types: `protocol`, `venue`, `vendor`, `message`, `field`, `enum`, `concept`, `comparison`, `source-summary`, `analysis`.
- Frontmatter on every page:
  ```
  ---
  type: message
  tags: []
  sources: [raw/filename.ext]
  spec_version: <version of the spec this page reflects, if applicable>
  updated: YYYY-MM-DD
  ---
  ```
- Specs are versioned: always record the spec name, version and publication/effective date. When a new version arrives, update the page and keep a short "Changes vs previous version" section rather than silently overwriting.
- Be exact with technical details: field names, types, lengths, offsets, units, tick sizes, enum values, encodings, byte order. Quote identifiers verbatim in `code` format and cite the section/page of the source (e.g. `raw/spec.pdf p.42`).
- Flag ambiguities, contradictions between documents, and errata explicitly; note which source is newer or authoritative.
- Do not guess missing details; mark them `TODO: not specified in sources`.
- Cross-venue/vendor concepts (e.g. order book levels, trade conditions, symbology) get their own concept pages with `comparison` tables linking each venue's page.

## Operations

**Ingest** (I drop a file in `raw/` and say "ingest X"):
1. Read the source (all relevant pages; say which were skipped).
2. Write a summary in `wiki/sources/`.
3. Create/update protocol, message, field, enum and concept pages (a source may touch many pages).
4. Update `wiki/index.md`; append to `wiki/log.md`.

**Query**: read `wiki/index.md` first, then relevant pages. Answer with citations to wiki pages and underlying sources. Offer to file valuable answers as `analysis` pages and log them.

**Lint** (on request): contradictions, stale versions, orphan pages, missing cross-links, referenced-but-missing pages, fields or messages lacking a source citation, gaps to fill. Report, fix with approval, log the run.
