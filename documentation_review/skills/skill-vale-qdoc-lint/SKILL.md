---
name: skill-vale-qdoc-lint
description: >-
  Vale binary check and install, qtqa sparse-clone procedure, persisted
  config, pre-commit hook installation, lint commands, annotated diff and
  grouped report formats, known caveats
metadata:
  version: "1.1"
---

# skill-vale-qdoc-lint

Knowledge for the `vale-qdoc-linter` agent: checking and installing Vale,
running Vale on QDoc sources, and formatting the results.

---

## Persisted configuration

The agent saves answers to setup questions in `~/.vale-qdoc-agent.json` so
they are not asked again on subsequent runs.

### Config file location

`~/.vale-qdoc-agent.json`

### Fields

```json
{
  "vale_qdoc_bin": "/path/to/vale",
  "qtqa_path": "/path/to/qtqa",
  "vale_config_path": "/path/to/qtqa/vale_linter_config/.vale-qdoc.ini"
}
```

`vale_qdoc_bin` keeps its name for compatibility with the pre-commit hook,
which reads it. It holds the path to the standard Vale binary.

### Read at startup

At the start of every run, check whether `~/.vale-qdoc-agent.json` exists
and load any fields present. Use loaded values in place of asking the user.
Only ask for values that are missing from the file or that no longer resolve
(e.g. a saved binary path that no longer exists).

### Write after setup

After any setup step that produces a new value (binary installed, qtqa path
confirmed, config path resolved), update the corresponding field in
`~/.vale-qdoc-agent.json`. Ask approval before writing:

> "I will save the setup answers to `~/.vale-qdoc-agent.json` so you won't
> be asked again. May I write the file?"

### Stale value handling

Before using a saved path, verify it still exists:
- `vale_qdoc_bin`: check the file is executable
- `qtqa_path`: check `<qtqa_path>/vale_linter_config/.vale-qdoc.ini` exists
- `vale_config_path`: check the file exists

If a saved value is stale, inform the user and re-run the relevant setup step.

---

## Vale binary

Requires the standard Vale release, version 3.23.0 or later. No special build
is needed.

### Detection

```sh
VALE_BIN="${VALE_QDOC_BIN:-$(command -v vale 2>/dev/null)}"
VALE_VER=$($VALE_BIN --version | sed -E 's/[^0-9]*([0-9]+\.[0-9]+\.[0-9]+).*/\1/')
printf '3.23.0\n%s\n' "$VALE_VER" | sort -V | head -n 1   # must print 3.23.0
```

If the command prints anything other than `3.23.0`, the binary is older than
3.23.0. Offer to upgrade it (see Install). Then run the probe.

### Probe: confirm the binary and config lint QDoc

```sh
PROBE_DIR=$(mktemp -d)
printf '/*!\n    \\page t.html\n    \\title T\n\n    \\brief Returns the value\n*/\n' \
    > "$PROBE_DIR/probe.qdoc"
$VALE_BIN --config="$VALE_CONFIG_PATH" --output=line "$PROBE_DIR/probe.qdoc"
```

The output must include `Qt.Structure.QDocBrief`. If the version check passed
but the probe does not report it, the config is wrong. Stop and fix that
before linting.

### Install (if missing or older than 3.23.0)

Install the standard release from a package manager. Ask approval first.

| Platform | Command |
|----------|---------|
| macOS    | `brew install vale` (or `brew upgrade vale`) |
| Windows  | `choco install vale`, or the release archive from https://github.com/vale-cli/vale/releases |
| Linux    | Release archive from https://github.com/vale-cli/vale/releases |

Other options: https://vale.sh/docs/vale-cli/installation/. Re-run the
version check and the probe after installing.

### `.cpp`, `.h`, and `.qml` files

On Vale 3.27.0 and later, `vale sync` downloads the tree-sitter grammars
that the config lists. On 3.23.0 to 3.26.x, skip the `Grammars` entry; only
the `[formats]` entries apply. Without a grammar, Vale prints this warning
and QDoc scopes are missing:

```
W101 grammar "cpp" is not installed; add 'Grammars = cpp' to .vale.ini and run 'vale sync'
```

Full QDoc linting of these files needs both entries in `.vale-qdoc.ini`:

```ini
Grammars = cpp, javascript

[formats]
cpp = qdoc
cxx = qdoc
h = qdoc
qml = qdoc
```

Then run `vale sync`.

If the config lacks these entries, tell the user that `.cpp`/`.h`/`.qml`
results are incomplete. Do not edit the shared qtqa config without approval.

---

## qtqa and vale_linter_config

The Vale config, styles, vocabulary, and pre-commit hook all live under
`qtqa/vale_linter_config/`.

### Locating an existing clone

Ask the user first. If they provide a path:
```sh
cd <provided-path>
git fetch origin dev && git checkout dev
```

Set `VALE_CONFIG_PATH=<provided-path>/vale_linter_config/.vale-qdoc.ini`.

### Shallow sparse clone (if not already available)

```sh
git clone --depth=1 --filter=blob:none --sparse --branch dev \
    https://code.qt.io/qt/qtqa.git <directory>
cd <directory>
git sparse-checkout set vale_linter_config
```

### Style packages and grammars (vale sync)

Required before first use, and again after `Packages` or `Grammars` change
in the config. Check whether `styles/Microsoft/` exists; if not:
```sh
cd <vale_linter_config-path>
$VALE_QDOC_BIN --config=.vale-qdoc.ini sync
```

---

## Environment variables

