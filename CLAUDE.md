# CLAUDE.md — Curriculum Codebase Guide

This file provides context for AI assistants working in this repository.

---

## Project Overview

This repository contains the open-source educational content for the [Enki](https://enki.com) learning platform. Content covers 37+ programming and tech topics and is consumed by the Enki platform backend — there is no build process in this repo.

- **Repository:** `hanyy07/curriculum`
- **Primary branch:** `main`
- **License:** [Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International](LICENSE.md) (CC BY-NC-SA 4.0)
- **Content type:** Markdown files with YAML frontmatter + structured `README.md` metadata files
- **No build system, no CI, no dependencies** — pure content

---

## Repository Layout

```
curriculum/
├── CHANGELOG.md              # Release history of content changes (~130KB)
├── LICENSE.md                # CC BY-NC-SA 4.0 full text
├── README.md                 # Project intro and contributor guidelines
├── .archived/                # Deprecated content (do not edit; kept for history)
│   ├── blockchain/
│   ├── comp-sci/
│   ├── docker/
│   ├── git/
│   ├── ios/
│   ├── java/
│   ├── javascript/
│   ├── linux/
│   ├── mongodb/
│   ├── python/
│   ├── security/
│   ├── spreadsheets/
│   └── ...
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
├── python-data-analysis/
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

---

## Subject Categories

| Category | Subjects |
|---|---|
| **Languages** | python, javascript, typescript, java, go, cpp, csharp, kotlin, swift, lua, r |
| **Web / Frontend** | react, web, nocode-webflow |
| **Data / Databases** | sql, mongodb, data-analysis, python-data-analysis |
| **Infrastructure** | docker, linux, git |
| **Specialized** | blockchain, generative-ai, tech-interviews, security, regular-expressions |
| **Platforms / No-code** | airtable, zapier |
| **Other** | glossary, intro-to-nfts, spreadsheets, coding-intro, comp-sci |

---

## Directory Structure Within a Subject

Each subject directory follows this structure:

```
python/
├── README.md                        # Subject metadata (see below)
├── python-core/
│   ├── README.md                    # Module metadata
│   ├── meet-python/                 # Lesson group
│   │   ├── python-hello-world.md   # Individual lesson
│   │   ├── why-learn-python.md
│   │   └── python-versions.md
│   └── control-flow-i/
│       └── ...
├── functional-programming/
│   └── ...
└── python-playground-questions/
    └── ...
```

Lesson groups contain related `.md` files. Directories use **kebab-case** throughout.

---

## Content Format: Lesson Files

Every lesson is a Markdown file with a YAML frontmatter block:

```yaml
---
author: emmab

tags:
  - introduction           # difficulty/type tag (see Tag System below)

type: normal               # "normal" or "practice"
category: coding           # "coding", "tip", "must-know", etc.

setupCode:
  startingPoint: |
    # Code shown in the interactive editor
    print("Hello!")

practiceQuestion:
  formats:
    - fill-in-the-gap      # or: type-in-the-gap
  context: standalone

revisionQuestion:
  formats:
    - fill-in-the-gap
  context: standalone

links:
  - "[Link Text](url){website}"   # or {video}, {article}
---

# Lesson Title

---

## Content

Main lesson body in Markdown...

---

## Practice

Practice question / exercise body...
```

### Tag System

| Tag | Meaning |
|---|---|
| `introduction` | Fundamental concepts, entry-level |
| `workout` | Hands-on exercises, applied practice |
| `deep` | Advanced deep-dives |
| `obscura` | Edge cases and rarely-known facts |
| `practice` | Guided practice questions |

---

## Subject README.md Metadata Schema

Each subject and module has a `README.md` with structured YAML metadata (not frontmatter — raw YAML at the file root):

```yaml
name: Python

description: One of the easiest languages to learn. But we go advanced too.

color: D2FFA6          # Hex color for platform UI (no leading #)

icon: https://img.enkipro.com/...png

language: python       # Identifier used by the platform

availableAspects:
  - introduction
  - workout
  - deep
  - obscura

startingPoints:
  - title: Data Science
    subtitle: Data Science and DataViz with NumPy, Pandas, and Matplotlib
    icon: 📊
    workout: python-numpy-intro   # lesson slug to start from

sections:             # Ordered curriculum sections
  - 0:
    - lesson-slug-1
    - lesson-slug-2
  - 1:
    - lesson-slug-3

standards:            # Competency standards mapping
  - name: Standard Name
    description: What this standard covers
    objectives:
      0: First objective description
      1: Second objective description
```

---

## Naming Conventions

- **Directories:** kebab-case (`python-core`, `control-flow-i`, `meet-python`)
- **Lesson files:** kebab-case `.md` (`python-hello-world.md`, `why-learn-python.md`)
- **Section numbering:** sequential integers starting from `0`
- **Author field:** first name only, lowercase (e.g., `emmab`, `alexd`)

---

## Archived Content

The `.archived/` directory contains deprecated subjects and lessons removed from the live platform. **Do not edit files in `.archived/`.** If a subject needs to be retired:

1. Move the entire subject directory into `.archived/<subject>/`
2. Note the reason in `CHANGELOG.md`

---

## No Build Process

This repo has no build system, test runner, or CI workflows. Content is pulled directly by the Enki platform backend. When editing:

- Validate YAML frontmatter manually (invalid frontmatter will break platform rendering)
- Ensure Markdown is well-formed
- Follow the established file naming and directory structure conventions exactly

---

## Contributing: Adding a New Lesson

1. Identify the correct subject directory and lesson group (or create a new lesson group directory in kebab-case)
2. Create a new `.md` file following the lesson file format above
3. Add the required frontmatter fields: `author`, `tags`, `type`, `category`
4. Add the lesson slug to the appropriate `sections` entry in the parent `README.md`
5. Update `CHANGELOG.md` with a brief entry describing the addition

## Contributing: Adding a New Subject

1. Create a new top-level directory in kebab-case
2. Add a `README.md` with the full metadata schema (name, description, color, icon, language, availableAspects, startingPoints, sections, standards)
3. Add at least one module sub-directory with its own `README.md` and lesson files
4. Add an entry to `CHANGELOG.md`

---

## Key Conventions

- **No executable code** in this repo — only `.md` files and `README.md` metadata
- **No dependencies, no lock files, no node_modules** — never introduce a build step
- **YAML frontmatter is required** on all lesson files — never commit a lesson without it
- **One lesson = one file** — do not combine multiple distinct lessons into one file
- **Lesson slugs** are derived from the filename without the `.md` extension
- **Content is platform-agnostic Markdown** — avoid HTML tags in lesson bodies
- **License compliance:** all contributed content must be compatible with CC BY-NC-SA 4.0

---

## AI Assistant Rules

### Do

- **Read before editing** — always read a file before modifying it
- **Follow frontmatter schema exactly** — missing or malformed fields break platform rendering
- **Respect naming conventions** — kebab-case everywhere
- **Commit to the designated branch** — currently `claude/claude-md-docs-g4eAV`

### Do Not

- Push to `main`
- Add any build tooling, `package.json`, or scripts
- Edit files in `.archived/`
- Create README or documentation files unless explicitly asked
- Introduce content that conflicts with the CC BY-NC-SA 4.0 license

---

## Updating This File

Update CLAUDE.md whenever:
- New content categories or subject structures are introduced
- The frontmatter schema changes (new required fields)
- Naming or organizational conventions change
- The archive process changes

Include the CLAUDE.md change in the same commit as the work it documents.
