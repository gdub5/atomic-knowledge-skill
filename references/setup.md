# Init: Set Up a New Knowledge Base

Create the standard structure in a folder the user chooses.

## Steps

### Step 1: Confirm the root folder

Ask where the knowledge base should live if the user has not said (e.g., `~/Documents/KnowledgeBase`). If the folder exists and is non-empty, list what is there and confirm before proceeding — never overwrite existing content.

### Step 2: Create the structure

```
<kb-root>/
  CLAUDE.md
  inbox/
  knowledge/
    index.md
  WIP/
  archive/
```

- Write `CLAUDE.md` from the template in `references/claude-md-template.md`. It is self-contained — the KB works in any Claude session even without this skill installed. Fill in the **Knowledge map** table with the topic folders created in Step 3 (or leave the placeholder row removed and the table empty if none yet); leave **Local rules** empty. Tell the user that CLAUDE.md is the KB's control file: it holds the folder map and is where their future rules and preferences will be recorded.
- Create `knowledge/index.md` as the master index:

```markdown
---
type: index
tags: []
last-updated: <today YYYY-MM-DD>
---

# Knowledge Index

Master index for this knowledge base. Each topic folder below has its own index.

| Topic | Covers |
|-------|--------|
```

(The table starts empty and grows as topic folders are created.)

- Drop a short `README.md` into `inbox/`, `WIP/`, and `archive/` explaining each folder's purpose in 2–3 lines, so the folders are never empty and their role is self-documenting. Example for inbox: "Drop anything here — raw notes, pasted articles, meeting notes. Ask Claude to 'process my inbox' to file it into knowledge/. Originals move to archive/ after processing."

### Step 3: Optional seed topics

Ask the user if they already know their main topic areas (e.g., work, health, projects). For each, create `knowledge/<topic>/index.md` and add a row to both the master index (`knowledge/index.md`) and the Knowledge map in `CLAUDE.md`. Do not invent topics — an empty knowledge base is fine; topics emerge from inbox processing.

### Step 4: Migrate existing notes (if any)

If the user has existing notes they want to bring in, do NOT atomize them all up front. Move them into `inbox/` and process them in batches with the process-inbox workflow, so each file gets properly routed.

### Step 5: Report

Show the created tree and explain the loop in one paragraph: drop things in `inbox/`, ask to "process my inbox", find knowledge in `knowledge/`, work in `WIP/`, processed originals in `archive/`.
