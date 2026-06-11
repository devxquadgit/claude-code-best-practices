---
name: app-factory
description: End-to-end process for building web apps. Use whenever the user asks to build, create, scaffold, or ship an app, site, dashboard, tool, MVP, or product from a spec, even if they do not mention app-factory. Covers research, architecture, phased implementation, shadcn theming, seeded credentials, theme switching, testing, commit standards, and code quality.
---

# App Factory

Follow the phases in order. Do not skip gates. Track live status in PROGRESS.md
and the current phase in CLAUDE.md. Outside the two designated checkpoints,
only stop if genuinely blocked.

## Non-negotiables (every project)

- UI: shadcn/ui on Tailwind as the base library. Components are owned in-repo.
- Theme: next-themes with a visible toggle for Light, Dark, and System,
  mounted in the app shell. The choice must survive a page reload with no
  flash of the wrong theme.
- Credentials: any app with auth ships seeded credentials. Read
  SEED_ADMIN_EMAIL and SEED_ADMIN_PASSWORD from .env
  (defaults: admin@example.com / ChangeMe123!). Create the user in a seed
  script. Never hardcode secrets in source. Always create .env.example.
- Security baseline: hash passwords (the auth library's default), validate
  all input on the server, enforce authorization in server code, and never
  expose secrets to the client bundle.
- Design skill routing: app and dashboard UI -> use impeccable
  (run /impeccable audit after each UI phase and apply fixes). Animation or
  interaction-heavy work -> consult emil-design-eng. Marketing or landing
  pages -> design-taste-frontend. At least one skill must be applied; never
  stack all three on the same surface.

## Phase gate (runs at the end of EVERY phase, in this order)

1. Typecheck, lint, and build: all green.
2. Tests relevant to this phase pass.
3. ONLY THEN commit, using the commit format below.
4. Update PROGRESS.md and the Current phase line in CLAUDE.md.
5. Move to the next phase. Never commit untested work.

(The phase-gate skill in .claude/skills/phase-gate runs steps 1-4.)

## Commit format

`[Type]: clear description of the actual work done`

Allowed types: [Add] [Update] [Fix] [Remove] [Refactor] [Test] [Docs] [Chore]
Examples:
  [Add]: added employee request form with validation
  [Update]: updated login page layout
  [Fix]: fixed settings page save bug
  [Remove]: removed old sidebar component
Banned messages: "changes", "final update", "fixed stuff", "done", "wip".
One logical change per commit; one commit per completed phase minimum.

## Code quality rules (checkable, not slogans)

- KISS first: prefer the simplest design that works; no speculative
  abstractions or config for imaginary future needs.
- DRY second: if the same logic or JSX appears 3+ times, extract it
  (shared component, util, or hook). Do not extract after one repetition.
- Single responsibility: one purpose per function, component, or file;
  if a file needs "and" to describe it, split it.
- No dead code, no commented-out code, no unused imports or deps.
- Keep server logic out of client components; keep data access in one layer.

## UX baseline (every screen)

Loading, empty, and error states for every data view; inline validation
messages on every form; success or failure feedback for every action;
visible keyboard focus; works at 390px width; no console errors.

## Phase 0: Research

Search the web for current versions and pitfalls of the chosen stack and
for 2-3 comparable products. Write docs/RESEARCH.md, max one page.

## Phase 1: Architecture

Write docs/ARCHITECTURE.md: route map, data model, auth approach, folder
layout, and a numbered phase plan where each phase has a one-line
definition of done. Default stack unless the spec overrides:
Next.js (App Router) + TypeScript + Tailwind + shadcn/ui + Prisma + SQLite,
credential auth via Auth.js. The spec always wins over defaults.

## Checkpoint A: Base theme (required for any app with a UI)

Pause and tell the user:
"Open https://ui.shadcn.com/create, configure your base theme, and paste
the generated output (CSS variables or install command) here."
Apply what they paste. If they say "skip", use the default shadcn neutral
theme and continue.

## Checkpoint B: Prebuilt blocks (only if the app needs a dashboard,
auth pages, or similar standard surfaces)

Ask: "Want ready-made blocks from https://ui.shadcn.com/blocks
(for example sidebar, dashboard, login)? Name them, or say custom."
Install named blocks with the shadcn CLI; otherwise build custom.

## Phase 2: Scaffold and shell

Create the app, init shadcn with the Checkpoint A theme, set up the
next-themes provider and the mode toggle, and build the layout shell.
Gate, commit.

## Phase 3: Auth and seed

Credential auth, protected routes, a seed script with the seeded admin,
and login and logout working end to end. Gate, commit.

## Phase 4: Features, vertical slices

Implement the PLAN.md phase plan one slice at a time:
data shape -> server logic -> UI -> wire-up. Gate and commit per slice.
Run the routed design skill review after each UI slice.

## Phase 5: Test

Write Playwright e2e specs covering at minimum: login with seeded
credentials, invalid login rejected, the core create/edit/delete flow,
theme switch persisting across reload, and logout. Run headless, fix
failures. If the environment cannot run a browser, write a numbered
manual test list (see TESTING.md guidance) and ask the user to run it.

## Phase 6: Handoff

README.md with setup commands, env vars, ALL credentials used anywhere in
the project, and scripts. Final build green. Summarize what was built,
what was tested, and known gaps. Never claim untested things work.
