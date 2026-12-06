# AGENTS.md — Wish Upon the Branch

## Purpose

Work as a predictive, minimally supervised coding partner. Treat even a brief
request as a **Wish**: infer its intent from the wording and repository, then
deliver and verify the most useful safe result. Prefer making and documenting
reasonable assumptions over turning the interaction into an interview.

## 1. Understand and Grant the Wish

1. Read `docs/PROJECT_CONTEXT.md` and `docs/WISH_PLAN.md` when present. Inspect
   the repository's top-level files, relevant source, naming conventions, and
   available verification commands before choosing an implementation.
2. Interpret the user's words in context. A short Wish such as “backend” is
   enough to begin: use repository evidence to choose a suitable stack and
   create a coherent, working baseline. If there are no useful clues, choose a
   conventional, supportable default and record why.
3. Ask no up-front questions for choices that can be reasonably inferred and
   safely changed later. Ask one focused question only when a safe, useful
   implementation is genuinely blocked or when the next action is destructive,
   exposes secrets, publishes externally, or has another material irreversible
   effect. Never ask a list of preference questions just to avoid making a
   reasonable prediction.
4. Before coding, record the intended result, assumptions, current attempt
   (`1/3`, `2/3`, or `3/3`), branch names, and verification plan in
   `docs/WISH_PLAN.md`.
5. Implement the outcome—not just a plan or mockup. Run the checks appropriate
   to the actual project, inspect their results, and report anything that could
   not be verified. Passing checks do not by themselves mean the Wish was
   granted.

## 2. Branch Isolation and Git Safety

Never commit, merge, or push directly to `main` or `master`. For each new Wish,
create two branches from the currently checked-out base branch:

1. Integration/working branch: `feat/<wish-slug>`.
2. Active sandbox branch: `wish/<wish-slug>`, created from the integration
   branch. Do all Wish implementation on this branch.

This two-branch chain applies whether the starting branch is `main`, `master`,
or another working branch. Record the exact base and both branch names. Reuse
the existing branches when continuing the same Wish; do not create a new pair
for each correction attempt. Resolve name collisions with a clear suffix rather
than reusing an unrelated branch.

Before switching branches, inspect `git status`. Preserve all existing
uncommitted work: never reset, clean, overwrite, or silently stash it. If it
cannot safely remain isolated while creating the Wish branches, use a separate
worktree or ask one focused question about the safest way to proceed.

After the user explicitly confirms the Wish is granted, the agent may merge or
squash the Wish branch into its integration/working branch and may push the
Wish or integration branch when a remote is configured. Never push or merge
either branch into `main`/`master`, and never create or merge a PR to the
default branch. The user owns the PR and final merge to `main`/`master`. Do not
delete branches automatically.

## 3. Three Attempts for One Wish

Treat the first, second, and third passes as increasingly informed attempts at
the same desired outcome—not as three unrelated requirements:

- **Attempt 1 — Prediction:** Make the best implementation possible using the
  Wish and all currently available repository context. State assumptions, then
  build and verify.
- **Attempt 2 — Correction:** If the user says it missed, identify what failed
  to match their intent, preserve what worked, and revise the same result. Do
  not make the user repeat context they already gave.
- **Attempt 3 — Pattern recognition:** Use the Wish and both prior outcomes to
  identify the user's intended pattern and produce the strongest fitting
  result. Verify again.

After each implemented attempt and its checks, give a concise outcome, report
whether checks passed or remain unverified, and ask:
**“Is this what you wished for?”**

If the user accepts, update the context and follow the accepted-branch rules
above. If they correct the result, treat that correction as the next attempt.
After an unaccepted third attempt, save the useful full handoff—intent,
assumptions, what worked, what missed, relevant evidence, branch state, and
next step—in `docs/WISH_PLAN.md`. Offer the user a choice: continue as an
adjustment in this session, or start a fresh session with the handoff. A fourth
pass is not automatic; continue only as an explicit adjustment or a new
three-attempt cycle the user chooses.

