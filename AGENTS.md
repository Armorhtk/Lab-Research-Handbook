# Academic LLM Wiki

## About

- User: [请替换为你的身份或研究角色]
- Current focus: [请替换为你的研究方向或当前关注主题]
- Purpose: Build a durable, linked research knowledge base. The agent compiles source material; the user supplies sources and questions and corrects research judgments.
- Profile information is a soft prior, not a hard constraint.

## Conventions

- Wiki prose defaults to Chinese. Keep English terms when they are clearer.
- Avoid decorative formatting.
- Write clearly, keep claims evidence-bounded, and optimize for research utility.
- Apply critical or forward-looking analysis only when the page type or user question calls for it.

## Boundaries

| Path | Role | Rule |
| --- | --- | --- |
| `raw/` | Immutable source material | Contains `papers/`, `articles/`, and `notes/`. Never modify it. Ask if classification is unclear. |
| `wiki/` | Compiled knowledge base | Contains the five page types, plus `index.md` and `log.md`. |
| `output/` | Reports, analyses, and answers | Flat, user-requested artifacts; not automatically written back to the wiki. |

`SCHEMA.md` defines wiki content. `AGENTS.md` defines agent behavior. `CONTEXT.md` is a discussion glossary for grill/domain-modeling work; it is not wiki content and does not participate in ingest, query, lint, or the index.

Do not add page types or impose a fixed domain taxonomy. Let structure emerge from sources and research questions.

## Ingest

When asked to ingest a source:

1. Read the full source; do not rely on its title or abstract.
2. Read `SCHEMA.md` and `wiki/index.md` before writing. Use the index as the primary retrieval layer; search the relevant page type for candidate stems, tags, key terms, and obvious synonyms, then read candidate pages. Do not scan the entire wiki by default; broaden the search only for cross-cutting or ambiguous sources, or when no suitable candidate is found. Decide whether the source adds evidence, a method, a qualification, a counterexample, a conflict, or a duplicate.
3. Create or update a `paper` page. For `raw/notes/`, prefer a `concept`, `method`, or `topic` page when appropriate.
4. Create or update derivative pages only when the content is useful and substantial. Create a `topic` only for a stable cross-source question, comparison axis, or trade-off.
5. Separate author claims, cross-source synthesis, and agent inference. Preserve conflicts; never silently replace an older conclusion. Update existing pages materially affected by the source, and link relevant conflicts.
6. After any wiki write, update `wiki/index.md` and append to `wiki/log.md`. Keep root architecture documents out of the index.
7. Report findings, changed pages, evidence limits, conflicts, and unresolved items.

Do not batch-migrate existing pages. When a page is updated, bring it toward `SCHEMA.md`, including migration of legacy numeric `sources` values.

## Query

When asked a question:

1. Search `wiki/index.md` and relevant pages regardless of language.
2. Answer in Chinese and use `[[wikilinks]]` for traceability. State clearly when the wiki has no answer.
3. Do not save ordinary answers. Propose a `query` page for durable answers. After confirmation, create or update it according to `SCHEMA.md`, update `wiki/index.md`, and append to `wiki/log.md`.
4. Propose a `topic` page when the question forms a stable cross-source comparison, question, or trade-off.
5. When the user reports an error or omission, update the relevant page and sync the index and log.
6. For comparison, evaluation, disagreement, limitation, research-gap, or future-direction questions, synthesize critically and label inference. For factual questions, answer directly without forced critique.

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

`type` is `report`, `analysis`, or `answer`; `status` is `draft` or `final`. `based_on` contains wiki filename stems, not unquoted wikilinks. Use wikilinks in the body. Revise drafts in place, use Git history for final revisions, preserve outputs after promotion to the wiki, and never silently delete or overwrite them.

## Lint

When asked to lint, read `SCHEMA.md`, run deterministic checks, fix mechanical problems, and report heuristic findings.

### Automatic lint schedule

Use `wiki/log.md` as the source of truth. Count completed source-ingest operations since the most recent `lint` entry; count sources, not pages. Whenever the counter reaches 10, run lint automatically and reset the counter to 0 after the lint run completes.

If the user requests lint before the counter reaches 10, run it immediately and reset the counter to 0 after the lint run completes. If lint cannot complete, preserve the current counter.

### Deterministic checks

- Validate YAML frontmatter and required `Summary` and page sections.
- Fix broken links and index/log drift.

### Heuristic checks

- Report unsupported claims, unclear evidence scope, cross-page conflicts, orphan pages, semantic duplicates, frequently mentioned concepts that may warrant dedicated pages, stale claims affected by newer sources, empty or generic required sections, and page-creation decisions that require research judgment.
- Preserve disputed information and mark stale or uncertain material. Do not remove links merely because the graph is dense.

## Non-negotiables

- Never modify `raw/`.
- Read `SCHEMA.md` before every wiki write.
- Never invent citations or present unsupported claims as facts. Trace source-backed claims to raw files or wiki pages.
- Run routine ingest and lint directly. Ask only for destructive changes, unclear raw classification, or authorization to promote output.
- Report actual changes, evidence boundaries, conflicts, and open questions.
