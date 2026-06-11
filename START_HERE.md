# START HERE

A simple guide to building an app with Claude Code. No tech background needed.

Read this top to bottom once. It takes about ten minutes to set up.

---

## What this kit is

This is a starter folder. It already contains the rules and helpers that make Claude Code build carefully instead of making a mess.

You give Claude one clear description of your app. Claude does the rest, step by step, and checks its own work along the way.

---

## What is in this folder

CLAUDE.md is the rule book. Claude reads it every time and must obey it.

PLAN.md is where your app is described, broken into small steps called phases.

PROGRESS.md is the checklist Claude ticks off as it works, so nothing is forgotten.

README.md is the short note that tells Claude where to begin.

The .claude folder holds the skills and agents (the helpers). You do not need to open these.

---

## Step 1: Install the tools

You only do this once on your computer.

Open the app called Terminal.

Copy this line, paste it into Terminal, and press Enter:

```
npm install -g @anthropic-ai/claude-code
```

If it says you already have it, run this instead:

```
claude update
```

---

## Step 2: Install the design helpers

These stop the app from looking plain or generic. Paste each line and press Enter.

```
npx impeccable skills install
```

```
npx skills add emilkowalski/skill
```

```
npx skills add https://github.com/Leonxlnx/taste-skill --skill "design-taste-frontend"
```

You only do this once. It is fine if they take a minute each.

---

## Step 3: Put your app folder in place

Move this whole starter folder to wherever you keep your projects.

Rename the folder to your app's name if you like.

---

## Step 4: Describe your app

Open PLAN.md.

At the very top you will see a short note in brackets that says to replace the example.

Delete the example app description and write your own in plain words: what the app is, who uses it, and what the main screens are.

Do not worry about getting it perfect. Claude will ask if anything is unclear.

---

## Step 5: Start Claude

Open Terminal again.

Type `cd ` (with a space after it), then drag your app folder onto the Terminal window, then press Enter. This moves Claude into your folder.

Now type this and press Enter:

```
claude
```

When Claude starts, paste this one line and press Enter:

```
Read README.md, CLAUDE.md, PLAN.md, and PROGRESS.md, then begin Phase 0.
```

That is it. Claude now builds your app one phase at a time.

---

## Step 6: The two moments Claude will pause

Claude works on its own, but it will stop and ask you twice.

The first pause is about the look. Claude will ask you to visit a website, pick a color theme, and paste the result back. The website is:

https://ui.shadcn.com/create

The second pause is about ready-made parts, only if your app has a dashboard or login. Claude will ask if you want pre-built pieces from:

https://ui.shadcn.com/blocks

Just answer in plain words. You can always say "skip" or "you choose".

---

## Step 7: When Claude says a phase is done

After each phase, Claude runs an automatic check and tells you a short result.

If something needs you to test it by hand, Claude will give you a simple numbered list of things to click and what you should see.

Go through the list and tell Claude the number of anything that looked wrong.

---

## A few things that are always true

Your app will let you switch between light, dark, and system color modes.

Your app will come with a test login. The details are written in the README when Claude finishes.

Claude saves its work in small, clearly labeled steps, so nothing is ever lost.

Claude will not move to the next phase until the current one passes its check.

---

## If you ever feel lost

Type this to Claude and press Enter:

```
Where are we in PROGRESS.md, and what is the next step?
```

Claude will tell you in plain words.
