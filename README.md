# Atomic Knowledge — a Claude skill

Organize your markdown notes so that anything you (or Claude) look up comes back as a focused, single-topic file instead of a giant document. One concern per file, index pages for navigation, and a simple capture loop:

> drop anything in **inbox/** → ask Claude to "process my inbox" → it files everything into **knowledge/** → originals are kept in **archive/** → active drafts live in **WIP/**

## Install

**Claude Code (CLI or desktop app):** copy this whole folder to:

```
~/.claude/skills/atomic-knowledge/
```

**claude.ai:** zip this folder and upload it under Settings → Capabilities → Skills.

That's it — no plugins, no MCP servers, no specific note app required. Works with any folder of markdown files (and plays fine with Obsidian, VS Code, GitHub, etc.).

## Use

Open Claude in (or point it at) the folder where you want your knowledge base, then:

| Say... | It will... |
|--------|-----------|
| "Set up a knowledge base here" | Create the structure: `CLAUDE.md`, `inbox/`, `knowledge/`, `WIP/`, `archive/` |
| "Process my inbox" | File everything in `inbox/` into atomic notes, archive the originals |
| "Add a note about X" | Create a properly named, linked note in the right place |
| "Atomize this file" | Split an oversized note into a folder of focused notes with an index |
| "Health check my knowledge base" | Find broken links, orphaned notes, oversized files, missing indexes |

The setup also writes a `CLAUDE.md` into your knowledge base folder, so any Claude session in that folder follows the rules automatically — even on a machine without this skill installed.

## Why bother

Notes drift toward junk-drawer files: a page called `infrastructure.md` ends up holding networking, deploys, vendor contacts, and the WiFi password. Searching "WiFi" returns all of it; asking an AI about deploys hands it all of it. When each file covers exactly one thing, retrieval is sharp and answers stay grounded. The cost is a few more files and some link upkeep — this skill does the upkeep.
