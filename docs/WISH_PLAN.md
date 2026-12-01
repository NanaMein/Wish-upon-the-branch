# Active Wish Plan

## Active Wish — Align and operationalize the Wish workflow

**Status:** Awaiting user acceptance
**Attempt:** 2/3 — correction
**Base branch:** `main`
**Integration branch:** `feat/wish-loop-workflow`
**Active branch:** `wish/wish-loop-workflow`
**Visible checkout:** `main` (uncommitted review copy)

### Desired outcome

Make the repository instructions match the user's vision: brief Wishes are
enough to start; the agent predicts from available context and does the work;
each objective gets up to three increasingly informed attempts; every Wish
uses a two-branch isolation chain; and the user owns the PR/final merge to
`main`.

### Assumptions

- This Wish establishes the workflow contract and usable OpenCode entry point;
  publishing a package or installing it into another repository is later work.
- OpenCode's existing `build` agent remains the default.
- Existing permissions and local configuration are user-owned and will not be
  changed as part of this Wish.
- Attempts one through three refine the same desired outcome. An unaccepted
  third attempt requires a user choice before continuing.

### Steps

- [x] Inspect the current repository and preserve existing local changes.
- [x] Update `AGENTS.md` with prediction-first, low-interruption, two-branch,
  acceptance, and three-attempt rules.
- [x] Add a `/wish` command routed to `build` and an on-demand `wish-loop`
  skill.
- [x] Create/update project context and this active Wish plan.
- [x] Review the written contract for consistency and run `git diff --check`.
- [x] Move the reviewable files into the repository's normal working directory
  after the user reported that the separate temporary worktree was confusing.

### Attempt history

- **1/3 — Prediction:** The workflow was updated and committed on the Wish
  branch, but the session was moved into an OS Temp worktree. The user could not
  see the changes in the repository directory they were using.
- **2/3 — Correction:** The same files are now present in the original
  repository working directory. The temporary worktree was removed; existing
  `.opencode` changes were preserved.

### Verification

- Static review of the command, skill, and repository contract: passed.
- `git diff --check`: passed with no whitespace errors.
- End-to-end disposable-repository scenario tests are a required follow-up
  before calling the installable workflow MVP validated; this repository has
  no automated test harness yet.

### Acceptance

This Wish is not considered granted until the user confirms the workflow
matches their intent.
