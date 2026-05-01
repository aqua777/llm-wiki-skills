---
name: llm-wiki
description: >
  Reference documentation for the LLM Wiki skill set. Sub-commands:
  /wiki-ingest (add a source), /wiki-query (ask the wiki), /wiki-lint
  (health check), /wiki-init (bootstrap). Vault: ~/Documents/Private/2ndBrain
---

# LLM Wiki Skill

## Vault

`~/Documents/Private/2ndBrain` — an Obsidian vault with an active wiki.

## Architecture

Three layers, strict separation:

1. **raw/** — Immutable source documents. You read from raw/ but NEVER write to it.
2. **wiki/** — Agent-maintained pages. You own this directory entirely.
   Subdirectories: sources/, entities/, concepts/, comparisons/, analyses/
3. **CLAUDE.md (schema)** — Conventions and workflows that make you a
   disciplined wiki maintainer, not a generic chatbot.

## Operations

### /wiki-init
Bootstrap a new wiki vault. Read `commands/wiki-init.md`.

### /wiki-ingest <path>
Process a new source into the wiki. Read `commands/wiki-ingest.md`.

### /wiki-query <question>
Query the compiled wiki. Read `commands/wiki-query.md`.

### /wiki-lint
Health-check the wiki. Read `commands/wiki-lint.md`.

## Conventions (Always Follow)

1. **Never modify raw/.** Raw sources are immutable truth.
2. **Always cite sources.** Every claim in a wiki page must reference a specific raw source file.
3. **Use [[wikilinks]].** All cross-references use Obsidian double-bracket syntax.
4. **YAML frontmatter on every page.** title, type, tags, created, updated, sources, confidence, stale.
5. **Update wiki/index.md after every operation.** No exceptions.
6. **Append to wiki/log.md after every operation.** Format: `## [YYYY-MM-DD] operation | description`
7. **Flag contradictions explicitly.** Never silently overwrite — note both old and new claim.
8. **Cross-reference aggressively.** If a page mentions something that has its own page, link it.
