# Wish Upon the Branch

> Describe the wish. Let the agent work toward it.

**Wish Upon the Branch** is a batteries-included OpenCode workflow for granting software-development wishes with minimal supervision.

It uses repository context, project instructions, safe branch isolation, bounded correction attempts, and verification to turn a short request into a useful working result.

## The Idea

A user does not need to write every implementation detail before starting.

They can simply say what they want:

- “Add a backend.”
- “Create an authentication page.”
- “Fix the failing build.”
- “Make this project easier to use.”
- “Set up a test harness.”

The agent should infer reasonable defaults from the repository, implement a safe and reversible result, verify it, and explain what changed.

## What the Workflow Provides

### Minimal-supervision wish execution

The agent treats the request as a Wish rather than merely a chat prompt. It inspects the repository, uses project conventions, records assumptions, and begins implementation without repeatedly asking for preferences that can be inferred safely.

### Isolated sandbox branches

Each Wish uses two branches:

- `feat/<wish-slug>` — the integration or working branch
- `wish/<wish-slug>` — the active implementation sandbox

The sandbox branch is never merged into `main` or `master` automatically. After the user confirms that the Wish was granted, useful work may be integrated into the feature branch.

### Three informed correction attempts

The workflow supports three progressively informed attempts:

1. **Prediction** — make the best result possible from the available context.
2. **Correction** — revise the result according to explicit feedback while preserving what worked.
3. **Pattern recognition** — infer the stronger intended outcome from prior attempts and deliver that result.

After the third unaccepted attempt, the workflow saves the intent, assumptions, useful work, missed requirements, branch state, evidence, and next-step options instead of continuing indefinitely.

### Verification before completion

The agent does not claim completion merely because code changed. It runs relevant tests, lint checks, configuration checks, or other project-appropriate verification and reports results and limitations.

### Durable project context

The harness maintains concise context about:

- The project summary
- Detected stack
- Repository conventions
- Durable preferences
- The active Wish
- Branch topology
- Verification evidence
- Remaining follow-up work

## Relationship to OpenCode Harness Kit

[OpenCode Harness Kit](https://github.com/NanaMein/opencode-harness-kit) provides a portable, fail-closed harness foundation for OpenCode.

**Wish Upon the Branch** builds toward an easier, more opinionated experience: an out-of-the-box OpenCode setup in which the user can state an objective and the agent follows a complete Wish workflow.

The projects are related but serve different purposes:

- **OpenCode Harness Kit** injects a configurable harness into repositories.
- **Wish Upon the Branch** defines how that harness can interpret Wishes, isolate work, learn from corrections, and seek verified outcomes.

## Future Bun execution

A direct Bun-based launcher is a planned direction:

```bash
bunx github:NanaMein/wish-upon-the-branch
```

The goal would be to let users prepare a repository or start the workflow with a single command. This distribution method is planned rather than currently guaranteed.

## Project state

Wish Upon the Branch is an experimental OpenCode harness. The core ideas, branch workflow, and instructions are available in this repository, while end-to-end verification across many project types remains an area for continued testing.

Key files:

- [`AGENTS.md`](AGENTS.md) — repository workflow contract
- [`.opencode/`](.opencode/) — OpenCode commands, skills, plugins, and configuration
- [`docs/PROJECT_CONTEXT.md`](docs/PROJECT_CONTEXT.md) — durable project context
- [`docs/WISH_PLAN.md`](docs/WISH_PLAN.md) — active Wish and attempt history
