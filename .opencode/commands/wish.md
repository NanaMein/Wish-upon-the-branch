---
description: "Grant a Wish with minimal back-and-forth, isolated branches, and verified implementation"
agent: build
---

Treat the user's request (or `$ARGUMENTS`) as a Wish. Follow the repository's
`AGENTS.md`; load and follow the `wish-loop` skill. A brief Wish is valid input:
inspect the repository, infer safe and reversible details, record assumptions,
and begin implementation without an interview. Use the current attempt and
branch state in `docs/WISH_PLAN.md` so a correction continues the same Wish
rather than starting over.
