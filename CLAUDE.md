# CLAUDE.md — Curriculum Codebase Guide

This file provides context for AI assistants working in this repository.

---

## Project Overview

**Curriculum** is [Enki](https://enki.com)'s open-source educational content repository. It contains thousands of bite-sized learning insights, exercises, and practice questions organized by programming language and technology topic.

**License:** [Creative Commons Attribution-NonCommercial-ShareAlike 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) — content may not be used commercially, must attribute Enki, and derivatives must use the same license.

---

## Repository Layout

```
/
├── CLAUDE.md                  # This file
├── README.md                  # Project overview and contribution guide
├── CHANGELOG.md               # History of content changes
├── LICENSE.md                 # CC BY-NC-SA 4.0
├── .archived/                 # Retired/archived content (do not edit)
├── airtable/
├── blockchain/
├── coding-intro/
├── comp-sci/
├── cpp/
├── csharp/
├── data-analysis/
├── docker/
├── generative-ai/
├── git/
├── glossary/
├── go/
├── intro-to-nfts/
├── java/
├── javascript/
├── kotlin/
├── linux/
├── lua/
├── mongodb/
├── nocode-webflow/
├── python/
│   ├── functional-programming/
│   ├── python-core/            # Core language (30+ sub-topics)
│   ├── python-matplotlib/
│   ├── python-numpy/
│   ├── python-pandas/
│   ├── python-playground-questions/
│   └── tech-interview-questions-py/
├── r/
├── react/
├── regular-expressions/
├── security/
├── spreadsheets/
├── sql/
├── swift/
├── tech-interviews/
├── typescript/
├── web/
└── zapier/
```

### Content Structure

Each topic is organized into workouts, which contain individual insights:

```
<topic>/
└── <sub-topic>/
    └── <workout-slug>/
        ├── README.md           # Optional workout overview
        └── <insight-slug>/
            └── README.md       # Single insight — the atomic learning unit
```

Example path: `python/python-core/looping/for-loops-in-python/README.md`

---

## Insight Format

Each insight `README.md` follows Enki's structured Markdown format:

```markdown
---
author: <github-username>
levels:
  - basic
  - medium
type: normal
category: must-know
tags:
  - introduction
  - workout
parent: <parent-slug>
---

# Insight Title

Content paragraphs...

```language
code example
```

---
## Practice

Practice question...

* Answer A
* Answer B
* ***Correct Answer***
* Answer D

---
## Revision

Revision question...

* ***Correct Answer***
* Wrong Answer
```

**Rules for content:**
- `levels`: one or more of `basic`, `medium`, `advanced`
- `type`: `normal`, `tetris` (fill-in-the-blank), `workout` (no practice question)
- Correct answers in practice/revision sections are wrapped in `***triple asterisks***`
- Code blocks must specify the language for syntax highlighting
- English only

---

## Development Workflows

This is a **content-only repository** — there is no build system, test runner, or package manager. Contributions are made by editing or adding Markdown files.

### Adding an Insight

1. Find or create the appropriate `<topic>/<sub-topic>/<workout>/` directory.
2. Create `<insight-slug>/README.md` following the format above.
3. Mirror the frontmatter structure of existing insights in the same workout.
4. Open a PR against the default branch.

### Editing an Insight

1. Locate the file (browse the directory tree or use GitHub search).
2. Edit in place — fix typos, update code samples, correct answers.
3. Open a PR.

### Branch Naming Conventions

- Community contributions: `<GitHubUsername>-<description>`
- Content fixes: `<GitHubUsername>-patch-<n>`
- AI-generated branches: `claude/<task-slug>`

---

## Key Conventions

- **Markdown only:** all content is `.md`. No source code files, scripts, or tooling configs belong here.
- **Attribution:** new insights must include `author:` in frontmatter.
- **No commercial use:** all contributions fall under CC BY-NC-SA 4.0. Do not include content from sources with incompatible licenses.
- **No placeholders:** do not leave `TODO` markers or incomplete content in committed files.
- **Archived content:** the `.archived/` directory contains retired content. Do not edit it.
- **CHANGELOG:** significant content additions are tracked in `CHANGELOG.md`.

---

## AI Assistant Conventions

### Do

- **Read before editing:** always read a file before modifying it
- **Match existing style:** mirror frontmatter structure, heading levels, and code block conventions of existing insights in the same workout
- **Minimal changes:** fix only what is requested; avoid touching unrelated files
- **Develop on `claude/claude-md-docs-JOqAm`:** never push directly to the default branch

### Do Not

- Create content that could be used commercially or that violates CC BY-NC-SA 4.0
- Add emoji unless explicitly requested
- Add `TODO` or placeholder markers in content files
- Create summary, README, or index files unless explicitly requested
- Edit files in `.archived/`

### GitHub

- Use `mcp__github__*` tools for all GitHub interactions
- Scope is limited to `hanyy07/curriculum`
- Always create a draft PR after pushing a new branch

---

## Key Files

| File | Purpose |
|---|---|
| `README.md` | Contribution guide and project overview |
| `CHANGELOG.md` | Full history of content changes |
| `LICENSE.md` | CC BY-NC-SA 4.0 license |
| `.archived/` | Retired content (do not edit) |
| `CLAUDE.md` | This file |
