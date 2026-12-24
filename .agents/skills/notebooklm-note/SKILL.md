---
name: notebooklm-note
description: >-
  Query and research topics from NotebookLM via MCP, supplement with session
  context or existing vault notes, and write or update structured Markdown notes
  in the Obsidian vault under obsidian/.
---

# NotebookLM to Obsidian Note Workflow

Use this skill when the user wants to search or ask NotebookLM about a topic,
combine the findings with discussion/context from the current session, and save
or update a note in `/home/txdat/work/notes/obsidian/`.

## Vault Structure

Place notes in the matching directory under `obsidian/`:

- `obsidian/computer-science/` — `algorithms/`, `concurrency/`, `database/`, `distributed/`, `os/`
- `obsidian/engineering/` — `design-data-intensive-applications/`, `design-patterns/`, `infrastructure/`, `message-queue/`, `postgresql/`, `programming-languages/`, `projects/`, `roadmaps/`, `system-architecture/`, `system-design/`
- `obsidian/english/` — English learning notes
- `obsidian/tools/` — CLI tools, dev tools (e.g., `git.md`, `k8s.md`)

Check existing files in the target folder first to avoid duplicates; prefer
updating an existing note when the topic already has one.

## Quartz-Compatible Frontmatter

The vault is published with Quartz (`site/quartz.config.yaml`), which renders
`description`, `tags`, and `aliases` via `@quartz-community/note-properties` and
reads `title`, `created`, `modified`, `draft`, and `unlisted`.

Use this minimal YAML frontmatter for new notes (and when touching an existing
note):

```yaml
---
title: <Human-readable title>
description: <1-sentence summary of the note>
tags:
  - <domain>
  - <topic>
created: YYYY-MM-DD
modified: YYYY-MM-DD
---
```

Optional fields (include only when needed):
- `aliases: [<short-name>, <alt-name>]` — adds Quartz redirect aliases
- `draft: true` — excludes WIP notes from the published Quartz site
- `unlisted: true` — hides from Quartz explorer/search while keeping the URL live

## Lightweight Templates by Note Type

Pick the template that matches the note's purpose; do not force unrelated note
types into a single rigid structure.

### 1. Research / Concept Note (default for NotebookLM + session)

```markdown
---
title: ...
description: ...
tags:
  - ...
created: YYYY-MM-DD
modified: YYYY-MM-DD
---

## tldr

- 2-3 bullet takeaway points.

## core concepts

- Structured notes synthesized from NotebookLM and session context.

## tradeoffs / examples

- Practical examples, code snippets, edge cases, or comparisons added in the session.

## related

- [[related-note]]

## references

- NotebookLM: `<notebook name>` — <source title(s) / citations>
- <Any external URLs or books>
```

### 2. Cheatsheet / Tool Note (`obsidian/tools/`)

Keep it terse: frontmatter + topic headings (`# <task>`) + short bullets and
fenced code blocks (matching existing files like `obsidian/tools/git.md`).

### 3. Problem / Algorithm Note (`obsidian/computer-science/algorithms/`)

Keep it terse: frontmatter + problem link, key insight bullets, and fenced code
blocks (matching existing files like `obsidian/computer-science/algorithms/arrays.md`).

## Steps

1. **Query NotebookLM**
   - Use the `notebooklm` MCP server tools to list notebooks (if not specified)
     and query the relevant notebook(s).
   - If the `notebooklm` MCP server returns an auth error, tell the user to run
     `nlm login` in their terminal and retry.
   - Preserve key facts, source names, and citations returned by NotebookLM.

2. **Cross-check & Supplement**
   - Search existing notes in `obsidian/` for related topics to link via
     shortest-path Obsidian wikilinks (`[[note-name]]`, supported by Quartz's
     `markdownLinkResolution: shortest`) or extend an existing file.
   - Combine NotebookLM's grounded findings with explanations, examples,
     tradeoffs, or code snippets from the current `agy` session.
   - Clearly distinguish source-backed claims from session additions when
     relevant.

3. **Write / Update the Obsidian Note**
   - Use lowercase filenames (spaces or hyphens matching sibling files).
   - Do not rewrite untouched sections of existing legacy notes unless asked;
     apply lazy refactoring (add/update frontmatter + `modified` date when
     editing an existing note).
   - After writing, report the exact file path and briefly summarize what came
     from NotebookLM vs. what was supplemented in the session.
