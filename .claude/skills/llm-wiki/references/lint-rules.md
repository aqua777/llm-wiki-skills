# Lint Rules

Run all checks during /wiki-lint. Report findings grouped by severity.

## Check 1: Orphan Detection
Find wiki pages with no inbound [[wikilinks]] from other wiki pages.
- Grep all wiki/*.md files for `[[pagename]]` patterns
- Cross-reference against actual file list
- Flag pages with zero inbound links
- Suggest: add links from related pages, or flag for deletion

## Check 2: Staleness Check
- Flag pages where `updated` date > 30 days ago and `sources` > 0
- Flag pages where `stale: true`
- Suggest: re-ingest the original source, or mark as intentionally archival

## Check 3: Contradiction Scan
- Read concept pages that cite 2+ sources
- Compare claims section-by-section
- Flag where sources disagree without an explicit Contradictions section
- Do NOT silently resolve — surface to the user

## Check 4: Confidence Audit
- List all pages with `confidence < 0.5`
- List pages with `confidence < 0.7` and `sources: 1`
- Suggest raw sources that could improve confidence

## Check 5: Missing Pages
- Grep all wiki pages for `[[wikilinks]]`
- Find links pointing to files that do not exist
- Suggest creating the missing pages
- Priority: links appearing in 3+ pages get created first

## Check 6: Index Sync
- Every .md file in wiki/sources/, wiki/entities/, wiki/concepts/,
  wiki/comparisons/, wiki/analyses/ must appear in wiki/index.md
- Every entry in wiki/index.md must point to an existing file
- Fix both directions: add missing entries, remove dead entries

## Check 7: Frontmatter Completeness
- Every wiki page must have: title, type, tags, created, updated, sources, confidence, stale
- Flag pages missing any field
- Suggest corrected frontmatter

## Output Format

```
# Wiki Health Report — YYYY-MM-DD

## Summary
- Total pages: N
- Issues found: N critical, N minor

## Critical
1. [Issue] — [Page] — [Suggested fix]

## Minor
1. [Issue] — [Page] — [Suggested fix]

## Suggested New Sources
- [Topic gap] — consider finding a source on X
```

Append the report summary to wiki/log.md after every lint run.
