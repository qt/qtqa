# Module TOC Standard

**Template:** `../templates/module-toc.qdoc`

**Page:** `<module>-toc.html`.

**Purpose:** The TOC page defines the one canonical topic tree of a module.
The tree follows the reader's journey (evaluate, set up, learn, do,
understand, optimize, port, fix, study code, look up), so that every
audience finds its section by position: new users at the top, porting
developers at releases and migration, experienced developers at the API
reference at the bottom.

**Audience:** All readers. New users are the only audience that reads a
TOC from top to bottom. Everyone else navigates by position, search, and
links, so the top of the tree belongs to newcomers and the bottom to the
reference.

**Slot order and rationale:**

| Position | Slot | Why here |
|----------|------|----------|
| 1 | {Module} Overview | The evaluator's entry point and the module's front door. Every other section is one link away. |
| 2 | Getting Started | New users give up fastest, and how quickly they reach a first success decides whether they stay. Development environment setup is a prerequisite the guide links to; those pages live in qtdoc, not in a module tree. |
| 3 | Tutorials | Learning comes before working. A newcomer arrives without a project, and tutorials give them one. |
| 4 | How-Tos | Developers arrive with a task more often than with a question about theory. Task content is the highest-priority gap. |
| 5 | Concepts | Readers reach them in the middle of a task through links from how-tos, so they need no earlier position to be found. |
| 6 | Tooling | Command-line tools are looked up by developers who already build and ship. They follow the concepts they depend on and are reached by search. |
| 7 | CMake Commands | Build integration is reference material: developers look a command up by name while wiring the build. It sits directly after the tools, as the module's build-side reference. |
| 8 | Best Practices | Prescriptions can only be applied with a mental model. They are for readers who have already learned and done. |
| 9 | Platform Notes and Known Limitations | They qualify the sections before them and become relevant once readers know what they are doing and where. The Known limitations page, when the module has one, comes first in the slot: it covers the whole module, and the platform notes after it each narrow to one platform. Evaluators reach it earlier, from the "Limitations" section of the module overview, so the TOC position does not have to serve them. Known limitations are not in slot 11: a limitation is a property of the release that a reader checks before designing, while a known issue is a defect that a reader looks up when something is wrong. |
| 10 | Releases and Migration | Reached by returning users after a version change, through search or release notes. They need the same place in every module, not prominence. |
| 11 | Troubleshooting and Known Issues | Consulted when something is wrong. Readers expect them late in the list and usually arrive through search. |
| 12 | Examples (branch generated from the qdocconf subprojects) | Readers come to study and adapt code, and examples cut across all content types. By convention the qdocconf lists this subproject directly before the reference subprojects; the order of `qhp.<Module>.subprojects` is the order of the branches (see `skill-toc-tree/references/qhp-subprojects.md`). |
| 13 | API Reference, C++ Classes and QML Types (branches generated from the qdocconf subprojects) | The established convention in developer documentation. Its readers navigate by search and links rather than from the top, so the bottom position costs them nothing and leaves the top to the newcomers. |

**Structure rules:**

- Some modules have no TOC page. Every page of a module must still be
  reachable in the navigation. A module with more than two pages
  besides the landing page, the examples, and the API reference pages
  must have a TOC page.
- The TOC page is a service file. It defines the "manual" branch of the
  module tree (through the qhp `subprojects.manual` entry and
  `navigation.toctitles` in the qdocconf). Although it renders as a normal
  HTML page, documentation content must never link to "{Module} module
  topics".
- The TOC page lists only manually written topics. The selector-based qhp
  subprojects (selectors `example`, `class`, and `qmlclass`) generate the
  Examples, C++ Classes, and QML Types branches. The order of the
  subprojects in the qdocconf, not entries on the TOC page, fills the
  Examples and API reference slots (positions 12 and 13).
- One canonical tree per module. Do not invent new top-level categories.
  Content that does not fit usually belongs in another module or another
  content type.
- Section names are fixed vocabulary. Consistent names let readers carry
  their mental model from one module to the next, and let AI agents
  classify and audit pages reliably.
- The tree has no empty nodes, and branches are fixed by the template:
  How-Tos (the group page with its how-tos nested), {Module} Tooling
  (with its tools nested), and a multi-part tutorial (with its parts
  nested). Pages of every other type — concept articles, best
  practices, known limitations, platform notes, migration guides,
  troubleshooting — are
  listed flat at their slot position, however many there are. The
  landing page, Reference, and Examples are the minimum for any released
  module.
- Keep the tree about three levels deep with about seven entries per
  level. Deviate only where the content requires it; reference-heavy trees
  such as Qt Qml are legitimately deeper.
- Large modules with distinct realms (as Qt Graphs has 2D and 3D) repeat
  the structure per realm instead of mixing the realms in shared
  categories.
- A minimal module uses a flat tree: overview, getting started, how-tos,
  examples, C++ classes, QML types.
  Only the first three are entries on the TOC page; the last three come
  from the qdocconf subprojects.

**Slot-to-template map:**

