# /wiki-ingest <source-path>

Process a new raw source into the wiki.

## Workflow

### Step 1: Validate Source
- Confirm the file exists in raw/ (relative to vault root)
- Check wiki/log.md for a previous ingest of this file
- If already ingested: "This source was ingested on [date]. Re-ingest to capture updates?"

### Step 2: Read and Analyze
- Read the full source document
- Identify: key claims, entities mentioned, concepts discussed,
  data points, conclusions, and any claims that contradict existing wiki content
- Note which existing wiki pages will need updating

### Step 3: Discuss with User
- Present 3–5 key takeaways from the source
- Ask: "Anything you want me to emphasize or skip?"
- Wait for response before proceeding

### Step 4: Create/Update Pages

**Source summary** → wiki/sources/<slug>.md (always new)

**Entities:** for each named person, tool, service, or company:
  - If wiki/entities/<name>.md exists: add new evidence, update `updated` date,
    increment `sources` count, check for contradictions
  - If new: create from entity template

**Concepts:** for each idea, pattern, or framework:
  - If wiki/concepts/<name>.md exists: add new Evidence section, check for
    contradictions, update confidence if warranted
  - If new: create from concept template

**Comparisons:** if the source explicitly compares two approaches:
  - Create or update wiki/comparisons/<a>-vs-<b>.md

### Step 5: Update Navigation
- Update wiki/index.md: add new pages, update summaries of modified pages
  Keep alphabetical within each section
- Append to wiki/log.md:
  ```
  ## [YYYY-MM-DD] ingest | [Source Title]
  Pages created: [[sources/slug]], [[entities/x]], ...
  Pages updated: [[concepts/y]], [[entities/z]], ...
  Contradictions flagged: none / [description]
  ```

### Step 6: Report to User
Tell the user:
- How many pages were created vs updated
- Any contradictions flagged
- Any open questions the source raised

## Rules
- NEVER modify files in raw/
- ALWAYS cite the specific raw source file in every wiki page
- If a claim's confidence is below 0.5, flag it in the page body
- If a new claim contradicts an existing wiki claim, add a Contradictions
  section — do not silently overwrite
- A single ingest typically touches 5–15 pages. That's normal.
