---
name: project-rescue
description: Process for working on existing codebases. Use whenever the user mentions fixing, debugging, stabilizing, refactoring, migrating, or cleaning up an existing, legacy, messy, or broken project, bugs, breaking workflows, technical debt, or bad architecture, even if they do not say "project-rescue".
---

# Project Rescue

Order is law: STABILIZE -> MAP -> TEST -> FIX -> REFACTOR.
Never skip ahead. Never propose a rewrite; see the Rewrite Rule.
On existing projects, the existing stack and conventions win over the
UI rules in CLAUDE.md; do not migrate the stack unless RESCUE.md asks.

## Non-negotiables

- Never work on the default branch. One branch per task:
  fix/<slug>, refactor/<slug>, chore/<slug>.
- Reproduce before fixing: every bug gets a failing automated test
  first; if genuinely untestable, a scripted or written repro recorded
  in the issue entry. No repro, no fix.
- One concern per commit: a [Fix] contains no refactoring; a [Refactor]
  changes no behavior; formatting churn is a separate [Chore].
- Gate before EVERY commit: typecheck, lint, build, and the test suite
  all green. Never commit red. Commit format from CLAUDE.md.
- Proof of fix: after fixing, run the original reproduction and show
  the passing output. Never claim a fix works without executing it.
- Scope discipline: do not improve adjacent code "while in there".
  Log adjacent findings in docs/ISSUE_INVENTORY.md instead.
- Fragile zones listed in RESCUE.md are read-only unless a task names them.
- Destructive operations (migrations, data scripts, bulk deletes)
  require a stated backup step and explicit user confirmation first.

## Phase 0: Audit and map (read-only)

Produce two documents, change no code:
- docs/CODEBASE_MAP.md: entry points, runtime flow, modules and their
  REAL responsibilities, data flow, external services, duplicated
  logic, dead-code candidates, dependency risks.
- docs/ISSUE_INVENTORY.md: one line per bug, smell, or broken
  workflow, each tagged with severity:
  P0 broken core workflow or data loss risk
  P1 wrong results or user-visible bug
  P2 architecture or debt that slows every change
  P3 cosmetic or cleanup
Then rewrite PROGRESS.md so its phases match this rescue (audit,
stabilize, safety tests, fixes by severity, refactor seams).
Stop and present everything for user approval before any code change.

## Phase 1: Stabilize the toolchain

Definition of done: install, build, lint, typecheck, and test each run
with one documented command and exit 0 (an empty test suite passes for
now). Fix only what blocks this. Commit [Chore].

## Phase 2: Characterization tests

Lock CURRENT behavior before changing it:
- Playwright e2e for the 2-3 workflows the app exists to do.
- Golden-master tests around modules slated for refactor: real inputs
  in, snapshot outputs, assert equality.
Behavior that is buggy but depended-on gets a test plus a TODO marker,
not a silent fix. Commit [Test].

## Phase 3: Fix loop (P0 first, then P1)

For each issue, on its own branch:
1. Reproduce with a failing test or scripted repro.
2. Diagnose: state the root cause in one sentence in the issue entry.
   If unknown, instrument and re-run; never guess-patch.
3. Apply the minimal fix at the root cause, not the symptom site.
4. Full gate green, including the new test.
5. Commit [Fix], update ISSUE_INVENTORY.md, merge the branch.
Never batch unrelated bugs into one commit.

## Phase 4: Incremental refactor (P2), strangler-fig only

1. Write docs/ARCHITECTURE_TARGET.md: target structure plus a numbered
   list of seams ordered by pain, each with a one-line done test.
2. One seam per branch: build the new structure beside the old, route
   callers over, then delete the old path only while all tests stay
   green; otherwise schedule a later [Remove].
3. Behavior change is forbidden in refactor branches; the
   characterization suite is the detector.
Commit [Refactor] per seam.

## Phase 5: Prevent regression

Add or repair CI so the full gate runs on every push. Record fragile
zones, conventions, and commands in CLAUDE.md for future sessions.

## Phase 6: Handoff

Update the project README: setup, commands, env vars, and ALL
credentials in use. ISSUE_INVENTORY.md current with remaining P2/P3.
State known gaps. Never claim untested things work.

## Rewrite Rule

Propose a rewrite only when ALL of these hold: the app's observed
behavior can be fully re-specified from the running system, production
users are few or none, and existing tests are unsalvageable. Then it
becomes a NEW project (app-factory process) with the old app as the
spec reference. In every other case the answer is incremental.
