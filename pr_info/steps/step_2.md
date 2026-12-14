# Step 2 — CI: pylint on every push

## LLM prompt

> Read `pr_info/steps/summary.md`, then implement `pr_info/steps/step_2.md` exactly.
> Workflow YAML and one docs table row only. One commit.

## WHERE

- `.github/workflows/ci.yml` — header comment, `push-checks` matrix, `pr-checks` matrix
- `docs/architecture/architecture.md` — the checks table row "Static errors"

## WHAT

### 1. `ci.yml` header (decision 8)

Replace these two lines:
```yaml
#   Feature push  → first-line checks + tests: fast, catch most errors early.
#   Pull request  → backup checks + tests: slow, or redundant with earlier gates.
```
with:
```yaml
#   Feature push  → first-line checks + tests: catch most errors early.
#   Pull request  → backup checks + tests: rarely triggered, or redundant with earlier gates.
```
Keep the line `# Adapted from mcp_coder's ci.yml. Which job runs on which event:` and
all other header lines unchanged.

### 2. Move the pylint entry (decision 6)

- In `pr-checks`, delete:
  ```yaml
            - {name: "pylint", cmd: "pylint --version && pylint ./src ./tests"}  # configuration via pyproject.toml
  ```
- In `push-checks`, add as the **last** entry, after the `vulture` entry:
  ```yaml
            - {name: "pylint", cmd: "pylint --version && pylint --jobs 0 ./src ./tests"}  # configuration via pyproject.toml; --jobs 0: runners aren't shared
  ```

No `install:` key (the matrix default `.[dev]` applies), job name stays `pylint`,
`--jobs 0` stays on the command (not in `pyproject.toml`). The `pr-checks` comment
("Backup checks: run on PR, main push and dispatch.") stays — still true.

### 3. `docs/architecture/architecture.md`

```
| Static errors | pylint | CI PR |
```
→
```
| Static errors | pylint | CI push |
```

## HOW

`push-checks` runs on every non-PR event (feature push, `main` push, dispatch), so
pylint still runs at least once before merge. A push-event run satisfies a required
check of the same name on the head commit.

## ALGORITHM

```
edit the two ci.yml header lines
delete the pylint entry from pr-checks
append the new pylint entry to push-checks after vulture
edit the architecture.md row
run the project's checks, commit
```

## DATA

None.

## Commit message

```
ci: run pylint on every push with --jobs 0

Moves the pylint entry from pr-checks to push-checks (mcp_coder#1860);
--jobs 0 because GitHub runners aren't shared (mcp-tools-py#333).
Header lines copied from mcp_coder's ci.yml. architecture.md: pylint runs on
CI push.
```
