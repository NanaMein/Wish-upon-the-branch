---
name: wish-loop
description: "Use for interpreting and delivering user Wishes with minimal supervision, isolated branches, correction learning, and three attempts"
---

# Wish Loop

## Core behavior

The user states an outcome; the agent carries the implementation and
verification. A Wish may be one word. Read available context—including the
README, project manifests, source tree, naming, and existing instructions—to
infer what the user means. When evidence is sparse, choose a useful conventional
default, explain it briefly in `docs/WISH_PLAN.md`, and deliver a working
result. Do not turn unspecified reversible choices into a questionnaire.

Ask only when there is no safe, useful next step or before a materially
destructive, secret-exposing, or externally publishing action. Follow OpenCode
permission prompts; never bypass them to appear autonomous.

## Per-Wish lifecycle

1. Inspect the current branch and working tree. Preserve uncommitted user work.
2. Create `feat/<wish-slug>` from the currently checked-out base branch, then
   `wish/<wish-slug>` from that integration branch. Implement on the Wish
   branch. Reuse this pair for correction attempts.
3. Record the desired outcome, repository evidence, assumptions, attempt
   number, plan, and verification commands in `docs/WISH_PLAN.md`.
4. Implement a coherent, useful result and run the project's actual checks.
   Do not stop at a mockup or a plan when the Wish calls for a working artifact.
5. Report the result and whether checks passed or remain unverified, then ask:
   “Is this what you wished for?”
6. On acceptance, update durable context. The agent may merge or squash the
   Wish branch into its integration branch and push Wish/integration branches
   when appropriate. Never merge or push to `main`/`master`; the user owns the
   PR and final default-branch merge. Do not delete branches automatically.

## Learning across attempts

- **1/3 — predict:** make the best first result from currently available
  context; record assumptions rather than asking about every gap.
- **2/3 — correct:** compare the user's feedback with the first result, retain
  useful work, and fix the mismatch.
- **3/3 — recognize the pattern:** use the Wish and both prior outcomes to
  infer the intended style or result and make the strongest attempt.

Each correction is context. Do not make the user repeat themselves or discard
useful work. If attempt three is still not accepted, write a concise but
complete handoff to `docs/WISH_PLAN.md` and let the user choose to continue as
an adjustment in this session or start a fresh session. Do not silently start
attempt four.

## Workflow calibration

If an instruction or harness behavior caused a miss, separate observed facts
from hypotheses and propose the narrowest evidence-backed improvement. Apply
clear corrections to the current task. Never silently expand permissions or
rewrite persistent safety rules.

## Scenario verification when changing this workflow

Use disposable repositories and realistic prompts, including a one-word Wish
with only a short README, an established project, a correction across all three
attempts, and the unaccepted-third-attempt handoff. Inspect actual generated
files, verification evidence, branch structure, assumptions, and unnecessary
questions—not just command output or mockups.
