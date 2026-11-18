# Template Usage Reference

How an agent (the Pipeline B scaffold stage) turns a file in
`../templates/` into a page stub. The template is the structure; the
rules for the prose are the C-, R-, and G-rules.

## Procedure

1. **Classify the request** with the type table in `../SKILL.md` and
   note the template file. For Example documentation the template is
   a skeleton only; the content rules are R20-R23 in
   `skill-r-rules` and the C4 page of `skill-c-rules`.
2. **Read the type entry** in `content-types.md` (contents, boundaries,
   definition of done). The definition of done is the list of things
   the filled page must be able to satisfy; the stub must leave room
   for each item.
3. **Read one sibling** of the same type in the target module, if one
   exists, for module-local conventions: group names, copyright year
   and header style, `\section1` casing, whether `\inqmlmodule` is
   explicit. The sibling is authoritative for local conventions only;
   the template is authoritative for structure.
4. **Copy the template** and:
   - Replace the template's two header lines. They carry the license of
     the template (BSD-3-Clause), not of documentation. A new page gets
     the documentation header with the current calendar year:
     `// Copyright (C) {year} The Qt Company Ltd.` and
     `// SPDX-License-Identifier: LicenseRef-Qt-Commercial OR GFDL-1.3-no-invariants-only`
     (see `skill-qdoc/references/stub-patterns.md`, "Mandatory header
     for new `.qdoc` files").
   - Delete every plain `/* ... */` instruction comment. Only `/*! ... */`
     blocks remain.
   - Delete bracketed guidance inside the `/*! ... */` block, such as
     `[Evaluator opening: ...]`.
   - Replace each `{placeholder}` with the value from the input. Where
     the input supplies nothing, write `{TODO: hint}` — the hint says
     what to fill in and where to look, never a bare `{TODO}`. Hint
     text is ASCII and stays within 80 columns.
   - Keep `\ingroup` lines as they are in the template; substitute
     `{module}` and `{area}` per the placeholder vocabulary below. For
     `explanations-{area}`, use one of the areas listed in `../SKILL.md`.
   - Apply the file name pattern of the type, then canonicalize with
     `skill-qdoc-output` (dots to hyphens, lower case).
5. **Type-specific steps:**
   - *Module overview* — for a C++-only module, delete the
     `{using the qml api}` include line and the
     `\l{{Qt Module Name} QML Types}` entry under "Reference and
     examples"; for a QML-only module, delete the
     `\l{{Qt Module Name} C++ Classes}` entry instead. Delete the qmake
     section if the module does not support qmake. Delete the
     "Limitations" section if the module has no limitations; if it has
     more than fit there, also offer a Known limitations page.
   - *Known limitations* — never emit the page for a module without
     limitations. Link it from the "Limitations" section of the module
     overview, and place it first in TOC slot 9, before the platform
     notes pages.
   - *How-to* — if the module has no `\group {module}-how-tos` page yet,
     emit the group page from the end of the template as a second
     suggestion. Link the group page from the module overview.
   - *Tutorial* — a multi-part tutorial uses
     `{module}-tutorial-{name}-{part}.html`; the parts are ordered by
     their position on the module TOC page, not by `\nextpage`.
   - *CMake command* — `\summary {…}`, not `\brief`. Group
     `cmake-commands-{module}`. See
     `skill-qdoc/references/cmake-reference.md` for `\cmakecommandsince`
     and the argument table conventions. On the TOC page the module's
     CMake commands group page is slot 7, directly after the module's
     tooling page.
   - *CLI tool* — nest the page under the module's "{Module} Tooling"
     page on the TOC page; create that page if absent.
   - *Module TOC* — delete the entries for slots the module does not
     fill. Never leave an empty slot.
6. **Propose the TOC entry** — apply skill-toc-tree Procedure A. The
   entry goes into the slot the type belongs to
   (`module-toc-standard.md`, slot table), in the position that keeps
   the slot order.
7. **Wrap** — check line length (R40 in `skill-r-rules`) on the
   result. Template lines are already within 80 columns; filled
   placeholders often are not.
8. **Self-check** — before output, confirm: no plain `/* ... */`
   comment remains (`grep -n '^/\*[^!]'`); no `{placeholder}` remains
   other than `{TODO: ...}` (`grep -nE '\{[A-Za-z][^}]*\}' | grep -v '{TODO:'`
   on the body, then discard hits that are QDoc brace arguments such as
   `\c {...}` or `\l{...}`); every `\l` target is an existing title or a
   `{TODO}`; the file starts with the copyright header.

## Placeholder Vocabulary

| Placeholder | Value | Example |
|---|---|---|
| `{module}` | the module's documentation file-name prefix, as used by its `{module}-toc.html` page | `qtmultimedia` |
| `{Qt Module Name}` | the module's display title, as in its `\title` | `Qt Multimedia` |
| `{ModuleName}` | the CMake component after `Qt6::` | `Multimedia` |
| `{modulename}` | the qmake `QT +=` name | `multimedia` |
| `{QtModuleName}` | the QML import URI (may be dotted) | `QtMultimedia`, `QtQuick.Timeline` |
| `{platform}` | the target platform's page prefix | `android` |
| `{area}` | an `explanations-` area from `../SKILL.md` | `graphicsandmultimedia` |

## What May Be Removed from a Template

| Element | Removable? |
|---|---|
| `\section1` marked optional in the template's "How to use" block | Yes; list removed sections in the suggestion's Comments |
| Any other `\section1` | No. If the page has no content for it, keep the heading with a `{TODO: hint}` |
| Repeated list items, table rows, and `Step N` sections | Yes, adjust the count to the content |
| `\ingroup` | No |
| `\l{{Qt Module Name} QML Types}` / `C++ Classes` in the overview | Yes, for a C++-only / QML-only module |
| `\include {module-use.qdocinc}` lines | Only the QML include (C++-only module) and the qmake section (no qmake support) |
| The trailing `\group` block in how-to.qdoc | Yes, when the module already has the group page |

## Output

The filled page is one doc-diff suggestion (`skill-doc-diff`). The
suggestion's Comments name the content type and the template file, list
the `{TODO}` items, and list any optional sections that were removed.
