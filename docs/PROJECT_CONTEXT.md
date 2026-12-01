# Project Context

## Summary

Wish Upon the Branch is an OpenCode workflow intended to let an agent turn a
user's Wish into a useful, verified result with minimal back-and-forth. The
agent predicts from the user's words and repository context, works in isolated
branches, learns from corrections across up to three attempts, and never
merges into or pushes to `main`/`master`.

## Stack and project shape

- OpenCode V2 configuration and Markdown instructions.
- The default OpenCode agent is `build`; Wish workflow entry points should
  target or preserve it.
- Bun-based installation is a desired future distribution path; no installer
  or package manifest is present yet.
- Current project tree:

  ```text
  .
  ├── AGENTS.md
  ├── .opencode/
  │   ├── opencode.jsonc
  │   ├── opencode.txt
  │   ├── commands/
  │   │   └── wish.md
  │   └── skills/
  │       └── wish-loop/
  │           └── SKILL.md
  └── docs/
      ├── PROJECT_CONTEXT.md
      └── WISH_PLAN.md
  ```

## User preferences

- Minimal supervision: infer reasonable defaults and act instead of asking
  repeated clarification questions.
- Short or one-word Wishes should still lead to a context-aware implementation.
- Use two branches for every Wish: `feat/<slug>` from the current base and
  `wish/<slug>` from that integration branch.
- Treat attempts 1, 2, and 3 as progressively informed passes at the same
  outcome; preserve useful work and learn from explicit corrections.
- After an unaccepted third attempt, save a Markdown handoff and let the user
  choose whether to continue or start a fresh session.
- The agent may integrate/push Wish branches after acceptance, but never
  touches `main`/`master`; the user owns the PR and final merge.
- Do not silently widen permissions or discard user work.
- Keep the session in the repository's normal working directory. Do not move
  work into an OS Temp worktree unless necessary to protect existing changes;
  if isolation is needed, clearly communicate the location and avoid leaving
  the user with two confusing active working copies.

## Verification status

The repository is currently documentation/configuration-first. No automated
test suite or installer is present yet. Validate workflow behavior with real
prompts in disposable repositories before declaring the installable MVP proven.
