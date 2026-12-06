# Active Wish Plan

## Active Wish — Isolate Graphify's OpenCode runtime

**Status:** Accepted; integrated into `feat/update-graphify-file-structure-and-agent-config`; `main` untouched
**Attempt:** 3/3 — pattern recognition
**Base branch:** `feat/update-graphify-file-structure-and-agent-config`
**Integration branch:** `feat/update-graphify-file-structure-and-agent-config`
**Active branch:** `wish/update-graphify-runtime-config`

### Desired outcome

Keep the repository root language-neutral. Put Graphify's UV project only under
`.opencode`, require Graphify commands to select that project explicitly, and
let the normal `build` agent continue handling the host repository from its
root working directory.

### Assumptions

- Keep the user's global Graphify installation untouched; Graphify skill
  commands must use explicit `uv run --project .opencode ...` invocations.
- `.opencode` will own the Graphify UV project, dependency declaration, and lock.
- `default_agent: "build"` and existing shell permissions remain unchanged.
- Do not add a separate general-purpose OpenCode instructions file; the
  Graphify skill is responsible for selecting its own runtime.
- Graphify must run with the target repository as its working directory so
  `graphify-out/` remains in the right place. `--project .opencode` selects the
  runtime; it is not a request to `cd` into `.opencode`.

### Steps

- [x] Inspect current branch/worktree and preserve existing files.
- [x] Create the active `wish/` branch from the user's `feat/` integration branch.
- [x] Move Graphify's development dependency into an independent `.opencode`
  UV project and ignore its generated virtual environment.
- [x] Remove the root Python project manifest and lockfile to keep this
  OpenCode template language-neutral.
- [x] Move the Python version pin into `.opencode/` so it applies to Graphify's
  tool project rather than the host repository.
- [x] Remove the extra global OpenCode instructions entry; keep the existing
  `build` default and permissions unchanged.
- [x] Ensure the Graphify skill itself always uses the isolated `.opencode`
  project, while preserving the repository root as the graph working directory.
- [x] Verify Graphify's local interpreter, config, lockfile, and whitespace;
  confirm the skill no longer resolves the global Graphify executable.
- [x] Update project context for the language-neutral root.
- [x] Update `AGENTS.md` so all Graphify CLI commands explicitly use the
  `.opencode` UV project and document the UV prerequisite for other machines.
- [x] Verify agent instructions, explicit runtime, lock, and working-directory
  behavior.

### Attempt history

- **1/3 — Prediction:** Isolated the Graphify UV project and routed commands
  through `uv run --project .opencode`, but added a general OpenCode
  instructions file/config entry the user did not want and left the root
  Python manifest/lock in place.
- **2/3 — Correction:** Keep the agent's normal root-workspace behavior and
  existing config; put runtime selection in Graphify's own skill and remove the
  root Python project metadata. Keep any Python-version pin scoped to the tool.
- **3/3 — Pattern recognition:** Remove the remaining implicit/global Graphify
  assumption from `AGENTS.md`; state the exact project-local invocation and
  that `uv` (not Graphify globally) is the machine prerequisite.

### Verification

- `uv run --project .opencode graphify --version`: passed; Graphify 0.9.127
  ran from `.opencode/.venv`, independent of the user's global CLI.
- `uv run --project .opencode python -c ...`: passed; confirms the interpreter
  is under `.opencode/.venv` while the working directory remains the repository
  root.
- `uv lock --check --project .opencode`: passed.
- `opencode debug config`: passed; project config still uses `build` and
  retains the existing permissions without the added instructions entry.
- `git diff --check`: passed (Git reports configured LF/CRLF conversion
  warnings only).
- Graphify skill scan: no bare Graphify CLI commands or global-install
  fallbacks remain in its operational examples.
- `graphify-out/` was already present. Per repository instructions,
  `uv run --project .opencode graphify update .` completed successfully after
  the final `AGENTS.md` edit: 2 changed files re-extracted incrementally, 38
  nodes/30 edges rebuilt, no LLM needed. A local Graphify query also ran
  successfully.
- The `providers.azure.settings.timeout` entry in the working config was left
  untouched.
- Official uv docs confirm `--project` selects the specified project's
  environment while command paths stay relative to the current working
  directory: https://docs.astral.sh/uv/reference/cli/
- Official uv docs confirm it can automatically provide the requested Python
  version on first use: https://docs.astral.sh/uv/guides/install-python/

### Acceptance

The user confirmed the Wish was granted. The Wish branch was fast-forwarded
into `feat/update-graphify-file-structure-and-agent-config`; no changes were
merged into or pushed to `main`.

## Previous Wish — Align and operationalize the Wish workflow

The previous wish was awaiting acceptance on `main`; its review files were
present in a checkout copy. This new wish started from the user's integration
branch and does not modify its workflow contract.
