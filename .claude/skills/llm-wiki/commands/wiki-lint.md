# /wiki-lint

Health-check the wiki. See references/lint-rules.md for full check definitions.

## Workflow

### Step 1: Gather State
- Read wiki/index.md (full)
- List all files in wiki/sources/, wiki/entities/, wiki/concepts/,
  wiki/comparisons/, wiki/analyses/
- Read wiki/log.md (last 20 entries)

### Step 2: Run All Checks
In order (see lint-rules.md for details):
1. Orphan Detection
2. Staleness Check
3. Contradiction Scan
4. Confidence Audit
5. Missing Pages (broken wikilinks)
6. Index Sync
7. Frontmatter Completeness

### Step 3: Fix What You Can
Auto-fixable without user input:
- Index sync issues (add missing entries, remove dead entries)
- Missing frontmatter fields (use defaults: stale: false, tags: [])

Requires user input before fixing:
- Contradictions between pages
- Pages to delete vs. merge
- Confidence upgrades (need new sources)

### Step 4: Report and Log
Print the health report (format in lint-rules.md).
Append summary to wiki/log.md:
```
## [YYYY-MM-DD] lint | N issues found
Critical: [list or "none"]
Minor: [list or "none"]
```

## Rules
- Fix index sync automatically — it's always safe
- Never delete wiki pages during lint — mark stale: true instead
- Surface contradictions; never resolve them silently
- Suggest 2–3 new raw sources worth finding to fill obvious gaps
