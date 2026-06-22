# Process Inbox

Route everything in `inbox/` into atomic files in `knowledge/`, then move originals to `archive/`. This is the core loop of the knowledge base.

## Steps

### Step 1: Enumerate the inbox

List all files in `inbox/` (skip the folder's `README.md`). If empty, say so and stop. If many files (>10), process in batches and tell the user the batch plan.

### Step 2: Analyze each item

Read each file fully. For each, identify:

- The distinct concerns it contains (one inbox item often feeds several atoms)
- For each concern, the owning atomic file in `knowledge/` — search by filename, then grep content for topic keywords
- Concerns with no owner → a new atom (decide the topic folder; create the folder + `index.md` if the topic is new)

Anything that is clearly an active project or unfinished draft rather than settled knowledge should be proposed for `WIP/` instead of `knowledge/`.

### Step 3: Present the routing plan

Before changing anything, show a plan and get confirmation:

```
Inbox processing plan (3 items):

inbox/meeting-notes-team.md
  → knowledge/projects/roadmap-2026.md        (update: Q3 priorities decision)
  → knowledge/people/hiring-process.md        (update: new interview stage)
  → archive/2026-06-10-meeting-notes-team.md

inbox/article-paste.md
  → knowledge/ai/prompt-caching.md            (NEW atom, NEW topic folder ai/)
  → archive/2026-06-10-article-paste.md

inbox/half-finished-essay.md
  → WIP/half-finished-essay.md                (active draft, not settled knowledge)

Proceed? (yes / adjust)
```

### Step 4: Execute

For each confirmed item, in this order:

1. **Update existing atoms.** Integrate the new content into the section where it belongs — rewrite for coherence, do not just append. Update `last-updated`.
2. **Create new atoms** with full frontmatter (see `references/naming-and-frontmatter.md`), named kebab-case by topic. If a new topic folder is needed, create it with an `index.md`, add the folder to `knowledge/index.md`, and add a row to the Knowledge map in the KB's `CLAUDE.md`.
3. **Update indexes.** Every new atom gets a row in its folder's `index.md`.
4. **Cross-link.** Add `see-also` entries between the new/updated atoms when related.
5. **Move the original** to `archive/YYYY-MM-DD-<original-name>.md` (today's date; if that name exists, append `-2`, `-3`, …). Move — never delete, never leave a copy in `inbox/`.

### Step 5: Report

Summarize: items processed, atoms updated, atoms created, indexes touched, items moved to WIP, originals archived. Flag any atom that grew past ~80 lines as a split candidate.

## Rules

- Never put content into an `index.md`.
- Never delete an inbox item — archive it.
- Never silently merge contradictory information: if an inbox item contradicts an existing atom, surface the conflict and ask which is current (the atom usually gets updated; note the change).
- If an inbox item is unintelligible or you cannot determine where it belongs, leave it in `inbox/`, say so, and ask.
