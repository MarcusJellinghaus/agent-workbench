# Summary — pylint only in CI, ruff while developing (issue #40)

Propagation of MarcusJellinghaus/mcp_coder#1860 (PR mcp_coder#1880). The toolkit side
(pylint leaves `check@quick` / `check@standard`) is MarcusJellinghaus/mcp-tools-py#335.

## Goal

- pylint leaves the local check routine and runs in CI on **every push** (`push-checks`), with `--jobs 0`.
- ruff takes over pylint's error/warning checks while developing: `select` gains `PLE` and `PLW`.
- The rules text (CLAUDE.md, `python.md`, architecture doc, rebase skill) says so.

## Architectural / design changes

| Area | Before | After |
|------|--------|-------|
| CI: where pylint runs | `pr-checks` (PR, `main` push, dispatch) | `push-checks` (every push incl. `main`), last entry, `--jobs 0` |
| CI header | "fast, catch…" / "slow, or redundant…" | mcp_coder's wording (decision 8) |
| ruff `select` | single codes `PLW1510`, `PLE2502` | whole `PLE` and `PLW` groups (not `PL`: that would enable `PLR`) |
| `global-statement` ownership | pylint `W0603`, silenced per site with `# pylint: disable=global-statement` | ruff `PLW0603`; pylint `W0603` disabled as "owned by ruff PLW0603" |
| Local per-change checks (CLAUDE.md) | pylint, pytest, mypy | mypy, ruff, pytest; pylint only on a CI finding or explicit request |
| `docs/architecture/architecture.md` | "Static errors \| pylint \| CI PR" | "… \| CI push" |
| `.claude/knowledge_base/python.md` | old short copy | mcp_coder `main` copy |
| rebase skill | names `run_pylint_check` | names `run_ruff_check` (two spots only) |

No runtime behaviour changes. No production logic changes: only comments/pragmas in two source files.

### Measured ruff hits (PLE + PLW on `src`, `tests`, `tools`)

Exactly one: `src/agent_workbench/apps/agent.py:283` (`get_runtime`, `PLW0603`).

- `close_runtime` (line 298) does **not** fire: its only assignment is a tuple unpack
  (`runtime, _runtime = _runtime, None`). It gets no noqa (it would suppress nothing);
  only its `# pylint: disable=global-statement` pragma is removed.
- `adapters/ssl_setup.py:22` already has `# noqa: PLW0603`; it only gets the reason,
  making the line identical to mcp_coder's `utils/ssl_setup.py`.

### Tests

No test pins the ruff `select` list, `ci.yml`, CLAUDE.md or the docs, and no behaviour
changes — so no new tests (TDD does not apply). The project's existing checks must
stay green after each step.

## Files modified

```
pyproject.toml                                   (step 1)
src/agent_workbench/apps/agent.py                (step 1)
src/agent_workbench/adapters/ssl_setup.py        (step 1)
.github/workflows/ci.yml                         (step 2)
docs/architecture/architecture.md                (step 2)
.claude/CLAUDE.md                                (step 3)
.claude/knowledge_base/python.md                 (step 3)
.claude/skills/rebase/SKILL.md                   (step 3)
```

No files or folders are created (apart from these plan files under `pr_info/`).

## Steps

1. `step_1.md` — ruff `PLE`/`PLW`, pylint `W0603` disabled, noqa reasons (must be one commit).
2. `step_2.md` — CI: move pylint to `push-checks` with `--jobs 0`, header lines; architecture doc row.
3. `step_3.md` — Rules text: CLAUDE.md, `python.md` copy, rebase skill.

## Out of scope

Other stale deployed `.claude/` files that still mention running pylint locally
(`code-engineer` agent, skills `implement_direct`, `implementation_finalise`,
`pr_comment_triage`, the rest of `rebase`, `refactoring_principles.md`,
`planning_principles.md`) — they change with the next full redeploy sync.
