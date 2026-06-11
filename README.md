# My App (Claude Code Starter Kit)

New here? Open START_HERE.md for the full plain-English guide. Below is the short version.

## Minimal proper setup, in order

The one thing that matters: don't tune settings, use this kit; the ledger files (CLAUDE.md, PLAN.md, PROGRESS.md, phase gates) are what make Claude reliable, everything else is decoration.

1. Install: `npm install -g @anthropic-ai/claude-code`, then `claude update`.
2. Model: run `/model opus`, leave effort at the default `high`.
3. Permissions: use acceptEdits mode (bypass only inside a throwaway container).
4. Install at least one design skill: `npx impeccable skills install` (START_HERE.md lists the optional extras).
5. Write your app in plain words in PLAN.md (replace the marked example block).
6. Start `claude` in this folder and paste: "Read README.md, CLAUDE.md, PLAN.md, and PROGRESS.md, then begin Phase 0."
7. Answer the two pauses (theme, blocks), and only accept phases that pass their gate.

<!-- Instructions for Claude:
Read CLAUDE.md, PLAN.md, and PROGRESS.md first. Follow the app-factory skill
in .claude/skills. Start at the current phase in PROGRESS.md. Work one phase
at a time. After each phase: run the phase-gate skill, invoke the po-reviewer
agent, update PROGRESS.md and the Current phase line in CLAUDE.md. Do not jump
ahead. Pause at Checkpoint A and Checkpoint B in PLAN.md. Begin Phase 0 now.
-->
