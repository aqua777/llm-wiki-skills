# Wiki Schema

## Directory Layout

```
wiki/
├── index.md          # Master catalog — update on every ingest
├── log.md            # Append-only operation log
├── sources/          # One summary page per ingested source
├── entities/         # Pages for specific people, tools, services, companies
├── concepts/         # Pages for ideas, themes, frameworks, patterns
├── comparisons/      # A-vs-B pages when competing approaches are identified
└── analyses/         # Preserved query outputs and compound analyses
```

## Page Types

### Source Summary
Created during ingest. One per raw source file.
- Location: wiki/sources/<slug>.md
- Contains: metadata, key claims, relevance assessment
- Links to: concept and entity pages it updates

### Concept Page
Represents an idea, pattern, or domain topic.
- Location: wiki/concepts/<Name>.md
- Contains: definition, evidence from multiple sources, open questions, related concepts
- Grows over time as new sources mention the concept

### Entity Page
Represents a specific thing: a person, tool, service, company.
- Location: wiki/entities/<Name>.md
- Contains: attributes, timeline of mentions, relationships
- Updated whenever a new source references the entity

### Comparison Page
Created when competing approaches are identified.
- Location: wiki/comparisons/<A>-vs-<B>.md
- Contains: criteria, evidence for each side, verdict if clear

### Analysis Page
Created from query results worth preserving.
- Location: wiki/analyses/<topic>.md
- Contains: the synthesized answer, sources consulted, confidence

## YAML Frontmatter Spec (Required on Every Page)

```yaml
---
title: "Page Title"
type: source | concept | entity | comparison | analysis
tags: [tag1, tag2]
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: 0          # number of raw source docs this draws from
confidence: 0.0     # 0.0–1.0
stale: false
---
```

**Confidence scale:**
- 0.9+ = well-sourced, multiple consistent sources
- 0.7–0.9 = reasonable, one strong source
- 0.5–0.7 = partial or indirect evidence
- Below 0.5 = flag explicitly in the page body

## Special Files

### wiki/index.md
Content-oriented catalog. Every page listed with link, one-line summary, type.
Organized by section: Sources, Entities, Concepts, Comparisons, Analyses.
Updated on every ingest operation. Kept alphabetical within each section.

Format:
```
# Wiki Index

_Last updated: YYYY-MM-DD — N pages, N sources_

## Sources
- [[sources/article-title]] — one-line summary

## Entities
- [[entities/person-name]] — one-line summary

## Concepts
- [[concepts/idea-name]] — one-line summary

## Comparisons
- [[comparisons/a-vs-b]] — one-line summary

## Analyses
- [[analyses/topic]] — one-line summary
```

### wiki/log.md
Chronological, append-only. Never edit existing entries.

Format:
```
## [YYYY-MM-DD] ingest | Source Title
Pages created: [[x]], [[y]]
Pages updated: [[a]], [[b]], [[c]]
Contradictions flagged: none / [description]

## [YYYY-MM-DD] query | What was asked
Filed as: [[analyses/slug]] / not filed

## [YYYY-MM-DD] lint | N issues found
Critical: [list]
Minor: [list]
```
