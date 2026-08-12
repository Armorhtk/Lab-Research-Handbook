# Academic LLM Wiki

## About

- User: Researcher / PhD student.
- Current focus: SAR imaging, unsupervised learning, and generative models.
- Purpose: Build a durable, linked research knowledge base. The agent compiles source material; the user supplies sources and questions and corrects research judgments.
- Profile information is a soft prior, not a hard constraint.

## Conventions

- Wiki prose defaults to Chinese. Keep English terms when they are clearer.
- Preserve the original language of source titles and named entities. Translate explanatory prose according to the user's current language preference.
- Section headings follow the user's language preference; Chinese is the current default.
- Avoid decorative formatting. Keep claims bounded by the available evidence.
- Apply critical or forward-looking analysis only when the page type or user question calls for it.

## Boundaries

| Path | Role | Rule |
| --- | --- | --- |
| `raw/` | Immutable source material | Contains `papers/`, `articles/`, and `notes/`. Never modify, move, rename, or delete it. Ask if classification is unclear. |
| `wiki/` | Compiled knowledge base | Contains only `entities/`, `concepts/`, `sources/`, `index.md`, and `log.md`. |
| `output/` | Reports, analyses, and answers | Flat, user-requested artifacts; not automatically written back to the wiki. |

`SCHEMA.md` defines wiki content. `AGENTS.md` defines agent behavior. `CONTEXT.md` is a discussion glossary for grill/domain-modeling work; it is not wiki content and does not participate in ingest, query, lint, or the index.

Do not add page types or impose a fixed domain taxonomy. The only wiki page types are `entity`, `concept`, and `source`; structure emerges from the material.

## Page Model

- `entity`: a stable, named and traceable concrete object, including people, organizations, projects, models, datasets, hardware, products, events, and places.
- `concept`: a reusable abstraction, including tasks, method paradigms, theories, properties, research fields, definitions, and mechanisms. A named method is a concept when it is treated as a reusable abstraction; a named implementation or product is an entity.
- `source`: the compiled page for exactly one raw source. `paper`, `article`, and `note` are `source_kind` metadata values, not wiki page types.

## Ingest

### Runtime extraction granularity

The extraction granularity is selected at runtime for each source. It controls only the number of *new* entity and concept pages created for that source; the source page itself is not counted.

| Mode | Chinese name | New entity + concept page budget per source |
| --- | --- | ---: |
| `fine` | 精细 | 100 |
| `standard` | 标准 | 50 |
| `coarse` | 粗放 | 10 |
| `minimal` | 极简 | 5 |

An ordinary source defaults to `standard`. A source with `document_role: review` defaults to `fine`. An explicit user mode overrides both defaults. The budget is a safety limit, not a target: do not invent candidates to fill it. Updates, evidence additions, conflict updates, alias merges, and the source page do not consume the new-page budget. If the budget is reached, keep the remaining candidates in the coverage audit as `deferred` with reasons; never discard them silently.

When asked to ingest a source:

1. Read the complete raw source. Do not rely only on its title or abstract.
2. Read `SCHEMA.md` and `wiki/index.md` before writing. Use the index as the primary retrieval layer; search the relevant page directory for candidate stems, aliases, key terms, and obvious synonyms, then read matching pages. Broaden the search for cross-cutting or ambiguous sources, or when no suitable match is found.
3. Create or update exactly one `source` page for the raw source. Set `source_note` to its relative path under `raw/` and derive `source_kind` from its classification.
4. Build a complete candidate register from the full source before deciding page actions. Each candidate records its name, `entity`/`concept` classification, aliases, a verbatim quote, evidence type, matching page if any, and intended result.
5. Use objective page conditions. A candidate is eligible when the source defines, explains, compares, applies, evaluates, classifies, or assigns a clear research role to the object. Skip only: incidental mentions in reference lists or name lists; ordinary words whose independent identity cannot be determined; explicit duplicates or aliases; or candidates lacking verifiable evidence.
6. Deduplicate candidates, resolve aliases, and apply the selected budget. For each candidate perform exactly one auditable action: `created`, `updated`, `merged`, `skipped`, or `deferred`. Existing pages may receive new source links, aliases, evidence, qualifications, or conflict updates without consuming the budget.
7. Write verbatim evidence at candidate extraction time, then place it in the relevant entity/concept `Mentions in Source` section as a quote followed by the source-page wikilink. Do not add paraphrases or page/figure/table/formula exceptions.
8. Keep author claims, cross-source synthesis, and agent inference distinct. Preserve conflicts and qualifications; never silently replace an older conclusion. Return or record `NO_NEW_CONTENT` when an existing page receives no supported addition.
9. Perform a coverage audit after page writes. Confirm that every candidate has one of the five result statuses and that deferred or skipped candidates have an explicit reason.
10. Update `wiki/index.md` and append to `wiki/log.md`. The ingest report and log entry record the selected granularity, candidate total, new pages, updated pages, merged candidates, skipped candidates, and deferred candidates.
11. Report the source page, derivative pages, candidate audit counts and exceptions, evidence boundaries, conflicts, `NO_NEW_CONTENT` decisions, and unresolved items.

