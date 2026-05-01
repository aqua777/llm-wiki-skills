# Page Templates

## Source Summary Template

```yaml
---
title: "[Source Title]"
type: source
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: 1
confidence: 0.9
stale: false
---
```

```markdown
[3-5 sentence summary of the source's main argument or content]

## Key Claims
- [Claim 1] (confidence: high/medium/low)
- [Claim 2]
- [Claim 3]

## Relevance
[Why this source matters to the wiki's overall knowledge]

## Pages Updated
- [[concepts/Concept-Name]] — [what was added/changed]
- [[entities/Entity-Name]] — [what was added/changed]

## References
- Source: raw/[path-to-file].md
```

---

## Concept Page Template

```yaml
---
title: "[Concept Name]"
type: concept
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: 0
confidence: 0.7
stale: false
---
```

```markdown
[2-3 sentence definition based on compiled sources]

## Evidence

### From [[sources/Source-1-Title]]
[Key evidence or perspective from this source]

### From [[sources/Source-2-Title]]
[Key evidence — note agreements and contradictions]

## Contradictions
[Any conflicting claims between sources, with citations. Remove section if none.]

## Open Questions
- [Question not yet answered by any source]
- [Question where sources disagree]

## Related Concepts
- [[concepts/Related-Concept-1]]
- [[concepts/Related-Concept-2]]

## References
- [[sources/source-1]]
- [[sources/source-2]]
```

---

## Entity Page Template

```yaml
---
title: "[Entity Name]"
type: entity
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: 0
confidence: 0.8
stale: false
---
```

```markdown
[Brief description of what/who this entity is]

## Key Attributes
[Relevant attributes compiled from sources]

## Timeline
- [YYYY-MM-DD] [Event or mention] — Source: [[sources/source-page]]

## Relationships
- Connected to [[entities/Entity-2]] via [relationship]
- Referenced in [[concepts/Concept-1]]

## Open Questions
- [Unresolved aspects about this entity]

## References
- [[sources/source-1]]
```

---

## Comparison Page Template

```yaml
---
title: "[A] vs [B]"
type: comparison
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: 0
confidence: 0.7
stale: false
---
```

```markdown
[1-2 sentence framing of what is being compared and why]

## Criteria

| Criterion | [[entities/A]] | [[entities/B]] |
|-----------|----------------|----------------|
| [criterion 1] | [evidence] | [evidence] |
| [criterion 2] | [evidence] | [evidence] |

## Verdict
[Clear conclusion if evidence supports one, or "unresolved" if not]

## References
- [[sources/source-1]]
- [[sources/source-2]]
```

---

## Synthesis Page Template

```yaml
---
title: "[Topic]"
type: synthesis
tags: []
created: YYYY-MM-DD
updated: YYYY-MM-DD
sources: 0
confidence: 0.8
stale: false
---
```

```markdown
[The synthesized answer, 2-4 paragraphs]

## Sources Consulted
- [[concepts/Concept-1]]
- [[entities/Entity-1]]
- [[sources/Source-1]]

## Confidence Notes
[Any caveats, gaps, or contradictions that affect confidence]

## References
- [[sources/source-1]]
```
