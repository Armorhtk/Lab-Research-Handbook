# Wiki Schema v1.4

`SCHEMA.md` defines the shape and evidence conventions of `wiki/`. `AGENTS.md` defines runtime behavior. The graph has exactly three page types: entities, concepts, and sources.

## Wiki Structure

```text
wiki/
├── entities/    # Named, traceable objects
├── concepts/    # Tasks, methods, theories, properties, and mechanisms
├── sources/     # One compiled page per raw source
├── index.md     # Generated graph index
└── log.md       # Append-only activity log
```

Do not create `papers/`, `methods/`, `topics/`, `queries/`, or any other page directory. `paper`, `article`, and `note` are `source_kind` metadata values only.

## Naming

- Use lowercase letters, numbers, and hyphens in filenames. Do not use spaces or underscores.
- Keep stems unique. Append a stable short hash only when two pages would otherwise collide.
- Preserve the original language of entity and concept titles. Use aliases for translations, abbreviations, and alternate names.
- Use full wikilinks with a directory prefix, for example `[[entities/transformer|Transformer]]`, `[[concepts/contrastive-learning|对比学习]]`, and `[[sources/example-source]]`.

## Common Frontmatter

Every wiki page begins with valid YAML frontmatter:

```yaml
---
title: Example Title
type: entity
created: 2026-08-06
updated: 2026-08-06
---
```

- `title` is the readable page title and should match the page heading.
- `type` must be exactly `entity`, `concept`, or `source`.
- `created` and `updated` use ISO `YYYY-MM-DD` dates. Preserve `created` on merge and set `updated` to the operation date.
- Entity and concept pages do not use `tags`, `reviewed`, or `generation_complete`.

## Entity Pages

Entity pages live in `wiki/entities/` and represent stable, named and traceable concrete objects: people, organizations, projects, models, datasets, hardware, products, events, and places.

Required frontmatter:

```yaml
---
title: Transformer
type: entity
created: 2026-08-06
updated: 2026-08-06
sources:
  - [[sources/example-source]]
---
```

Optional frontmatter:

```yaml
aliases:
  - Transformer architecture
```

`sources` must contain one or more existing `[[sources/...]]` links and never a raw path.

Required semantic sections, in this order:

1. `Description`: concrete, source-bounded description of the entity.
2. `Related Entities`: relevant links to `entities/` pages.
3. `Related Concepts`: relevant links to `concepts/` pages.
4. `Mentions in Source`: verbatim quotes followed by the source-page link.

## Concept Pages

Concept pages live in `wiki/concepts/` and represent tasks, methods, method paradigms, theories, properties, research fields, definitions, and mechanisms. A named implementation or product is an entity; a reusable method abstraction is a concept.

Required frontmatter:

```yaml
---
title: Compressed sensing
type: concept
created: 2026-08-06
updated: 2026-08-06
sources:
  - [[sources/example-source]]
---
```

Optional frontmatter:

```yaml
aliases:
  - CS
  - 压缩感知
```

`sources` must contain one or more existing `[[sources/...]]` links and never a raw path.

Required semantic sections, in this order:

1. `Definition`: a clear, bounded definition or mechanism.
2. `Key Characteristics`: defining traits, boundaries, prerequisites, or limitations.
3. `Applications`: source-supported uses or contexts.
4. `Related Concepts`: relevant links to `concepts/` pages.
5. `Related Entities`: relevant links to `entities/` pages.
6. `Mentions in Source`: verbatim quotes followed by the source-page link.

## Source Pages

Source pages live in `wiki/sources/`. Each raw source has exactly one source page. A source page is a compiled traceability anchor; it summarizes and organizes the raw material but does not copy the raw document in full.

Required frontmatter:

```yaml
---
title: Example Source
type: source
source_kind: paper
source_note: raw/papers/example-source.pdf
document_role: review
created: 2026-08-06
updated: 2026-08-06
---
```

- `source_kind` must be exactly `paper`, `article`, or `note`.
- `source_note` is the relative path to the immutable raw source, using `/` separators. The target must exist under `raw/`.
- `document_role` is optional descriptive metadata, such as `review`, `journal`, `conference`, `blog`, or `note`.
- `venue` is optional publication, event, or platform information.
- Source classification does not use a tag list.

