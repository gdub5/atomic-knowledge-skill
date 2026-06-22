# Health Check

Audit the knowledge base for structural problems: rule violations and link-graph problems. Combines a compliance audit with link analysis.

## Scope

Default scope is `knowledge/`. The user may narrow to a subfolder. `inbox/`, `WIP/`, and `archive/` are always excluded — they are exempt from atomic rules.

## Checks

Enumerate all `.md` files in scope first (a single glob), then run checks cheapest-first. Parse links in both styles: `[text](relative/path.md)` and `[[wikilink]]`.

### A. Naming violations (filename only — no reads needed)

Flag any filename not matching `^[a-z0-9]+(-[a-z0-9]+)*\.md$`: uppercase, spaces, underscores, date patterns (`2026-01-15-...`), version suffixes (`-v2`).

### B. Structure violations

- Any folder under `knowledge/` missing an `index.md`.
- Any file at the KB root other than `CLAUDE.md`.
- Loose topic files sitting next to unrelated topic folders that should be grouped.
- **Stale knowledge map:** the Knowledge map table in the KB's `CLAUDE.md` doesn't match the actual topic folders in `knowledge/` (missing rows, rows for deleted folders, or descriptions that no longer fit).

### C. Monolith detection

Read each file (or its first ~10 lines first, to skip indexes cheaply):
- **Critical:** >150 lines regardless of headings.
- **High:** >100 lines AND ≥2 H2 headings.
- Not a monolith even if long: a single code block with commentary; index pages inflated by link tables.

### D. Bloated indexes

For each `index.md` (or file with `type: index`): count lines that are not links, headings, table rows, or blank. More than ~30 such lines = bloated index (content that belongs in an atom).

### E. Broken links

For every file, extract outgoing links and resolve them relative to the file. Any link to a non-existent file is broken. Group by source file.

### F. Index coverage

For each folder: any `.md` file in it that is not linked from the folder's `index.md` is a coverage gap.

### G. Orphans, islands, dead ends

Using the link map already built in E:
- **Orphan:** an atom no other file links to (index links count).
- **Island:** zero links in AND out — completely disconnected.
- **Dead end:** linked-to but links out to nothing. Acceptable for glossary-style short notes; flag only substantive notes with no `see-also`.

## Report Format

```markdown
## Knowledge Health Report
**Scope:** <folder>   **Files:** N

| Metric | Count | Rate | Status |
|--------|-------|------|--------|
| Monoliths | N | N% | 🟢/🟡/🔴 |
| Broken links | N | N% | 🟢/🟡/🔴 |
| Index coverage gaps | N | N% | 🟢/🟡/🔴 |
| Orphans | N | N% | 🟢/🟡/🔴 |
| Naming violations | N | N% | 🟢/🟡/🔴 |
```

Then one section per non-empty category with file, issue, and recommended action. Omit empty sections. If fully clean, say so plainly.

### Thresholds

| Metric | Healthy | Watch | Critical |
|--------|---------|-------|----------|
| Orphan rate | <5% | 5–15% | >15% |
| Broken links | 0% | <2% | >2% |
| Index coverage | 100% | >90% | <90% |
| Island rate | <2% | 2–10% | >10% |

A new knowledge base naturally runs high orphan rates for the first month — the trend matters more than the absolute number. Suggest monthly checks while building, quarterly at steady state.

## Offer Repairs

After the report, offer to: fix broken links (review each), add missing entries to indexes, sync the Knowledge map in `CLAUDE.md`, link orphans from their nearest index, split the worst monolith (use the atomize workflow), or just leave the report. Execute only what the user picks, and verify each fix.
