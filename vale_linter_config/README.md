This directory includes Vale prose linter configs for linting Qt
documentation source files (.qdoc, .qdocinc, .qml, .cpp) and generated
HTML output. For more info about Vale, refer to https://vale.sh/.

These instructions are also available at the Qt Wiki:
https://wiki.qt.io/Setting_Up_Vale

## Introduction

The directory includes two config files, a set of rules, and a
vocabulary list:

- `.vale-qdoc.ini` — for linting QDoc source files (.qdoc, .qdocinc,
  .qml, .cpp). Requires Vale 3.18 or later.
- `.vale.ini` — for linting generated HTML output.

Follow these steps to get started:

1. Install Vale:

   Install Vale 3.18 or later from a package manager or from
   https://vale.sh/docs/vale-cli/installation/. Vale supports QDoc
   sources (.qdoc, .qdocinc, .qml, .cpp) natively since version 3.18.

2. Run `vale sync` from this directory to download the packages listed
   in the config. This downloads the Microsoft style guide rules. Run
   it once per config:

   ```
   vale --config=.vale-qdoc.ini sync
   vale --config=.vale.ini sync
   ```

   For other available packages, see https://vale.sh/hub/.

3. Run `vale ls-config` to verify Vale finds the config. You should see
   the config printed in JSON format.

4. Run Vale against your files:

   QDoc sources:
   ```
   vale --config=.vale-qdoc.ini <file.qdoc|directory>
   ```

   Generated HTML:
   ```
   vale --config=.vale.ini <file.html|directory>
   ```

   You should see a list of issues (categorized as error, warning, or
   suggestion) based on the checks configured in the respective config.

## Amend or add new rules

Vale rules are simple text files in YAML format. You can either enable
or disable individual rules in a style, which is a directory with
different YAML files for each rule. You could also add a new rule under
a custom style. See https://vale.sh/docs/topics/styles/ for more info.

The Qt-specific rules live under the `styles/Qt` style, in subdirectories
grouped by what they check, not by how mature they are. Vale
resolves a nested style directory into a dotted rule name (`styles/Qt/Language/FutureTense.yml`
becomes `Qt.Language.FutureTense`). Each subdirectory mixes enabled and
disabled/research rules, with the reason recorded in `.vale-qdoc.ini` and in
its own README:

- `styles/Qt/Language` covers wording: grammar, tense, tone, terminology, and
  word choice. See `styles/Qt/Language/README.md`.
- `styles/Qt/Structure` covers QDoc topic/document structure: whether a
  brief, title, anchor, table, image, version clause, or module section is
  present and correctly formed. See `styles/Qt/Structure/README.md`.
- `styles/Qt/Mechanics` covers generic text mechanics: line length, spacing,
  repetition, and spelling. See `styles/Qt/Mechanics/README.md`.
- `styles/QtSelectors` is a research style testing the `doc(...)`
  scope-selector syntax added in Vale 3.21.0. It's not wired into
  `.vale-qdoc.ini`, because the pinned Homebrew build predates it.

When adding a new Qt-specific rule, use whichever of these three
subdirectories matches what it checks. Only start a new one when a rule
truly doesn't fit any of them.

## Vocabularies or terms list

The directory also includes the Qt vocabulary, which is a subdirectory
in `styles/config/vocabularies/`, containing two files: `accept.txt`
and `reject.txt`. The vale config file in this directory ignores
terms/words in the accept list and warns about the reject list.

You can extend or update the vocabularies list either by updating the
existing ones, or creating a new vocabulary for your project or product
documentation. It is recommended to have a unified list of vocabularies
rather than several project-specific ones. See
https://vale.sh/docs/topics/vocab/ for more info.

## Pre-commit hook

The `vale-pre-commit` script is a pre-commit hook that lints only the
lines changed in a commit, so pre-existing issues in untouched parts of
a file do not block your work. It covers:

- `.qdoc`, `.qdocinc`, `.qml`: Vale lints the whole file.
- `.cpp`, `.h`, `.cc`, `.cxx`: Vale lints only the `/*!...*/`
  doc-comment blocks that contain changed lines. Vale never sees code,
  `//` comments, or other `/* */` comments.

The hook doesn't raise alerts of its own. It runs Vale on the files and
then drops the alerts that don't concern the commit, using
`git diff --cached` to find what changed.

For edits that replace one line with one line, filtering is
column-precise: a pre-existing warning at the start of a line is not
reported if only the end of that line was changed. When several adjacent
lines change together, or lines are added, every column of those lines
counts as changed.

`Qt.Mechanics.LineLength` is reported only for a changed line that was
within 80 columns before the edit, or is new. Editing a line that was
already too long doesn't report it again.

The hook blocks the commit on errors and warnings. It reports suggestions
but doesn't block on them.
You can bypass it with `git commit --no-verify`.

### Requirements

The hook requires Vale 3.18 or later. It resolves the binary and config
path in this order, using the first one that resolves:

1. `~/.vale-qdoc-agent.json` — `vale_qdoc_bin` / `vale_config_path`
   fields, if present.
2. The `VALE_QDOC_BIN` / `VALE_CONFIG_PATH` environment variables.
3. For the binary only, the `vale` found on PATH.

If neither the binary nor the config resolves, the hook exits with an
error rather than skipping silently.

When running the hook outside of qtqa (for example in qtbase or
qtdoc), set `VALE_CONFIG_PATH` to point to the config file in qtqa:

```
VALE_CONFIG_PATH=/path/to/qtqa/vale_linter_config/.vale-qdoc.ini git commit
```

Set this variable permanently in your shell profile to avoid passing
it on every commit. If you also need a non-PATH Vale binary, set
`VALE_QDOC_BIN` the same way.

### Installation

Navigate to the hooks directory of the repository you want to lint:

```
cd <repository checkout>/.git/hooks
```

In qtqa, where vale_linter_config is part of the same repository,
create a symlink:

```
ln -s ../../vale_linter_config/vale-pre-commit pre-commit
```

In other Qt repositories such as qtbase, where qtqa is a sibling
checkout, use the path to qtqa:

```
ln -s <path to qtqa>/vale_linter_config/vale-pre-commit pre-commit
```

If a pre-commit hook already exists (for example a clang-format hook),
do not replace it with a symlink. Instead, add the following line at
the top of the existing file, before any early exits:

```
# In qtqa:
"$(git rev-parse --show-toplevel)/vale_linter_config/vale-pre-commit" || exit 1

# In other repositories:
"<path to qtqa>/vale_linter_config/vale-pre-commit" || exit 1
```
