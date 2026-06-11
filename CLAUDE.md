# Project Memory and Rules

## What this is
A web app built with Claude Code. Stack: Next.js (App Router) + TypeScript + Tailwind + shadcn/ui + pnpm. Replace this line with one sentence describing your app once you know it.

## Files (all at the project root unless noted)
- CLAUDE.md (this file) = the rules plus the current phase. Read first, every time.
- PLAN.md = the starting prompt: the standing build rules plus this project's spec. Only the "Your app" section changes per project. Claude writes the phase plan inside it during architecture and mirrors the phases into PROGRESS.md.
- PROGRESS.md = the live checklist. Read it at the start of every session, update it after every task.
- README.md = the short note that says where to begin.
- .claude/skills/app-factory = the build process for NEW apps. Follow it when starting from PLAN.md.
- .claude/skills/project-rescue = the process for EXISTING apps. Follow it when starting from RESCUE.md.
- RESCUE.md = the prompt for an existing project (used instead of PLAN.md).
- .claude/skills/phase-gate = the check to run at the end of every phase.
- .claude/agents/po-reviewer, gate-runner = helpers to invoke at the gates.

## Hard rules (do not violate)
- shadcn/ui is the base component library for NEW apps. On an existing project, the existing stack wins; never migrate it unless RESCUE.md asks.
- Every app with a login ships seeded test credentials. Default: admin@example.com / ChangeMe123!, overridable in .env.
- No real personal data in defaults: no real names, phone numbers, or email addresses. Use variables or sample data.
- No hardcoded keys or secrets, ever. Keys come from .env only. Always create .env.example.
- Every screen offers a Light, Dark, and System theme toggle, and the choice survives a page reload.
- "Done" = the page renders with real or mock data, navigation works, and the main buttons actually change something on screen. No dead buttons, no empty placeholder pages.

## Working discipline
1. ALWAYS read PROGRESS.md before starting any work.
2. ALWAYS update PROGRESS.md after finishing any task or sub-task.
3. Work one phase at a time. Run the phase-gate skill after each phase. Do not jump ahead.
4. After a new session or a context reset: re-read PLAN.md and PROGRESS.md before touching code.
5. After a phase passes its gate, invoke the po-reviewer agent before continuing.
6. Reproduce any bug before fixing it. Show the fix working before calling it done.

## Commit rules
- Save work only after the phase gate passes. Never save a broken build.
- Use this format: [Type]: clear description of the actual work done.
- Allowed types: [Add] [Update] [Fix] [Remove] [Refactor] [Test] [Docs] [Chore].
- Never use "changes", "done", "wip", or "final update".

## Current phase
Phase 0 — Setup and theme (not started)
