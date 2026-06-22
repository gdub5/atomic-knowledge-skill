# CLAUDE.md Template

Write this as `<kb-root>/CLAUDE.md` during init. It makes the knowledge base self-governing: any AI session opened in the folder follows the rules even without the atomic-knowledge skill installed.

`CLAUDE.md` is a **living document**, not a static copy. It has three jobs:

1. **Rules** — the core atomic-knowledge rules (generic, copied from the template below).
2. **Knowledge map** — the current folder layout of `knowledge/`, one row per topic folder. Built during init and updated by every workflow that creates, renames, or removes a topic folder.
3. **Local rules** — conventions the owner adds over time. Whenever the user states a preference, correction, or new convention ("always tag meeting notes with...", "from now on put recipes under cooking/"), record it in this section so every future session honors it.

When filling the template: replace the `<...>` placeholders; the Knowledge Map table starts with whatever topic folders exist (possibly none); the Local Rules section starts empty.

---

```markdown
# Knowledge Base Instructions

This folder is an atomic knowledge base. Follow these rules in every session.

## Structure

- `CLAUDE.md` — this file. The root contains only this file and the four folders below. Never create other files at root.
- `inbox/` — raw, unprocessed capture. Anything may be dropped here.
- `knowledge/` — the knowledge base. Atomic markdown files organized in topic folders.
- `WIP/` — active work in progress: drafts, projects, ongoing thinking. Exempt from atomic rules.
- `archive/` — originals of processed inbox items, prefixed with processing date. Read-only record; never edit or delete.

## Knowledge map

Current layout of `knowledge/`. One row per topic folder; each folder has its own `index.md` with the file-level detail.

| Folder | Covers |
|--------|--------|
| <topic>/ | <one-line description> |

**Keep this map current:** whenever you create, rename, or remove a topic folder in `knowledge/`, update this table AND `knowledge/index.md` in the same change. A session should be able to route content from this map alone, without listing the filesystem.

## Local rules

House conventions added by the owner. These extend (and where stated, override) the core rules above.

<!-- When the user states a new preference, convention, or correction — "always do X", "from now on...", "actually, put those under Y" — add it here as a bullet with the date. Confirm with the user before recording it. -->

- (none yet)

## Core rules for knowledge/

1. **One concern per file.** Each file answers a single question. If describing a file needs a comma, it should be split.
2. **Every folder has an `index.md`** — a routing table linking to each file in it, with a one-line description per entry. Indexes hold no content beyond a 2–3 sentence overview. Never append knowledge to an index.
3. **Route new content to the atomic file that owns it.** If no file owns the concern, create one (and add it to the folder's index). Bias toward creating new small files over growing existing ones.
4. **Link related atoms.** Use relative markdown links between related files and `see-also` frontmatter entries.
5. **Split files that grow.** Past ~80 lines covering 2+ topics, propose a split: the file's concerns become atoms in a new subfolder with an `index.md`.

## File conventions

- Filenames: kebab-case, lowercase, no spaces, no dates, no version suffixes. `oauth-flow.md`, not `OAuth Flow v2.md`. Name by what, not when.
- Frontmatter on every knowledge file:

  ```yaml
  ---
  type: atomic        # or: index
  tags: []
  last-updated: YYYY-MM-DD
  see-also: []        # atoms: relative links to related atoms
  ---
  ```

- Update `last-updated` whenever you modify a file.

## Processing the inbox

When asked to "process the inbox" (or similar):

1. For each file in `inbox/`: read it and identify the distinct concerns it contains.
2. For each concern, find the atomic file in `knowledge/` that owns it (search by filename and content). Update that file, or create a new one in the right topic folder if none owns it.
3. Update every affected `index.md` (and create topic folders + indexes as needed). If a topic folder was added, renamed, or removed, update the Knowledge map above to match.
4. Move the processed original to `archive/` renamed `YYYY-MM-DD-<original-name>.md` (today's date). Never delete it.
5. Present the routing plan (which content goes to which files) BEFORE making changes, and a summary after.

## When answering questions from this knowledge base

Retrieve the most specific atomic file(s) for the question — use indexes only to navigate, never as the answer source. Quote and cite file paths.
```