Do not batch-migrate unrelated pages during routine ingest. When a page is updated, bring that page toward `SCHEMA.md` and preserve supported information.

### Automatic lint schedule

Use `wiki/log.md` as the source of truth. Count completed source-ingest operations since the most recent `lint` entry; count sources, not pages. Whenever the counter reaches 10, run lint automatically and reset the counter to 0 after the lint run completes.

## Query

When asked a question:

1. Search `wiki/index.md` and relevant entity, concept, and source pages regardless of language.
2. Answer in Chinese and use `[[wikilinks]]` for traceability. State clearly when the wiki has no answer.
3. Do not create `query` or `topic` pages. If the user explicitly requests a durable update, update the relevant existing entity, concept, or source page according to `SCHEMA.md`, then sync the index and log.
4. When the user reports an error or omission, update the relevant page, preserve the evidence boundary, and sync the index and log.
5. For comparison, evaluation, disagreement, limitation, research-gap, or future-direction questions, synthesize critically and label inference. For factual questions, answer directly without forced critique.

## Output

Write under `output/` only after an explicit request or confirmation. Keep files flat, use lowercase hyphenated names with a date prefix, and do not create `output/index.md`.

```yaml
---
title: Example Report
type: report
status: draft
created: 2026-08-05
updated: 2026-08-05
based_on:
  - page-stem
---
```

`type` is `report`, `analysis`, or `answer`; `status` is `draft` or `final`; `based_on` contains wiki filename stems, not unquoted wikilinks. Use wikilinks in the body. Revise drafts in place, preserve outputs after promotion to the wiki, and never silently delete or overwrite them.

## Lint

When asked to lint, read `SCHEMA.md`, run deterministic checks, fix mechanical problems, and report heuristic findings.

### Deterministic checks

- Validate YAML frontmatter, allowed page types, required fields, and required sections.
- Validate that entity/concept `sources` contain only existing `[[sources/...]]` links.
- Validate source `source_note` targets, broken wikilinks, and index/log drift.
- Report any legacy page directory, forbidden field (`tags`, `reviewed`, or `generation_complete`), raw path used directly as an entity/concept source, or non-verbatim source mention.

### Heuristic checks

- Report unsupported claims, unclear evidence scope, cross-page conflicts, orphan pages, semantic duplicates, frequently mentioned concepts that may warrant dedicated pages, stale claims affected by newer sources, empty or generic required sections, and candidate decisions that require research judgment.
- Preserve disputed information and mark stale or uncertain material. Do not remove links merely because the graph is dense.

## Non-negotiables

- Never modify, move, rename, or delete anything under `raw/`.
- Read `SCHEMA.md` before every wiki write.
- Never invent citations or present unsupported claims as facts. Trace source-backed claims through source pages and verbatim mentions.
- Run routine ingest and lint directly. Ask only for destructive changes outside an explicit authorization, unclear raw classification, or authorization to promote output.
- Report actual changes, evidence boundaries, conflicts, candidate coverage, and open questions.
