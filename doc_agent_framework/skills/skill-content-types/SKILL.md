---
name: skill-content-types
description: Content types of the Content Strategy, with QDoc template, definition of done, and TOC slot. Load to scaffold a hand-written page or check a new one.
metadata:
  version: "1.0.0"
  status: provisional
  loading: "Pattern 3 (GATE): SKILL.md at the decision point, then one type entry and one template"
  ported-from: "documentation_review/skills/skill-content-types 1.5.1"
  verified: "2026-11-18"
  fitness: "2026-11-18; framework-fitness layers 1-4, 6, 7 (5, 8, 9 need an agent run); security-hygiene PASS"
---

# Content Types

This skill answers *what a page is* in the Qt Framework Docs Content
Strategy: which content type it belongs to, what it must contain, what it
must not contain, what it is called, and where it sits in the module's
topic tree. Use it to write a page (Pipeline B) and to check a new page
against the strategy (Pipeline A, advisory).

The framework monitors the content strategy but does not depend on it
(`../../README.md`, "Scope"). Findings from this skill are advisory and
never replace a C-, R-, or G-rule finding.

## Relation to C-Rules

[`skill-c-rules`](../skill-c-rules/SKILL.md) also calls its types
"content types". The two classifications answer different questions:

- A **C-rule** (C1-C12, C16) says which R- and G-rules apply. It is
  detected from the topic command, the `\page` name, or the path, and
  covers every topic.
- A **content type** (1-13 below) says what a hand-written page must
  contain and where it goes in the tree. It covers only hand-written
  `\page` and `\group` topics.

Detect the C-rule first, then the content type. Each content type has
an intended C-rule. Detection uses name heuristics and does not always
agree:

| Content type | Intended C-rule | Detected today |
|---|---|---|
| 1 Module overview | C3 | C3 |
| 2 Getting started guide, 4 Tutorial | C5 | C5 (a name that also contains a platform, such as `android-getting-started`, also matches C7) |
| 3 Development environment setup | C7 | C7 for the platforms that C7 lists; C6 otherwise (`qnx-target-requirements`) |
| 5 How-to guide, 6 Conceptual article, 7 Best practices, 12 Module TOC, 13 Known limitations | C6 | C6, unless the name contains a C5, C7, or C8 keyword |
| 8 CMake command reference | C6 | C6; C7 when the name contains `deploy`, `android`, `ios`, or `embedded` |
| 9 CLI tool reference | C12 | C12 for `qtqml-tooling-*` and pages under a tools directory; C6 otherwise |
| 10 Migration guide | C8 | C6: `migration` is not a C8 keyword |
| 11 Example documentation | C4 | C4 for `\example`; a `\group {module}-examples` page matches no C-rule (C4 detects `*_examples`) |

