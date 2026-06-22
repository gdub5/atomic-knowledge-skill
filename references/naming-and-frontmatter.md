# Naming and Frontmatter Conventions

Shared by all workflows.

## Filenames

Must match `^[a-z0-9]+(-[a-z0-9]+)*\.md$`. Folders follow the same rule (without `.md`).

| Bad | Problem | Replacement |
|-----|---------|-------------|
| `OAuth Flow.md` | Spaces, uppercase | `oauth-flow.md` |
| `2026-01-15-meeting.md` | Date in name | `q1-planning-meeting.md` |
| `auth_notes.md` | Underscore | `auth-notes.md` |
| `API Design v2.md` | Version + spaces + case | `api-design.md` |
| `notes.md`, `temp.md` | Too generic | name it after the content |

- Name by **what**, not **when**: `annual-planning-process.md` ages well; `q4-planning.md` does not.
- Differentiate similar topics with specificity, never numbers: `postgres-indexing.md` / `mysql-indexing.md`, not `indexing1.md` / `indexing2.md`.
- Versions live in `last-updated` frontmatter and version control, never in filenames.
- **One exception:** files in `archive/` are prefixed with their processing date (`2026-06-10-meeting-notes.md`) — there, the date IS the point.

## Frontmatter

**Atomic file:**

```yaml
---
type: atomic
tags: []
last-updated: 2026-06-10
see-also:
  - "[parent index](index.md)"
  - "[related atom](../other-topic/related-atom.md)"
---
```

**Index file:**

```yaml
---
type: index
tags: []
last-updated: 2026-06-10
---
```

| Field | Required | Notes |
|-------|----------|-------|
| type | yes | `atomic` or `index` |
| tags | optional | `area/subtopic` hierarchy; status tags like `status/draft`, `status/evergreen`; no dates in tags |
| last-updated | yes | YYYY-MM-DD; set on create and on every modification |
| see-also | atoms only | Links to parent index and related atoms |
| aliases | optional | Alternative names for the topic, useful for search; indexes mainly |

## Links

Default to standard relative markdown links: `[oauth-flow](../auth/oauth-flow.md)` — they work in every editor, on GitHub, and for AI tools. If the KB owner uses Obsidian and the existing files already use `[[wikilinks]]`, stay consistent with that style. When analyzing or repairing links, always parse both styles.

## Index Page Shape

```markdown
---
type: index
tags: []
last-updated: 2026-06-10
---

# <Topic Name>

<2–3 sentence description of what this folder covers.>

| Note | Covers |
|------|--------|
| [oauth-flow](oauth-flow.md) | The OAuth authorization flows we support |
| [jwt-validation](jwt-validation.md) | How JWTs are validated and rotated |
```

That is the entire index. No prose sections, no content, no "misc" notes at the bottom.
