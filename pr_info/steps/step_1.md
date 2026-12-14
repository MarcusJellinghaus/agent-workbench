# Step 1 — ruff takes over pylint's E/W checks

## LLM prompt

> Read `pr_info/steps/summary.md`, then implement `pr_info/steps/step_1.md` exactly.
> Config, comment and pragma changes only — no logic changes. All edits of this step
> go into **one commit** (the local gates run ruff with this repo's `select`, so the
> `select` change and the noqa comments must land together).

## WHERE

- `pyproject.toml` — `[tool.ruff.lint]` and `[tool.pylint.messages_control]`
- `src/agent_workbench/apps/agent.py` — `get_runtime()`, `close_runtime()`
- `src/agent_workbench/adapters/ssl_setup.py` — `ensure_truststore()`

## WHAT

No new functions or signatures. Edits:

### 1. `pyproject.toml` `[tool.ruff.lint]`

Header comment line:

```toml
# TRY, EM, PL (except PLW1510/PLE2502) rejected — see mcp_coder #1172, #1181.
```
becomes
```toml
# TRY, EM rejected — see mcp_coder #1172, #1181.
```

In `select`, replace these four lines:

```toml
    # PLW1510 only: the PL prefix would re-enable pylint's disabled R category (PLR09xx).
    "PLW1510",
    # PLE2502 bidirectional-unicode: covers bandit B613 (trojansource), which has no S port.
    "PLE2502",
```
with:
```toml
    # PLE and PLW: ruff takes over pylint's E/W checks while developing, because
    # pylint runs only in CI (mcp_coder#1860).
    # Not PL as a whole: PL would also enable PLR, pylint's refactor
    # category, which is off here (mcp_coder#1163).
    # PLE includes PLE2502 bidirectional-unicode: covers bandit B613 (trojansource), which has no S port.
    "PLE",
    "PLW",
```

Do not add `"PL"`. Issue numbers stay qualified as `mcp_coder#…`.

### 2. `pyproject.toml` `[tool.pylint.messages_control]`

Directly after the line `    "W0611",   # unused-import — owned by ruff F401`, insert:
```toml
    "W0603",   # global-statement — owned by ruff PLW0603
```

### 3. `src/agent_workbench/apps/agent.py`

- In `get_runtime()`:
  `global _runtime  # pylint: disable=global-statement`
  → `global _runtime  # noqa: PLW0603  # module-level state, reset by tests`
- In `close_runtime()`:
  `global _runtime  # pylint: disable=global-statement`
  → `global _runtime`
  (ruff does not report this site — see summary; no noqa.)

### 4. `src/agent_workbench/adapters/ssl_setup.py`

Only this line changes (the file is a copy of mcp_coder's; keep it comparable):
`    global _injected  # noqa: PLW0603  # pylint: disable=global-statement`
→ `    global _injected  # noqa: PLW0603  # module-level state, reset by tests`

## HOW

The `select` change and the noqa reasons ship in the same commit. `_runtime`'s
module-level state stays as is (lazy process-wide runtime under `_runtime_lock`;
`tests/apps/` monkeypatch and assert it).

## ALGORITHM

```
edit pyproject.toml (ruff header comment, select block, pylint W0603 entry)
edit the three `global` lines
run run_ruff_check(target_directories=["src", "tests", "tools"])   # issue-required scope: CI lints tools/
if ruff reports any finding: fix it on its merits (refactor, or `# noqa: <code>  # <reason>`)
if a finding cannot be fixed that way: write one line to pr_info/.blocked.txt and stop
run the project's checks, format, commit
```

## DATA

None (no return values or data structures change).

## Commit message

```
build(ruff): select PLE and PLW; pylint W0603 owned by ruff

ruff takes over pylint's E/W checks while developing, because pylint runs only
in CI (mcp_coder#1860). Replaces the single codes PLW1510/PLE2502.
pylint W0603 disabled as owned by ruff PLW0603; the global-statement pragmas go.
noqa reason "module-level state, reset by tests" on get_runtime and ssl_setup
(ssl_setup's line now matches mcp_coder). close_runtime gets no noqa: ruff
doesn't flag its tuple-unpack assignment.
```