The group pages of types 5, 7, 8, and 9 match no C-rule. The detected
C-rule always decides which R- and G-rules and which register run; this
skill never changes it. When the detected C-rule differs from the
intended one, report it as an advisory `Strategy:` line ("detected as
C6, intended C8"). Closing these gaps belongs in skill-c-rules, with
corpus counts.

## When to Load

| Pipeline | Stage | Moment | Read |
|---|---|---|---|
| B | Scaffold | Request for a hand-written page of a type below | this file, then `references/template-usage.md` and the type entry in `references/content-types.md` |
| A | Review | Diff adds a hand-written `\page` or `\group`, or rewrites more than half of one | this file, then the type's entry in `references/content-types.md` |
| A | Module audit | TOC page coverage check | `references/module-toc-standard.md` |

The stage agents (doc-shaper, qt-doc-reviewer, doc-structure-auditor)
are listed in `../../agents/README.md` and are not ported yet. Until
they are, the orchestrator loads this skill when it verifies a content-type
scaffold or a review that adds a page.

## Type Table

| # | Type | Template | Page file name | `\ingroup` | Title pattern |
|---|---|---|---|---|---|
| 1 | Module overview | `templates/module-overview.qdoc` | `{module}-index.html` | — | `{Qt Module Name}` |
| 2 | Getting started guide | `templates/getting-started.qdoc` | `{module}-getting-started.html` | — | `Get Started with {Qt Module Name}` |
| 3 | Development environment setup | `templates/environment-setup.qdoc` | `{platform}-requirements.html` | — | `{Platform} Development Requirements` (a qtdoc page, linked from getting-started guides; not a module TOC entry) |
| 4 | Tutorial | `templates/tutorial.qdoc` | `{module}-tutorial-{name}.html` (parts: `-{part}`) | — | names what the reader builds |
| 5 | How-to guide | `templates/how-to.qdoc` | `{module}-how-to-{task}.html` | `{module}-how-tos` (one `\group` page per module) | `How to {Do the Task}` |
| 6 | Conceptual article | `templates/conceptual-article.qdoc` | `{module}-{topic}.html` | optional: `explanations-{area}` | names the concept; never "{Topic} Overview" |
| 7 | Best practices and performance guide | `templates/best-practices.qdoc` | `{module}-best-practices-{topic}.html` | `best-practices` | `Best Practices for {Topic}` |
| 8 | CMake command reference | `templates/cmake-command-reference.qdoc` | `qt-{command-name}.html` | `cmake-commands-{module}` | `qt_{command_name}` (uses `\summary`, not `\brief`) |
| 9 | CLI tool reference | `templates/cli-tool-reference.qdoc` | `{module}-tooling-{toolname}.html` | `{module}-tooling` | `{toolname}` |
| 10 | Migration guide | `templates/migration-guide.qdoc` | `{newmodule}-migration-guide.html` | — | `{New Module} Migration from {Old Module}` |
| 11 | Example documentation | `templates/example-documentation.qdoc` (skeleton; content rules R20-R23) | generated: `{project}-{name}-example.html` | `{module}-examples` | names the example, without the word "Example" |
| 12 | Module TOC | `templates/module-toc.qdoc` | `{module}-toc.html` | — | `{Qt Module Name} Module Topics` |
| 13 | Known limitations | `templates/known-limitations.qdoc` | `{module}-known-limitations.html` | — | `{Qt Module Name} Known Limitations` (only for a module that has limitations; first in TOC slot 9) |

Two kinds of TOC entry have no content type and no template — platform
notes (slot 9, which they share with the Known limitations page) and
troubleshooting (slot 11); they are recognized by content only
(`references/content-type-signals.md`).

Neighboring kinds of page that are **not** content types of this skill and
keep their rows in `skill-qdoc/references/stub-patterns.md`: topic
overview (`topics-{name}.html`, cross-module overviews in qtdoc),
"Changes to {Module}" (`{module}-changes-qt{N}.html`), "Porting to Qt
{N}" (`porting-to-qt{N}[-{topic}].html`), license, external page. In a
TOC audit, "Changes to" and "Porting to" pages are placed in slot 10
(Releases and Migration) as neighboring types; no definition of done
applies to them.

A `\group` page is a hand-written page that **generates its own list of
member topics**: every page carrying a matching `\ingroup` appears on it
without being named. Do **not** add `\annotatedlist` for the group's own
name — QDoc then draws the list twice, as two adjacent annotated tables.
A `\page` generates nothing, and is where `\annotatedlist {other-group}`
or `\generatelist` belongs, for a page that has to surface a collection
that is not its own.

A group page belongs to the type whose pages it collects:
`{module}-how-tos` is part of the how-to guide type,
`{module}-examples` of example documentation,
`cmake-commands-{module}` of the CMake command reference,
`{module}-tooling` of the CLI tool reference (its group page is the
"{Module} Tooling" page that the TOC nests the tools under),
`best-practices` of best practices. Its checks: the group name and title
match the type table, and the page carries **no** list command for its
own group.

The `explanations-{area}` groups are the sections of qtdoc's Explanations
page (`qtdoc/doc/src/overviews.qdoc`, one `\generatelist` per area):
`basics`, `programminglanguages`, `ui`, `graphicsandmultimedia`,
`dataprocessingandio`, `networkingandconnectivity`, `webtechnologies`,
`platforms`, `tools`, `accessibility`, `positioning`. Use one of these so
the article appears there. A module may keep its own area (qtnetworkauth
uses `explanations-networkauth`), but such pages do not appear on the
qtdoc Explanations page; add a new area only with the module owner's
agreement.

## Classifying a Page

Apply the first rule that matches:

1. **File name** — the `\page` name matches a pattern in the type
   table. The most specific pattern wins: try the patterns with a
   fixed infix first (`-index`, `-toc`, `-getting-started`,
   `-requirements`, `-tutorial-`, `-how-to-`, `-best-practices-`,
   `-tooling-`, `-migration-guide`, `-known-limitations`,
   `qt-{command-name}`). The conceptual-article pattern
   `{module}-{topic}.html` has no infix and never classifies a page by
   name. A page whose name has none of the infixes goes on to rules 2
   and 3; a conceptual article is recognized there by its content.
2. **Group** — the `\ingroup` value matches a type's group, or the page
   is a `\group` whose name matches a type's group. The exception is
   `explanations-{area}`: it is optional and does not classify a page.
3. **Content** — neither name nor group matched (most pages written
   without the templates). Apply the content-type fingerprints in
   `references/content-type-signals.md`: hard markers first (`\example`,
   `\summary`, a "Module Topics" list), then at least two positive
   signals and no negative signal. This is also the only way to
   recognize Platform notes and Troubleshooting pages, which have no
   template. A page classified by content alone has a non-conforming
   name or group; report the type and an advisory "non-conforming"
   finding naming the expected pattern. Numbered steps are `\list 1`
   in a how-to and `\section1 Step N:` in a getting-started guide or
   tutorial.

A page that matches no rule is reported as *unclassified*. Do not force
it into a type; unclassified is a valid finding.

**Conformance of a classified page.** A page needs no group. If it has
an `\ingroup`, the group page must exist — in the module, in qtdoc, or
added by the same patch; report a missing group page as an advisory
finding. A page classified by content alone also gets the
"non-conforming name/group" note from rule 3.

## Applying a Definition of Done

Each type entry in `references/content-types.md` ends with a definition
of done. Use it as follows:

- **Scope** — only for pages the patch *creates*, or rewrites (more than
  half of the body lines changed). Never apply a checklist to a page
  the patch merely edits.
- **Severity** — findings are **advisory**. Report them under a heading
  `Strategy: {type}` after the review's doc-diff records, one line per
  unmet item. They are not records: a record cites a C-, R-, or G-rule
  (`tools/doc-diff/README.md`), and a definition-of-done item is none
  of these. When an item also breaks a rule (for example, a missing
  `\brief` is R14), report the rule as a record and do not repeat it
  under `Strategy:`. The findings state conformance with the content
  strategy; the module owner decides.
- **Precision** — apply only the classified type's checklist. A how-to
  is not checked against the tutorial list.
- **Boundaries** — the type entry's "Boundaries" paragraph is also
  checkable: a how-to that explains concepts, or a conceptual article
  with numbered task steps, is a finding.

## Creating a Page from a Template

`references/template-usage.md` is the procedure: classify, read the type
entry, read one sibling, copy the template, replace its BSD-3 header
with the documentation header, fill `{placeholder}`s (or
`{TODO: hint}`), delete instruction comments, propose the TOC entry in
the type's slot, run the line-wrap check.

## Module Topic Tree

`references/module-toc-standard.md` defines the thirteen slots of a module
TOC page (and when a module needs one), the fixed slot names, the structure
rules (one tree per module, no empty slots, about three levels deep),
the minimal module, and the auditor procedure. Slots 12 and 13
(Examples, API reference) are generated from the qdocconf subprojects
and are not entries on the TOC page.

## Owned Elsewhere — Do Not Duplicate

| Topic | Owner |
|---|---|
| Which R- and G-rules apply to a page; register | [`skill-c-rules`](../skill-c-rules/SKILL.md) |
| Briefs, R58, R59, R61, R62 landing page checks, R20-R23 example rules, R40 80 columns | [`skill-r-rules`](../skill-r-rules/SKILL.md) |
| Judgment rules, for example G7 (pronouns) | [`skill-g-rules`](../skill-g-rules/SKILL.md) |
| Format of a finding or a scaffold | [`skill-doc-diff`](../skill-doc-diff/SKILL.md) |
| `\page`, `\example`, `\externalpage` syntax; stub assembly; copyright header; CMake page mechanics | skill-qdoc (Phase 1, port pending) |
| How the TOC page drives the tree; adding a page; orphan audit | skill-toc-tree (Phase 1, not ported) |
| Output file name canonicalization | skill-qdoc-output (Phase 1, not ported) |

The references and templates cite these Phase 1 skills by name, and two
Phase 1 rules that have no R- or G-rule here yet: R65 (state the goal
before the instruction) and R37c (describe each named item in one place
only). Treat those two as definition-of-done items, not as citable
rules, until they are codified.

## Reference Materials

| File | Content |
|---|---|
| `references/content-types.md` | Per-type purpose, audience, contents, boundaries, file name, definition of done |
| `references/module-toc-standard.md` | Slot order and rationale, structure rules, minimal module, audit procedure |
| `references/template-usage.md` | How to copy and fill a template; what may be removed |
| `references/content-type-signals.md` | Content fingerprints per type, used when name and group match nothing |
| `templates/*.qdoc` | Thirteen QDoc templates with `{placeholder}` markers and a leading instruction comment |

## External References

- Qt Framework Docs Content Strategy, content type catalog v0.3
  (2026-09-04): the source of the types and of the module TOC standard
- Diátaxis framework: https://diataxis.fr
- The Good Docs Project templates: https://gitlab.com/tgdp/templates
- Qt Writing Guidelines: https://wiki.qt.io/Qt_Writing_Guidelines
- QUIP 25, Documentation Writing Style: https://contribute.qt-project.org/quips/25