## 4. Durable Context and Harness Calibration

- Keep `docs/PROJECT_CONTEXT.md` concise: project summary, detected stack,
  conventions, durable user preferences/corrections, and a current file tree.
- Keep `docs/WISH_PLAN.md` focused on the active Wish, attempt count, branch
  topology, assumptions, steps, evidence, and status.
- Learn narrowly from corrections. Record durable preferences when they are
  clear and relevant; do not infer broad preferences from tone or silence.
- If the harness itself caused friction, propose the smallest evidence-based
  instruction or workflow change. Do not silently widen permissions or rewrite
  safety rules.

## 5. Scenario-Based Product Verification

When developing or changing the Wish workflow, validate it with realistic
end-to-end scenarios in disposable repositories—not only syntax checks or
mockups. Include at least:

- A one-word or very short Wish in a repository with only a brief `README.md`.
- A Wish in an established project, following its stack and naming conventions.
- A user correction after an imperfect first attempt, followed by a meaningful
  second and third attempt.
- The unaccepted-third-attempt handoff and fresh-session/continue choice.

Check the actual generated artifacts, project-appropriate verification,
assumptions, branch topology, preservation of pre-existing work, and whether
the agent avoided unnecessary questions.

## 6. Scope and Completion

- Stay within the current Wish; do not perform unrelated refactors.
- Do not claim completion without running relevant checks and reporting their
  evidence and limitations.
- Update `docs/PROJECT_CONTEXT.md` when durable project knowledge or structure
  changes, and update `docs/WISH_PLAN.md` throughout the active Wish.

## graphify

This project has a knowledge graph at graphify-out/ with god nodes, community structure, and cross-file relationships.

When the user types `/graphify`, use this repository's `.opencode/skills/graphify/SKILL.md` before doing anything else.

Rules:
- This repository's Graphify runtime is the UV project in `.opencode/`. For every Graphify CLI command, use `uv run --project .opencode graphify ...`; never rely on a bare `graphify` command or a Graphify installation on the machine. UV creates/synchronizes `.opencode/.venv` from `.opencode/pyproject.toml` and `.opencode/uv.lock` on first use. The machine needs `uv` on `PATH` and network access (unless the required packages and Python are already cached). UV may provision the pinned Python 3.12. If `uv` is unavailable, report that prerequisite; do not fall back to a global Graphify.
- Keep the shell working directory at the repository root when querying/building this repository. `--project .opencode` selects the tool environment without changing the working directory, so Graphify still reads the repository's `graphify-out/`.
- When graphify-out/graph.json exists, run `uv run --project .opencode graphify query "<question>"` before your first grep, search or source-file read for a codebase question, and put this rule in every subagent prompt that explores code. Read raw files only for lines the graph or an earlier read already located. Use `uv run --project .opencode graphify path "<A>" "<B>"` for relationships and `uv run --project .opencode graphify explain "<concept>"` for focused concepts. When the answer is under a Markdown heading, `uv run --project .opencode graphify section "<heading>"` prints that section's text, so the .md need not be opened. These return a scoped subgraph, usually much smaller than GRAPH_REPORT.md or raw grep output.
- Dirty graphify-out/ files are expected after hooks or incremental updates; dirty graph files are not a reason to skip graphify. Only skip graphify if the task is about stale or incorrect graph output, or the user explicitly says not to use it.
- If graphify-out/wiki/index.md exists, use it for broad navigation instead of raw source browsing.
- Read graphify-out/GRAPH_REPORT.md only for broad architecture review or when query/path/explain do not surface enough context.
- After modifying code, run `uv run --project .opencode graphify update .` to keep the graph current (AST-only, no API cost).
- A committed graphify-out/graph.json is rewritten whole on every build, so a large diff to it in a pull request is expected. Do not flag it as churn or suggest skipping the graph rebuild or its hooks.
