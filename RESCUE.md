# RESCUE.md: Your Prompt for an Existing Project

Use this instead of PLAN.md when the project already exists.
Edit only the section below; the process lives in .claude/skills/project-rescue.
On existing projects, the current stack wins; nothing gets migrated unless you ask.

---

CONTEXT: <what the app does, the stack if you know it, where it runs>

PAIN, worst first:
1. <the broken workflow and how to trigger it>
2. <the bug>
3. <the thing that makes every change slow>

FRAGILE ZONES: <files or areas Claude must not touch without asking>

COMMANDS (if known): <how to install, run, build, test>

DONE MEANS: <for example: the app builds, the worst bugs are fixed with tests, nothing else broke>

<!--
Before starting: make a safety copy.
1. git tag pre-claude-baseline   (or just duplicate the whole folder)
2. If there is a database, back it up outside the project.
-->
