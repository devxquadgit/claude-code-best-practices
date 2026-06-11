# Claude Code Starter Kit

Build a real, tested web app by giving Claude one clear prompt.

This kit holds the rules and checklists that keep Claude careful. The files in it, not fancy settings, are what make Claude reliable.

Want more detail? Open START_HERE.md for the full plain-English guide.

---

## What is inside

CLAUDE.md holds the rules Claude must always follow.

PLAN.md is where you describe your app in plain words.

PROGRESS.md is the checklist Claude ticks off as it works.

The .claude folder holds the helpers (skills and agents). You never need to open it.

---

## One-time setup (do this once on your computer)

1. Open the Terminal app.
2. Install Claude Code: `npm install -g @anthropic-ai/claude-code`
3. Update it: `claude update`
4. Install the design helper: `npx impeccable skills install`
5. Permissions: when Claude asks to edit files, choose "allow edits" (acceptEdits). Never turn on the skip-all-permissions option on your main computer.

---

## Build an app (repeat for every new project)

1. Get the kit: click the green "Code" button above, choose "Download ZIP", and unzip it. Developers can `git clone` instead.
2. Rename the folder to your app's name.
3. Open PLAN.md and fill in the "Your app" section in plain words.
4. In Terminal, type `cd ` (with a space), drag the folder onto the window, and press Enter.
5. Type `claude` and press Enter.
6. First time only: type `/model opus` and press Enter.
7. Copy the prompt below, paste it into Claude, and press Enter.

---

## The prompt to paste

```
Read CLAUDE.md, PLAN.md, and PROGRESS.md first. Follow the app-factory skill
in .claude/skills. Start at the current phase in PROGRESS.md. Work one phase
at a time. After each phase: run the phase-gate skill, invoke the po-reviewer
agent, update PROGRESS.md and the Current phase line in CLAUDE.md. Do not jump
ahead. Pause at Checkpoint A and Checkpoint B in PLAN.md. Begin Phase 0 now.
```

---

## While Claude works

Claude will pause twice to ask you something.

Pause 1, the look: visit https://ui.shadcn.com/create, pick a theme, and paste the result back into the chat.

Pause 2, ready-made parts: name the blocks you want from https://ui.shadcn.com/blocks, or say "custom".

After every phase, Claude runs an automatic check called the gate. Only accept a phase when the gate says PASS.

If Claude gives you a numbered test list, click through it and reply with the number of anything that looks wrong.

---

## Old or messy project? (rescue mode)

This kit also works on an existing project. Different prompt, different rules: nothing gets rebuilt, Claude maps and fixes instead.

1. Make a safety copy of the project folder first.
2. Copy these from the kit into the project's root folder: the `.claude` folder, `CLAUDE.md`, `PROGRESS.md`, and `RESCUE.md`. Do NOT copy PLAN.md, README.md, or START_HERE.md.
3. Open RESCUE.md and fill in what hurts, worst first.
4. In Terminal, go to the project folder and start Claude in safe read-only mode: `claude --permission-mode plan`
5. Paste this prompt:

```
Read CLAUDE.md and RESCUE.md first. Follow the project-rescue skill in
.claude/skills. Start with Phase 0: produce CODEBASE_MAP.md and
ISSUE_INVENTORY.md, rewrite PROGRESS.md to match, and STOP for my
approval before changing any code.
```

6. Read the map and the issue list Claude gives you. Only after you approve does Claude start fixing, one issue at a time, smallest safe step first.

---

## If you get lost

Ask Claude this, any time:

```
Where are we in PROGRESS.md, and what is the next step?
```