Required semantic sections, in this order:

1. `Summary`: a concise description of the source, normally two to four sentences.
2. `Key Points`: the main source-supported insights and qualifications.
3. `Mentioned Pages`: links to entity and concept pages created or updated from this source.

Only source pages link directly to `raw/` through `source_note`; the raw document remains immutable and authoritative.

## Candidate Coverage and Granularity

Ingest uses a runtime mode selected by the user or by the defaults in `AGENTS.md`:

| Mode | Chinese name | Maximum new entity/concept pages per source |
| --- | --- | ---: |
| `fine` | 精细 | 100 |
| `standard` | 标准 | 50 |
| `coarse` | 粗放 | 10 |
| `minimal` | 极简 | 5 |

The maximum is the combined count of newly created entity and concept pages for one source. A source page, merge, existing-page update, new evidence, alias addition, and conflict update do not consume it. The ordinary default is `standard`; a source with `document_role: review` defaults to `fine`; an explicit mode overrides the defaults.

Build a candidate register before writing pages. A candidate entry contains the candidate name, page type, aliases, verbatim evidence, evidence type, existing-page match, and one result: `created`, `updated`, `merged`, `skipped`, or `deferred`. A candidate is eligible when the source defines, explains, compares, applies, evaluates, classifies, or assigns it a clear research role. Skipping is allowed only for incidental reference/name-list mentions, ordinary words without an independent identity, explicit duplicates or aliases, or candidates without verifiable evidence. A budget overflow is recorded as `deferred` with its reason; it is never silently dropped.

## Evidence Rules

- Source-backed claims must be traceable to the relevant source page and, where a page states a source mention, to a verbatim quote.
- `Mentions in Source` entries use this exact shape:

  ```markdown
  - "Verbatim quote in the source's original language" — [[sources/example-source|Example Source]]
  ```

- Quotes must be copied word-for-word from the source. Do not paraphrase, translate away the original, or invent a citation.
- Do not add page, figure, table, formula, or other evidence exceptions that are not defined here.
- Keep author claims, cross-source synthesis, and agent inference distinct. Label inference in the wiki's language.
- Preserve conflicting claims with attribution and qualification. Never silently replace an older conclusion.

## Merge Rules

- Append newly supported source links; never overwrite existing links.
- Append genuinely new aliases without deleting existing aliases.
- Add new evidence and qualifications while preserving supported existing content.
- Preserve contradictions and record both sides with their source links.
- If the source adds no supported content to an existing page, record `NO_NEW_CONTENT` and do not create filler text.
- Create a new page when the objective candidate conditions above are met and the selected new-page budget permits it.

## Index and Log

`wiki/index.md` is generated and contains exactly these groups:

```markdown
# Wiki Index

## Entities
<!-- empty until the first entity page exists -->

## Concepts
<!-- empty until the first concept page exists -->

## Sources
<!-- empty until the first source page exists -->
```

Each indexed page receives one wikilink and a short summary. Keep empty markers until a group is populated. Do not index `AGENTS.md`, `SCHEMA.md`, `CONTEXT.md`, or output files.

`wiki/log.md` is append-only. Record every completed `ingest` and `lint` operation, and record every other wiki write as `update`. Each ingest entry records the selected granularity, candidate total, created, updated, merged, skipped, and deferred counts; if candidates are deferred or skipped, include the names and reasons in the audit. Count ingested sources, not generated pages, toward the automatic lint threshold of 10 sources.

```markdown
# Wiki Activity Log

## [2026-08-06] update | V1.4 schema reset

- Rebuilt the wiki structure with only entities, concepts, and sources. No raw source was modified and no source was re-ingested.
```

## Validation

Deterministic validation must check:

- valid YAML frontmatter and allowed `type` values;
- required fields and semantic sections for each page type;
- entity/concept `sources` target existing source pages;
- source `source_note` targets existing raw files;
- broken wikilinks and index/log drift;
- absence of forbidden fields and legacy page directories;
- candidate audit entries contain a valid result status and a reason for every skipped/deferred item.

Heuristic lint reports unsupported claims, unclear evidence scope, conflicts, orphan pages, semantic duplicates, stale claims, empty or generic sections, and candidate decisions requiring research judgment. Preserve disputed or uncertain material while reporting it.
