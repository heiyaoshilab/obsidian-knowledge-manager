# Note schema and vault conventions

Use the vault's existing conventions first. Apply these defaults only when the vault has no established structure.

## Suggested folders

- `00_Inbox/`: unprocessed or uncertain captures
- `01_Sources/`: transcripts, excerpts, web captures, and source notes
- `02_Notes/`: working notes and developing ideas
- `03_Wiki/`: mature, reusable knowledge
- `04_Decisions/`: decisions, rationale, constraints, and tradeoffs
- `90_Archive/`: stale or superseded material retained for history

Do not create all folders preemptively. Create only what the current task needs.

## Durable note template

```markdown
---
created: YYYY-MM-DD
updated: YYYY-MM-DD
tags:
  - example-tag
source: conversation | URL | relative file path
status: inbox | developing | evergreen | archived
---

# Clear note title

## Summary

A concise, reusable conclusion in the user's own language.

## Use this when

- A concrete future situation where this note should be recalled.

## Details

- Facts, reasoning, constraints, steps, or reusable prompts.

## Related

- [[Existing related note]]

## Open questions

- Unknowns that should not be presented as facts.
```

Omit empty sections and properties. Do not add metadata merely to make a note look complete.

## Source note template

```markdown
---
created: YYYY-MM-DD
source: https://example.com
source_type: article | video | podcast | conversation | document
status: source
---

# Source title

## Source summary

## Verifiable claims

## My interpretation

## Reusable excerpts or prompts

## Related
```

Keep quotations brief and clearly marked. Preserve the URL and publication date when known.

## Index entry

Prefer a wikilink when the vault uses wikilinks:

```markdown
- [[03_Wiki/Example Note|Example Note]] — one-line description. #tag
```

Otherwise use a relative Markdown link:

```markdown
- [Example Note](03_Wiki/Example%20Note.md) — one-line description. `tag`
```

## Merge rules

1. Choose a canonical note by maturity, clarity, inbound links, and recency.
2. Preserve unique facts, sources, decisions, and open questions from every duplicate.
3. Redirect or archive duplicates only when links can be kept valid.
4. Record material conflicts instead of silently choosing one version.