```sh
export VALE_QDOC_BIN=/path/to/vale              # the standard Vale binary
export VALE_CONFIG_PATH=/path/to/qtqa/vale_linter_config/.vale-qdoc.ini
```

**Silent-skip pitfall**: if `VALE_QDOC_BIN` is unset and `vale` is not on
PATH, or if `VALE_CONFIG_PATH` is missing, the hook exits 0 and lints nothing.
Always verify after setup.

**python3 required**: the pre-commit hook embeds a Python3 script.
`python3` must be on PATH.

---

## Pre-commit hook installation

The hook (`vale_linter_config/vale-pre-commit`) lints only changed lines of
staged files — column-precise for single-line edits.

**Ask the user before installing the hook.** Never install it as part of
another command, such as `setup` or `lint`. Install it only when the user
explicitly agrees. Name the target repository and say whether an existing
`pre-commit` hook will be changed. A hook runs on every commit in that
repository and can block commits.

### Check first
```sh
[ -e <repo>/.git/hooks/pre-commit ] && echo "exists" || echo "missing"
```

### Symlink as `pre-commit-vale`
```sh
ln -sf <qtqa>/vale_linter_config/vale-pre-commit <repo>/.git/hooks/pre-commit-vale
```

### No existing `pre-commit` — create one

Create `<repo>/.git/hooks/pre-commit` containing:
```sh
#!/bin/sh
"<qtqa>/vale_linter_config/vale-pre-commit" || exit 1
```
Then make it executable: `chmod +x <repo>/.git/hooks/pre-commit`.

### Existing hook (e.g. clang-format) — prepend

Add at the **very top**, before any early exits:
```sh
"<qtqa>/vale_linter_config/vale-pre-commit" || exit 1
```

---

## Running Vale

### Lint staged changes (via pre-commit hook)

Filters alerts to changed lines only, column-precise:
```sh
VALE_QDOC_BIN=... VALE_CONFIG_PATH=... \
  <qtqa>/vale_linter_config/vale-pre-commit
```

### Lint all files in a directory tree

```sh
$VALE_QDOC_BIN --config=$VALE_CONFIG_PATH --output=line <directory>
```

### Lint specific files

```sh
$VALE_QDOC_BIN --config=$VALE_CONFIG_PATH --output=line <file1> <file2> ...
```

### Output format (`--output=line`)

```
/abs/path/file.qdoc:16:35:Qt.Structure.QDocBrief:Brief descriptions should end with a period.
```

Fields: `filepath:line:col:check:message`. **Severity is absent.**

To look up severity: read `level:` from the rule's YAML file. For
`Qt.<Group>.<Rule>`, that is `styles/Qt/<Group>/<Rule>.yml` (e.g.
`styles/Qt/Structure/QDocBrief.yml` → `level: warning`). For other styles,
`styles/<Style>/<Rule>.yml`.

---

## Report formats

### Annotated diff (for staged changes)

Print `git diff --cached -U3` per affected file, inserting a `^^^` warning
line immediately below each `+` line that triggered an alert:

```
diff --git a/doc/src/myfile.qdoc b/doc/src/myfile.qdoc
@@ -15,4 +15,4 @@
 /*!
-    \brief Old brief description
+    \brief New brief without period
^^^ warning  Qt.Structure.QDocBrief: Brief descriptions should end with a period.
     \since 6.8
```

### Grouped listing (for full-file or directory lint)

```
doc/src/myfile.qdoc
  16:35   warning   Qt.Structure.QDocBrief  Brief descriptions should end with a period.
  23:1    warning   Microsoft.Passive       In general, use active voice.

1 file, 2 issues.
```

### Deduplication

Deduplicate alerts by `(file, line, col, check)` before formatting.

---

## Known caveats

- **`Microsoft.OxfordComma`** is `level: suggestion`. Only shown when
  `MinAlertLevel = suggestion` in `.vale-qdoc.ini`.
- **Parser artifact**: a QDoc command removed from the prose (e.g. `\note`)
  can leave two spaces in Vale's view of the text. `Qt.Mechanics.Spacing`
  then reports a double space that is not in the file. Check the raw line
  before fixing.

---

## Version History

- **v1.1** (2026-11-26): Standard Vale replaces the patched build
  - Verified with Vale 3.27.0: QDoc parsing is in the standard release
  - Minimum Vale 3.23.0, from the release notes; version check in Detection
  - Removed the patched-build download procedure and asset table
  - QDoc probe (`Qt.Structure.QDocBrief`) kept as the config check
  - Install via package manager; `Grammars` and `[formats]` entries for `.cpp`/`.h`/`.qml`
  - Rule names and severity lookup path updated to `Qt.<Group>.<Rule>`
  - Caveats: OxfordComma test failure, `\note` spacing artifact
- **v1.0** (2026-03-30): Initial version
  - Persisted config (`~/.vale-qdoc-agent.json`): fields, read/write/stale handling
  - Patched Vale binary: detection, download procedure, asset table by platform
  - qtqa and `vale_linter_config`: locating existing clone, shallow sparse clone,
    `vale sync` for Microsoft style package
  - Environment variables (`VALE_QDOC_BIN`, `VALE_CONFIG_PATH`) and silent-skip pitfall
  - Pre-commit hook installation: symlink, new hook, prepend to existing hook
  - Running Vale: staged changes, directory tree, specific files
  - `--output=line` format and severity lookup
  - Report formats: annotated diff and grouped listing
  - Deduplication by `(file, line, col, check)` and reason
  - Known caveats: `Microsoft.OxfordComma` level, `.cpp`/`.h` linting, severity absence
