# Step 3 — Rules text: pylint is not a local gate

## LLM prompt

> Read `pr_info/steps/summary.md`, then implement `pr_info/steps/step_3.md` exactly.
> Markdown only. One commit.

## WHERE

- `.claude/CLAUDE.md` — section "Code quality checks"
- `.claude/knowledge_base/python.md` — whole file
- `.claude/skills/rebase/SKILL.md` — `allowed-tools` list and Workflow step 5

## WHAT

### 1. `.claude/CLAUDE.md` (decision 1)

Replace the code block after "After making code changes, run:":
```
mcp__mcp-tools-py__run_pylint_check
mcp__mcp-tools-py__run_pytest_check
mcp__mcp-tools-py__run_mypy_check
```
with:
```
mcp__mcp-tools-py__run_mypy_check
mcp__mcp-tools-py__run_ruff_check
mcp__mcp-tools-py__run_pytest_check
```

After the line "All checks must pass before proceeding." insert a blank line and this
paragraph verbatim (mcp_coder's):

```
**Pylint:** runs in CI only, on every push — not per change, and not in the local check gates (`implement_final`, `mcp-coder rebase`). Run `mcp__mcp-tools-py__run_pylint_check` only when CI reports a pylint finding, or when the issue or the user asks for it. A check list in a plan step or tracker sub-task does not count as asking.
```

Leave the existing "**Ruff:**" line and the "Run pylint" row of the tool table as they are.

### 2. `.claude/knowledge_base/python.md` (decision 2)

Replace the whole file with mcp_coder's `main` version, using the granted tools
(`copy_reference_files` is not granted in this repo):
1. `read_reference_file(reference_name="mcp_coder", file_path=".claude/knowledge_base/python.md")`
2. `save_file(".claude/knowledge_base/python.md", <the content read in 1, unchanged>)`
If the read fails: write one line to `pr_info/.blocked.txt` and stop.
No local edits to the copied text.

### 3. `.claude/skills/rebase/SKILL.md` (decision 9)

Only these two spots:
- `allowed-tools`: `  - mcp__mcp-tools-py__run_pylint_check` → `  - mcp__mcp-tools-py__run_ruff_check`
- Workflow step 5:
  `5. Run code checks: \`mcp__mcp-tools-py__run_pytest_check\`, \`mcp__mcp-tools-py__run_pylint_check\`, \`mcp__mcp-tools-py__run_mypy_check\``
  → same line with `run_pylint_check` replaced by `run_ruff_check`.

Nothing else in the skill changes.

## HOW

`.claude/settings.local.json` already allows `run_ruff_check`; no settings change.

## ALGORITHM

```
edit CLAUDE.md check list + insert Pylint paragraph
copy python.md from mcp_coder (read_reference_file + save_file)
edit the two rebase skill lines
run the project's checks, commit
```

## DATA

None.

## Commit message

```
docs(claude): pylint runs in CI only; ruff in the local checks

CLAUDE.md: per-change checks are mypy, ruff, pytest; pylint paragraph copied
from mcp_coder (mcp_coder#1860). rebase skill: run_ruff_check instead of
run_pylint_check (allowed tools, step 5), as in mcp-coder-utils#98.
python.md copied from mcp_coder main; besides the pylint note it brings
unrelated convention changes: "Tools by purpose", the conditional-import rule
for optional extras, the PLC0415 bullet (inert here: PLC0415 isn't selected),
test-layout and config-name bullets, and a Refactoring section.
```
