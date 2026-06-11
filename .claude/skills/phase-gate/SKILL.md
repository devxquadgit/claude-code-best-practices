---
name: phase-gate
description: Run after completing any build phase. Verifies the phase is actually done before moving on. Use whenever a phase's tasks are marked complete or before starting the next phase.
---

# Phase Gate

1. Run `pnpm typecheck` (or tsc) and `pnpm build`. If either fails, fix it before proceeding.
2. Run any tests that belong to this phase. They must pass.
3. Manually confirm the phase's "done" criteria from CLAUDE.md: pages render with data, navigation works, the main buttons change something on screen. No dead buttons, no placeholder-only pages.
4. Update PROGRESS.md: mark completed items [x], set the "Current phase" line in CLAUDE.md, and append any decisions to the Decisions log.
5. Commit the work using the [Type]: format from CLAUDE.md. Never commit a broken build.
6. Report a 3-line status: the phase, the gate result (pass or fail), and what is next.

Do not start the next phase until this gate passes.
