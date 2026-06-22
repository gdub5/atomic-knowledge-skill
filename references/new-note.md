# New Note

Create a new atomic note in the correct location with proper naming, frontmatter, and cross-links.

## Steps

### Step 1: Understand the topic

Identify the single primary concern the note covers. If the request spans multiple concerns, say so and either ask the user to pick the primary one or propose creating multiple notes.

### Step 2: Check for an existing owner

Search `knowledge/` (filenames first, then content) to check whether an atom already owns this concern under a different name. If one exists, propose updating it instead of creating a duplicate.

### Step 3: Propose the path

Pick the topic folder (or propose a new one). Apply the naming rules from `references/naming-and-frontmatter.md`: kebab-case, no dates, no versions, specific over generic. Confirm the full path with the user before creating.

### Step 4: Create the file

```markdown
---
type: atomic
tags: []
last-updated: <today YYYY-MM-DD>
see-also:
  - "[<related-atom>](<relative-path>)"
---

# <Note Title>

<1–2 sentence description of what this note covers.>

<content>
```

Propose 2–3 `see-also` links based on the search in Step 2.

### Step 5: Update the indexes

Add a row for the new note to its folder's `index.md` (alphabetical order). If a new topic folder was created, create its `index.md`, add the folder to `knowledge/index.md`, and add a row to the Knowledge map in the KB's `CLAUDE.md`.

### Step 6: Cross-link siblings

If existing atoms should reference the new note, add it to their `see-also` lists (confirm with the user first if more than a couple of files are touched).

## Rules

- Never create a knowledge file outside `knowledge/`; never create files at the KB root.
- Every folder the note passes through must end up with a complete `index.md`.
- One note = one concern. Multiple topics → multiple notes.
- Never overwrite an existing file — surface conflicts and ask.
