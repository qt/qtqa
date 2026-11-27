---
name: skill-vale-qdoc
description: Vale QDoc parser reference — file routing by extension, grammars, QDoc scopes produced, code block exclusion, and common rule-not-firing causes
metadata:
  version: "1.1"
---

# skill-vale-qdoc

Reference for how Vale parses QDoc: file routing, scopes, config, and
common lint issues.

---

## File routing

| Extension | QDoc-aware | Needs |
|-----------|------------|-------|
| `.qdoc`, `.qdocinc` | Yes | Nothing extra |
| `.cpp`, `.h`, `.cxx`, `.cc` | Yes, with opt-in | `[formats]` entry and `Grammars = cpp` |
| `.qml` | Yes, with opt-in | `qml = qdoc` in `[formats]` and `Grammars = javascript` |

### Enabling C++ and QML linting

Add to `.vale-qdoc.ini`, then run `vale sync` to download the grammars:

```ini
Grammars = cpp, javascript

[formats]
cpp = qdoc
cxx = qdoc
h   = qdoc
qml = qdoc
```

Without the grammar, Vale prints
`W101 grammar "cpp" is not installed` (or `"javascript"` for `.qml`) and reads
comments by their delimiters only. Without `qml = qdoc`, a `.qml` file's
comments get no QDoc scopes even when the grammar is installed.

Only `/*!...*/` doc-comment blocks go through the QDoc pipeline.

---

## Scopes produced

The QDoc parser exposes these scopes:

| QDoc source | Scopes |
|-------------|--------|
| `\title` | `heading.h1`, `doc(h1)` |
| `\section1`, `\section2`, … | `heading.h2`, `heading.h3`, … (`doc(h2)`, …) |
| `\brief` | `text.class.brief`, `doc(div.brief)` |
| `\note` | `doc(div.note)` |
| `\warning` | `doc(div.warning)` |
| Prose paragraphs (also brief, note, warning text) | `paragraph`, `doc(p)` |
| `\target` / `\keyword` argument | `meta.anchor` |
| `\image` / `\inlineimage` file name | `meta.image` |
| Image alt text | `text`, `sentence` only (not `paragraph`) |
| `\code`…`\endcode` content | `raw` only |

All prose, headings included, is also in `text`, `sentence`, and `raw`.

`meta.*` scopes keep prose rules (`Vale.Terms`, `Microsoft.*`) off image file
names and anchor identifiers.

To check a scope yourself, write a throwaway `existence` rule with that
`scope:` and a broad token, and run it on a small `.qdoc` file.

---

## Key caveats

### Code block content is excluded

Text inside `\code`…`\endcode`, `\badcode`…`\endcode`, and
`\qml`…`\endqml` blocks reaches only the `raw` scope. Rules scoped to
`text`, `paragraph`, or `sentence` do not see it. `\badcode` ends with
`\endcode`, not `\endbadcode`. `\snippet` has no end counterpart.

### Removed commands can leave double spaces

A command removed from prose, such as `\note` after a sentence-ending period,
leaves two spaces in the text Vale sees. `Qt.Mechanics.Spacing` then reports
a double space that the file does not contain. Check the raw line.

---

## Generic Vale issues

For issues not specific to QDoc — config file resolution, `StylesPath`,
`vale sync`, exit codes, `ls-config` — see **skill-vale**
(`skills/skill-vale/SKILL.md`).

---

## Common "rule not firing" causes

1. **Missing grammar or format entry** — `.cpp`/`.h`/`.qml` without
   `Grammars` or a `[formats]` entry; look for `W101` in the output.
2. **Rule scoped too narrowly** — a rule scoped to `text.class.brief` will
   not fire on `paragraph` text outside the brief.
3. **Content inside a code block** — only `raw` sees it.
4. **Alt text under a `paragraph` rule** — image alt text is in `text` and
   `sentence`, not `paragraph`.
5. **`MinAlertLevel` too high** — check the rule's `level:` in its `.yml`
   file and compare against `MinAlertLevel` in `.vale-qdoc.ini`.

---

## Version History

- **v1.1** (2026-11-26): Standard Vale, verified scopes
  - QDoc parsing is in the standard Vale release; removed the fork framing
  - Routing table: `Grammars` requirement for `.cpp`/`.h`/`.qml`; `qml = qdoc`
  - Scopes table replaced with scopes verified on Vale 3.27.0
    (`text.comment.*` scopes are not produced)
  - Caveats: removed-command double spaces; duplicate alerts not observed
- **v1.0** (2026-03-30): Initial version
  - File routing table for `.qdoc`, `.qdocinc`, `.cpp`, `.qml`, `.h`, `.cxx`
  - Enabling C++ and QML linting via `[formats]`
  - Scopes produced by the QDoc parser for all QDoc commands
  - `meta.*` scopes for image filenames and anchor identifiers
  - Key caveats: code block exclusion, sentence-scope rules, duplicate alerts
  - Cross-reference to skill-vale for generic Vale issues
  - Common "rule not firing" causes
