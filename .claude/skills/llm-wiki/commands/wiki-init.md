# /wiki-init

Bootstrap a new wiki vault in the current directory.

## Pre-flight Check
- Confirm the current directory is the intended Obsidian vault
- Check if wiki/ already exists — if so, ask before overwriting anything
- Check if raw/ exists — if not, create it with a README

## Steps

### Step 1: Create Directory Structure
```
wiki/
├── index.md
├── log.md
├── sources/
├── entities/
├── concepts/
├── comparisons/
└── analyses/
raw/
└── assets/
```

### Step 2: Write wiki/index.md
```markdown
# Wiki Index

_Last updated: YYYY-MM-DD — 0 pages, 0 sources_

## Sources

_(none yet)_

## Entities

_(none yet)_

## Concepts

_(none yet)_

## Comparisons

_(none yet)_

## Analyses

_(none yet)_
```

### Step 3: Write wiki/log.md
```markdown
# Wiki Log

## [YYYY-MM-DD] init | Wiki bootstrapped
Pages created: wiki/index.md, wiki/log.md
```

### Step 4: Confirm
Tell the user:
- What was created
- How to start: "Drop files into raw/ and run /wiki-ingest <path>"
- That CLAUDE.md is the schema governing this wiki

## Rules
- Do not create CLAUDE.md — it already exists in the vault
- Do not touch any existing files in raw/ or wiki/
