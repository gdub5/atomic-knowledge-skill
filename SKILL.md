---
name: atomic-knowledge
description: Set up and maintain a markdown knowledge base using the Atomic Knowledge pattern — one concern per file, index pages for routing, and an inbox → knowledge → archive flow. Use when the user asks to "set up a knowledge base", "initialize my knowledge base", "process my inbox", "add this to my knowledge base", "file this note", "atomize this file", "split this note", "health check my knowledge base", "audit my notes", "find broken links", or wants markdown notes organized so retrieval (by humans or AI) returns focused content. Works on any plain markdown folder — no specific editor or plugin required.
---

# Atomic Knowledge Base

A pattern for organizing markdown knowledge so retrieval — by humans, full-text search, or AI assistants — returns the focused content the reader needs, not a sprawling document mixing five topics.

The core idea is the **Lego Block** principle: every file covers a single concern, files snap together through links, and larger answers are composed by retrieving the small pieces that fit.

## The Standard Structure

Every knowledge base managed by this skill uses this layout:

```
<kb-root>/
  CLAUDE.md        ← instructions for any AI session in this folder (the only file at root)
  inbox/           ← raw capture: drop anything here, unprocessed
  knowledge/       ← the atomic knowledge base itself
    index.md       ← master index (routing table)
    <topic>/       ← one folder per topic area
      index.md     ← topic index (required in every subfolder)
      <atom>.md    ← atomic files, one concern each
  WIP/             ← active work in progress (drafts, projects, thinking)
  archive/         ← processed inbox originals, kept as a record
```

Rules of the structure:
- The root stays clean: `CLAUDE.md` plus these four folders, nothing else.
- Every directory created under `knowledge/` MUST contain an `index.md` routing to its contents.
- Knowledge lives only in `knowledge/`. `inbox/`, `WIP/`, and `archive/` are exempt from atomic rules.

## The KB's CLAUDE.md Is a Living Control File

The `CLAUDE.md` written during init (template: `references/claude-md-template.md`) is not a static copy — it carries three things and every workflow keeps it current:

1. **The core rules** — so any AI session in the folder behaves correctly without this skill installed.
2. **The Knowledge map** — a table of `knowledge/`'s topic folders and what each covers. Any workflow that creates, renames, or removes a topic folder updates this map (and `knowledge/index.md`) in the same change.
3. **Local rules** — the owner's accumulated conventions. Whenever the user states a preference, correction, or standing rule ("always tag X", "from now on put recipes under cooking/"), confirm it and record it as a dated bullet in the Local rules section of the KB's `CLAUDE.md` — not just applied once and forgotten.

## The Lifecycle

1. **Capture** — anything goes into `inbox/` as-is (notes, pasted articles, meeting notes, voice-memo transcripts).
2. **Process** — each inbox item is split into concerns and routed into atomic files in `knowledge/` (updating existing atoms or creating new ones, and updating indexes).
3. **Archive** — the processed original moves to `archive/`, prefixed with the processing date. Nothing is deleted.
4. **Work** — anything being actively drafted or developed lives in `WIP/` until it is ready to be distilled into `knowledge/`.

## The Five Core Rules

1. **One concern per file.** A file should answer "what is this about?" in a single phrase. If describing it needs a comma, split it.
2. **Index pages route, they don't hold content.** An `index.md` is a short routing table linking to each atom. No prose beyond a 2–3 sentence overview.
3. **Subfolders for atomic groups.** Atoms live in a named topic folder with its own `index.md`. The pattern is recursive: a topic that grows internal structure gets its own subfolder and index.
4. **External pointers go to atomic files.** Tickets, tasks, prompts, and bookmarks should point at the most specific atom — never at an index.
5. **Route new content to atomic files.** When new information arrives, find the atom that owns that concern, or create one. Never append content to an index.

The bias is toward creating new atoms. A file that ends up small is fine; a file that grew into a junk drawer is the actual problem.

## Workflows

Read the matching reference file before executing a workflow — each contains the full step-by-step procedure.

| User asks to... | Workflow | Reference |
|---|---|---|
| Set up / initialize a knowledge base | **Init** | `references/setup.md` |
| Process the inbox, file these notes | **Process inbox** | `references/process-inbox.md` |
| Create a note about X, add knowledge about X | **New note** | `references/new-note.md` |
| Split / atomize / break up a file | **Atomize** | `references/atomize.md` |
| Health check, audit, find broken links or monoliths | **Health check** | `references/health-check.md` |

Naming rules and frontmatter templates shared by all workflows: `references/naming-and-frontmatter.md`.

## Conventions Quick Reference

- **Filenames:** kebab-case only, matching `^[a-z0-9]+(-[a-z0-9]+)*\.md$`. No dates, no versions, no spaces, no uppercase. Name by what, not when. (Exception: `archive/` files are prefixed with their processing date.)
- **Links:** standard relative markdown links — `[oauth-flow](../auth/oauth-flow.md)`. If the user's editor is Obsidian, `[[wikilinks]]` are also acceptable; detect which style the KB already uses and stay consistent. Parse both styles when analyzing links.
- **Frontmatter:** every knowledge file carries `type` (`atomic` or `index`), `tags`, `last-updated` (YYYY-MM-DD), and atoms carry `see-also` links to related atoms.
- **Size signals:** an atom past ~80 lines covering 2+ topics should split; past ~150 lines it must split.

## Operating Discipline

- Always confirm a proposed split, new file path, or inbox routing plan with the user before creating or moving files.
- Never overwrite or delete existing files without surfacing it first. Processing the inbox moves originals to `archive/` — it never deletes them.
- Read the KB's `CLAUDE.md` Local rules before any workflow and follow them — they override the defaults here. Capture new rules the user states back into that section.
- The hardest part of the pattern is routing discipline: when new info arrives, the five-second question is "which atomic file owns this?" If no file owns it, create one. Never dump into an index or the nearest big file.
