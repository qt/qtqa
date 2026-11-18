# Content Type Signals Reference

Content-based recognition of a page's type. This is the **fallback** in
`../SKILL.md` "Classifying a page": it applies only when neither the
`\page` name nor the `\ingroup` value matched a type. Pages written
without the templates (most existing Qt pages) reach the classifier
here, so the signals describe what a page of each type *contains*, not
what it is called.

## How to Match

1. Check the hard markers first; each is decisive on its own.
2. Otherwise count positive signals per type. A type matches with at
   least two positive signals and no negative signal.
3. If two types match, prefer the one with more positive signals; if
   tied, the page is *unclassified*.
4. A page classified here has a non-conforming name or group. Report
   the type **and** an advisory finding: "non-conforming: expected
   `{pattern}` / `\ingroup {group}` for a {type}".

## Hard Markers

| Marker | Type |
|---|---|
| `\example` | Example documentation |
| `\summary` together with `\cmakecommandsince` | CMake command reference (slot 7) |
| `\title … Module Topics` over a single nested `\list` of `\l` links | Module TOC |
| `\group {name}` | the type whose group `{name}` is: `{module}-how-tos` → How-to guide, `{module}-examples` → Example documentation, `cmake-commands-{module}` → CMake command reference, `best-practices` → Best practices. A group page is a hand-written page with a generated topic list at the end |

## Fingerprints

| Content type (slot) | Positive signals | Negative signals |
|---|---|---|
| Module overview (1) | `\title` is the module name; opening prose names a problem the module solves; `\include {module-use.qdocinc}` or a "Using the Module" section; links to `… C++ Classes`, `… QML Types`, `… Examples`; a licensing section | numbered task steps |
| Getting started guide (2) | title "Get started" / "Getting started"; `\brief` names a first working result; "What You Need" or "Prerequisites" followed by `\section1 Step N:`; a "What's Next" section; a time estimate | instructions that branch by operating system or build system; explanations of why |
| Development environment setup (qtdoc; not a module slot) | title "… Development Requirements" / "Requirements for …" / "Setting up …"; per-OS subsections; install commands or SDK/toolchain versions in a table; environment variables with example values; a "Testing the Setup" section | builds or runs an application |
| Tutorial (3) | "After completing this tutorial, you will be able to"; "Before You Begin" or "Background"; `\section1 Step N:` where each step builds on the last; "Summary" and "Next steps"; explains why as well as how | — |
| How-to guide (4) | title "How to …"; "Before You Begin"; `\list 1` of imperative steps with code; a "Common Errors" table with Symptom / Cause / Fix | sections that explain a concept; more than one task |
| Conceptual article (5) | opens with a definition; "How {Concept} Works"; "Design Rationale" or "trade-offs"; a comparison with adjacent concepts; "Further reading" | numbered task steps; complete buildable project |
| Tooling: CLI tool reference (6) | "Usage" with an invocation line; "Options" documented with defaults; "Errors", "Exit codes", or "diagnostics"; `\c toolname` as the subject | — |
| Best practices (8) | title "Best practices …" or "… performance"; sections headed by an imperative recommendation; paired "Do this:" / "Avoid this:" code; a checklist | a single task's steps |
| Known limitations (9) | title "… Known Limitations" or "Limitations of …"; sections, or a list of one-sentence items, that each name one thing the module does not support or a limit with a number; "workaround" or "alternative" per section; applies to a stated release | symptom → cause → fix structure tied to bug reports (that is known issues); content scoped to one OS or backend (that is platform notes) |
| Platform notes (9, no template) | title "{Module} on {Platform}"; `\brief` "Platform notes for …"; sections "Limitations", "… backend", "Notes on …"; content scoped to one OS or backend | toolchain or SDK installation steps (that is environment setup) |
| Migration guide (10) | title "… Migration from …" or "Migrating …"; paired before/after code; "Features Missing in …"; import and build changes first | a per-release list of changes (that is "Changes to {Module}") |
| Troubleshooting and known issues (11, no template) | title "Troubleshooting …" or "Known Issues"; symptom → cause → fix or workaround structure; entries tied to versions or platforms | — |

The Example documentation and Module TOC types are recognized by hard
markers only. "Changes to {Module}" and "Porting to Qt {N}" pages are
neighboring types owned by `skill-qdoc/references/stub-patterns.md`; a
page that reads as one of them is reported as a neighboring type (slot 10
in a TOC audit), with no definition of done.
