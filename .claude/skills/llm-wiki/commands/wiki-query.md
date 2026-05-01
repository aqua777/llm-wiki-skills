# /wiki-query <question>

Answer a question using compiled wiki knowledge.

## Workflow

### Step 1: Read the Index
- Read wiki/index.md in full
- Identify which pages are most relevant to the question

### Step 2: Read Relevant Pages
- Read the selected wiki pages (not raw sources)
- If a wiki page references a raw source for a critical claim,
  verify against the raw source if confidence is borderline

### Step 3: Synthesize Answer
- Compile an answer from multiple wiki pages
- Cite sources inline: "According to [[concepts/page-name]], ..."
- State the overall confidence level
- Flag any contradictions or gaps in the wiki's coverage
- If the wiki does not contain enough information: say so explicitly.
  Do NOT fall back to general training knowledge without flagging it.

### Step 4: Offer to File
- Ask: "Should I save this answer as an analysis page?"
- If yes: create wiki/analyses/<topic-slug>.md from analysis template
  Update wiki/index.md and append to wiki/log.md:
  ```
  ## [YYYY-MM-DD] query | [Question summary]
  Filed as: [[analyses/slug]]
  ```
- If no: append to log anyway:
  ```
  ## [YYYY-MM-DD] query | [Question summary]
  Filed as: not filed
  ```

## Rules
- Always cite which wiki pages you drew from
- Prefer wiki content over training data
- If you use training data to supplement, say so explicitly
- Good answers that synthesize multiple pages should be filed
