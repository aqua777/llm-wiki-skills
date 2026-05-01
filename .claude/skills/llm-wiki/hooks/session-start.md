# Session Start Hook

When a session begins in the 2ndBrain vault (directory contains CLAUDE.md
and a wiki/ subdirectory):

## Steps

1. Read wiki/log.md — last 10 entries
2. Read wiki/index.md — full file
3. Note:
   - Total page count
   - Date of last ingest
   - Any pages marked stale: true
   - Any contradictions flagged in recent log entries but not yet resolved

## Report to User

Tell the user in 2–3 sentences:
- How many pages the wiki has
- When the last operation was
- Anything that needs attention (stale pages, unresolved contradictions,
  open questions from the last ingest)

Then wait for instructions.

## Example

"Wiki has 47 pages across 12 sources. Last ingest was 2026-04-22
(article on RAG scalability). Two pages flagged stale; one contradiction
unresolved in concepts/rag-vs-compiled-wiki. Ready."

## Note

Only run this hook if the session is in the 2ndBrain vault.
Do not run in other project directories.
