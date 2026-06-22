# Atomize a File

Split a monolithic markdown file into a topic folder of atomic files with an `index.md`. Used on oversized atoms in `knowledge/`, or on any markdown file the user wants converted to atomic structure.

## Transformation

```
knowledge/auth.md  (180 lines, 4 concerns)
```
becomes
```
knowledge/auth/
  index.md                ← routing table (replaces auth.md)
  oauth-flow.md
  jwt-validation.md
  session-management.md
  refresh-token-logic.md
```

## Steps

### Step 1: Confirm the target

If the file is under ~80 lines, tell the user it does not need atomization and stop (unless they insist).

### Step 2: Analyze and propose the split

Read the full file. Identify split points:

- H2 headings (`## `) are the primary split signal — one atom per H2.
- H3s stay with their parent H2 unless a sub-topic exceeds ~60 lines on its own.
- An H2 that itself mixes two concerns ("## Setup and Configuration") becomes two atoms with specific names.
- Sections under ~15 lines: prefer merging into a related atom over creating a fragment.
- Never split a code block from the prose that introduces it. A long file that is one function with comments is one concern — leave it alone.
- No H2s at all: split on natural topic breaks and propose generated titles.

Present the proposed split as a table (new file, content, approximate lines) and wait for confirmation before creating anything.

### Step 3: Create the atoms

Create the topic folder and write each atom:

```markdown
---
type: atomic
tags: <inherit relevant tags from the original>
last-updated: <today YYYY-MM-DD>
see-also:
  - "[index](index.md)"
---

# <Section Title>

<original section content, verbatim>
```

Atom filenames are kebab-case and topic-descriptive — name by topic, not mechanically from the heading text (`## OAuth 2.0 Authorization Code Flow` → `authorization-code-flow.md`).

### Step 4: Create the index and remove the original

Write `index.md` in the new folder:

```markdown
---
type: index
tags: <inherit from original>
last-updated: <today YYYY-MM-DD>
---

# <Topic Name>

<2–3 sentence description of what this folder covers.>

| Note | Covers |
|------|--------|
| [oauth-flow](oauth-flow.md) | One-line description |
| ... | ... |
```

Then delete the original monolith file — its content now lives in the atoms and its role is taken by `index.md`.

### Step 5: Repair inbound links

Grep the whole KB (both `[text](path)` markdown links and `[[wikilinks]]`) for references to the old file path/name. Update each to point at the new `index.md` — or better, at the specific atom if the surrounding context makes the concern clear. Report every link updated.

### Step 6: Update the parent index and knowledge map

Replace the old file's row in the parent folder's `index.md` with the new folder, keeping the description. If the split created a new top-level topic folder, add it to the Knowledge map in the KB's `CLAUDE.md`.

### Step 7: Report

List: the new folder, atoms created, links repaired, parent index updated. Suggest a health check if the split was large.

## Rules

- Each atom covers exactly one concern.
- The index contains no substantive prose — routing table plus a brief overview only.
- Never lose content: every line of the original must land in exactly one atom (or be consciously dropped with the user's agreement).
- Always repair inbound links in the same pass — never leave the KB with broken links.