| Slot | Source |
|------|--------|
| {Module} Overview | templates/module-overview.qdoc |
| Getting Started | templates/getting-started.qdoc |
| (Development Requirements) | templates/environment-setup.qdoc — a qtdoc page linked from the getting-started guide, not an entry on a module TOC page |
| Tutorials | templates/tutorial.qdoc |
| How-Tos | templates/how-to.qdoc |
| Concepts | templates/conceptual-article.qdoc |
| Tooling | templates/cli-tool-reference.qdoc, nested under a linked "{Module} Tooling" landing page |
| CMake Commands | templates/cmake-command-reference.qdoc, under the module's `CMake Commands in Qt6 {Module}` group page |
| Best Practices | templates/best-practices.qdoc |
| Platform Notes and Known Limitations | templates/known-limitations.qdoc for the Known limitations page (first in the slot, only when the module has limitations); platform notes have no template and are recognized by content (`content-type-signals.md`) |
| Releases and Migration | templates/migration-guide.qdoc (module replacement); "Changes to {Module}" and "Porting to Qt {N}" pages per `skill-qdoc/references/stub-patterns.md` |
| Troubleshooting and Known Issues | no template; recognized by content (`content-type-signals.md`) |
| Examples | branch generated from the `example` subproject; example pages use templates/example-documentation.qdoc |
| C++ Classes and QML Types | generated from the `class` and `qmlclass` subprojects |

**Minimal module:**

```
{Module} Overview
Get Started with {Module}
How-Tos
Examples         (generated by the example subproject)
C++ Classes      (generated by the class subproject)
QML Types        (generated by the qmlclass subproject)
```

Only the first three are entries on the TOC page.

## Audit Procedure (doc-structure-auditor)

Run after skill-toc-tree Procedure C (orphan audit), which establishes
which pages are on the TOC page at all. If the module has no TOC page,
report a missing TOC page only when the module has more than two pages
besides the landing page, the examples, and the API reference pages,
and skip the steps below.

1. Read `<module>-toc.qdoc`. For each top-level `\li`, classify the
   linked page by the rules in `../SKILL.md` ("Classifying a page") and
   assign it a slot (1-11). A Known limitations page is slot 9. Platform
   notes (9) and Troubleshooting (11) have no name or group pattern
   and are recognized by content (`content-type-signals.md`).
   "Changes to {Module}" and "Porting to Qt {N}" pages are neighboring
   types: assign slot 10, apply no definition of done. An entry that matches no type is *unclassified*:
   report it as such and carry it without a slot.
2. **Order** — the slot numbers of classified entries must be
   non-decreasing down the list; unclassified entries are skipped.
   Report each inversion once: "`<title>` (slot N) listed after
   `<title>` (slot M)".
3. **Vocabulary** — a branch entry that groups pages of one type must
   use the fixed slot name (`Get Started with {Module}`, `How-Tos`,
   `{Module} Tooling`, `Best Practices for …`, `Changes to {Module}`,
   `CMake Commands in Qt6 {Module}`). Report other names as
   "non-standard section name".
4. **Branches** — the tree has no empty nodes, and branches are fixed by
   the template: How-Tos (the group page), {Module} Tooling, and a
   multi-part tutorial. Report a template branch with no nested pages
   ("branch without pages") and a branch the template does not have
   ("unexpected branch — list the topics flat at the slot position").
   Pages of every other type are listed flat, however many.
5. **Coverage** — list the slots the module fills and the slots it lacks.
   Slot 1 is filled by the landing page (`navigation.landingpage`), which
   skill-toc-tree Procedure C exempts from the TOC page — never report it
   missing; an explicit overview entry is optional. Slots 12 and 13 come
   from the qdocconf subprojects, not from TOC entries.
   Missing Getting Started or How-Tos is a gap worth reporting; missing
   Tutorials, Concepts, Tooling, Best Practices, Known Limitations,
   Platform Notes, Migration, or Troubleshooting is informational. A
   Known limitations page listed after a platform notes page in slot 9
   is reported as an order finding.
6. **Depth and breadth** — note (do not fail) lists deeper than three
   levels or a level with more than about ten entries.

All findings from this procedure are **advisory** (finding type
`STRATEGY-GAP`). They describe conformance with the content strategy,
not QDoc errors, and module owners decide whether to act on them.

## Definition of Done (Module TOC Page)

- [ ] Title is "{Qt Module Name} Module Topics" and matches
      `navigation.toctitles` and `subprojects.manual.indexTitle`
- [ ] Every manually written page of the module is listed once (the
      landing page may be omitted; it is the tree root)
- [ ] Entries follow the slot order; no branch without pages
- [ ] Branch names use the fixed vocabulary
- [ ] Every entry is an `\l` link (plain text is not rendered)
- [ ] No documentation content links to this page

## Owned Elsewhere

| Topic | Owner |
|---|---|
| How the TOC page drives the tree (`navigation.toctitles`, qhp `subprojects.manual`) | `skill-toc-tree/references/toc-page.md` |
| Branch order of generated subprojects, single-topic pattern | `skill-toc-tree/references/qhp-subprojects.md` |
| Adding a page to the TOC page (Procedure A), orphan audit (Procedure C) | `skill-toc-tree/SKILL.md` |
| `\group`, `\ingroup`, `\generatelist` syntax | `skill-qdoc/references/group-and-organization.md` |
