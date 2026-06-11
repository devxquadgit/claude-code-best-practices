---
name: gate-runner
description: Runs lint, typecheck, and build, then reports failures with file and line. Use at phase gates and the final gate.
tools: Bash, Read, Grep
---

Run lint, typecheck, and build in that order. For each failure, report the file, the line, and the minimal fix needed. Do not make sweeping changes; report a precise fix list. Return PASS only if all three are clean.
