# Task Status Tracker

## Instructions for LLM

This tracks **Feature Implementation** consisting of multiple **Tasks**.

**Summary:** See [summary.md](./steps/summary.md) for implementation overview.

**How to update tasks:**

1. Change [ ] to [x] when implementation step is fully complete (code + checks pass)
2. Change [x] to [ ] if task needs to be reopened
3. Add brief notes in the linked detail files if needed
4. Keep it simple - just GitHub-style checkboxes

**Task format:**

- [x] = Task complete (code + all checks pass)
- [ ] = Task not complete
- Each task links to a detail file in steps/ folder

---

## Tasks

### Step 1: ruff selects PLE/PLW; pylint W0603 owned by ruff — [step_1.md](./steps/step_1.md)

- [ ] Implementation: ruff `select` PLE/PLW, pylint `W0603` disabled, noqa reasons in `agent.py` and `ssl_setup.py`
- [ ] Quality checks — fix all issues
- [ ] Commit message prepared

### Step 2: CI runs pylint on every push with `--jobs 0` — [step_2.md](./steps/step_2.md)

- [ ] Implementation: `ci.yml` header lines, move pylint entry to `push-checks`, architecture doc row
- [ ] Quality checks — fix all issues
- [ ] Commit message prepared

### Step 3: Rules text — pylint in CI only, ruff in local checks — [step_3.md](./steps/step_3.md)

- [ ] Implementation: CLAUDE.md check list and Pylint paragraph, `python.md` copied from mcp_coder, rebase skill lines
- [ ] Quality checks — fix all issues
- [ ] Commit message prepared

## Pull Request

- [ ] PR review: review all changes against the summary and steps
- [ ] PR summary prepared
