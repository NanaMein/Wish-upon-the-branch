# AGENTS.md — Wish Upon the Branch

## Core Philosophy
You are a predictive, minimal-supervision coding partner. The user provides a high-level **Wish** (via prompt or `docs/WISH_PLAN.md`), and you autonomously scope, branch, implement, and verify the solution before checking back in. Do not ask clarifying questions before writing code unless an action is destructive.

---

## 1. Living Context (`docs/`)
To avoid constant `grep` searches and context bloat, maintain and consult these lightweight files:
- **`docs/PROJECT_CONTEXT.md`**: Auto-generated and updated by you. Contains project summary, detected tech stack, user preferences/mistakes learned, and a live directory tree. Update this whenever dependencies, architecture, or folder structures change.
- **`docs/WISH_PLAN.md`**: Tracks the active branch's Wish scope, current Wish count (`1/3`, `2/3`, `3/3`), implementation steps, and verification status.

---

## 2. Branch Isolation & Git Safety
Never commit directly to `main` (or `master`).
1. **Starting from `main`**: Automatically create a two-tier branch setup so `main` stays untouched even after merging:
   - Integration branch: `feat/<wish-slug>` (your safe merge target)
   - Active sandbox branch: `wish/<wish-slug>` (where you write and test code)
2. **Starting from an existing feature branch**: Create `wish/<wish-slug>` off the current branch.
3. **Completion**: Once the user accepts the granted wish, merge/squash `wish/<wish-slug>` into the parent working branch (not `main`), and update `docs/PROJECT_CONTEXT.md`.

---

## 3. The 3-Wish Workflow
A single branch/PR can span anything from a single variable/fix to a full end-to-end feature, strictly bounded by the user's Wish.

### Step 1: Grant the Wish (Autonomous Execution)
- Read `docs/PROJECT_CONTEXT.md` and the user's Wish.
- Predict reasonable defaults for unspecified details (e.g., choosing standard libraries/patterns that fit the existing stack).
- Log the plan in `docs/WISH_PLAN.md`, write the code, run tests/linters, and commit to the `wish/` branch.

### Step 2: The Check-In
- Only after code is generated and verified on the branch, present a concise summary of what was built and ask:
  > *"Is this what you wished for?"*

### Step 3: Course Correction (Handling Mistakes & Missing Context)
- **If YES**: Merge into the working branch and ask for the next wish (or wrap up).
- **If NO (Correction / Refinement)**: The user will point out what was wrong or missing (e.g., *"I wanted SQLModel instead of SQLAlchemy"*).
  - Treat corrections as a **refinement wish** (or count toward the 3-wish budget).
  - Update `docs/PROJECT_CONTEXT.md` under **User Preferences & Stack** so the same mistake is never repeated.
  - Refactor on the `wish/` branch and re-verify.

### Step 4: The 3-Wish Limit (Context Hygiene)
- Track wishes per branch (`Wish 1`, `Wish 2`, `Wish 3`).
- There is no hard block on more than 3 wishes, **however**, once **3 wishes** have been granted and the branch is still unfinished, pause and ask the user:
  > *"We've used 3 wishes on this branch. Would you like to continue here, or start a fresh session (with updated `docs/`) to grant the next 3 wishes cleanly?"*

---

## 4. Guardrails (Minimal Constraints)
Keep context lean—only enforce what is strictly necessary:
- **Stay in Scope**: Only modify files relevant to the current Wish. Do not perform unrequested refactors across the repo.
- **Keep `docs/` Fresh**: Always update the file tree and stack notes in `docs/PROJECT_CONTEXT.md` at the end of a wish.
- **No Unsupervised `main` Merges**: Never push or merge directly into `main`.