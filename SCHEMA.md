# Wiki Schema

`SCHEMA.md` defines the shape and evidence conventions of `wiki/`. `AGENTS.md` defines agent behavior.

## Page Types

| Type | Path | Use |
| --- | --- | --- |
| `paper` | `wiki/papers/` | Structured record of one raw source |
| `concept` | `wiki/concepts/` | Term, theoretical construct, or reusable idea |
| `method` | `wiki/methods/` | Reusable method, algorithm, or workflow |
| `topic` | `wiki/topics/` | Cross-source synthesis around a question, comparison, or trade-off |
| `query` | `wiki/queries/` | Confirmed answer worth reusing |

These are the only page types. Do not impose a fixed domain taxonomy; let tags and page structure emerge from the material.

## Naming

- Use lowercase letters, numbers, and hyphens. Do not use spaces or underscores.
- Prefer `author-year-short-title.md` for papers and a short descriptive stem for other pages.
- Keep stems unique so `[[stem]]` links are unambiguous.

## Frontmatter

Every page begins with valid YAML frontmatter:

```yaml
---
title: Example Title
type: paper
tags: []
created: 2026-08-05
updated: 2026-08-05
sources:
  - raw/papers/example.pdf
---
```

- `title`: readable page title.
- `type`: one of `paper`, `concept`, `method`, `topic`, or `query`.
- `tags`: open-ended lowercase hyphenated tags or established domain terms.
- `created`, `updated`: ISO `YYYY-MM-DD` dates.
- `sources`: relative paths under `raw/`, using `/`. Use `[]` when there is no direct raw source; express wiki dependencies with wikilinks.

## Common Body

After the frontmatter, use:

```markdown
# Title

**Summary**: One to three sentences stating the page's main point.

**Sources**: Raw source paths, or a statement that there is no direct raw source.

**Last updated**: YYYY-MM-DD

---

Body text.
```

`Summary` is required. Keep paragraphs short and headings clear. Wiki prose defaults to Chinese; retain English terms when clearer.

## Required Content

After `Summary`, include the following minimum content:

| Type | Minimum content |
| --- | --- |
| `paper` | Research question; Method; Claims and findings; Evidence; Limitations; Open questions; Related pages, in this order |
| `concept` | Definition or mechanism, boundaries, and related pages |
| `method` | Target problem, core steps or mechanism, prerequisites, costs, limits, and related pages |
| `topic` | Synthesis scope, cross-source comparison or shared question, evidence and disagreements, and related pages |
| `query` | Question, answer, basis or boundaries, and related pages |

For papers, preserve page, figure, table, or section locations. If the source does not report something, write `not reported`; do not turn missing evidence into `no problem`. Do not create empty pages.

## Evidence and Reasoning

- Mark every source-backed factual claim with a raw path and available location, for example `(source: raw/papers/example.pdf, p. 3, Fig. 2)`.
- Keep author claims, cross-source synthesis, and agent inference distinct. Use labels in the wiki's language when needed.
- Preserve source conflicts and state them explicitly. Mark unsupported material `to verify`.
- Use raw paths for evidence tracing and wikilinks for wiki-to-wiki relationships.

## Wikilinks

- Use `[[page-stem]]`, `[[page-stem|display text]]`, or `[[page-stem#heading]]` for vault pages.
- Check `wiki/index.md` before creating a page; update an existing page when it already covers the concept.
- Link targets must exist. Use standard Markdown URLs only for external pages.
- Keep links that aid understanding, comparison, open-question tracking, or exploration. Do not prune them for graph density.

## Index and Log

`wiki/index.md` is grouped under `Papers`, `Concepts`, `Methods`, `Topics`, and `Queries`. Give each page one wikilink and a short summary. Use an explicit empty marker for an empty group, keep an existing marker until that group is updated, and keep root architecture documents out of the index.

`wiki/log.md` is append-only. Record every completed `ingest` or `lint` operation, and add an entry for every other wiki write. Record a `lint` operation even when no mechanical changes are found so the ingest counter remains auditable.

```markdown
## [YYYY-MM-DD] ingest | source or page title

- Describe what was created, updated, or discovered.
```

Use only `ingest`, `query`, `lint`, or `update` as the operation verb.

## Migration

Do not batch-rewrite existing pages, frontmatter, or links. When a page is updated, migrate its legacy numeric `sources` value and missing structure toward this schema. Leave untouched pages and their information intact.
