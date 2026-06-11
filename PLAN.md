# PLAN.md: Your Project Prompt

Copy this whole file as your starting prompt for Claude.
Edit only the "Your app" section for each new project; everything else stays the same.
If this file and the app-factory skill ever disagree, the skill wins.

## One-time skill installs (do once on your machine)

These are the best skills; use at least one on every project:

1. Emil Kowalski Design: `npx skills add emilkowalski/skill`
2. Impeccable: `npx impeccable skills install`, then `/impeccable init` once per project
3. Taste Skill: `npx skills add Leonxlnx/taste-skill`

## How to build (follow these steps in order)

1. Research first: check current versions of the stack and 2-3 similar products; write docs/RESEARCH.md.
2. Best architecture next: write docs/ARCHITECTURE.md and the phase plan below before any code.
3. Build in phases: one phase at a time; run the phase-gate skill after each; never jump ahead.
4. Test using Playwright; if a browser cannot run here, give the user a proper numbered manual test flow instead.
5. Basic credentials are a must: seed admin@example.com / ChangeMe123! (override in .env) and list every credential in the README.
6. Use the shadcn library as the base theme and component set.
7. If the app needs a dashboard or other components: first ask the user to visit https://ui.shadcn.com/create and paste the base theme, then ask if they want ready-made components from https://ui.shadcn.com/blocks.
8. Always allow the user to switch Light, Dark, and System theme; the choice must survive a reload.
9. Use the best skill based on the project: Impeccable for app and dashboard UI, Emil Kowalski for animation and interaction, Taste Skill for marketing and landing pages. At least one, never all three on the same surface.

## Your app (edit this per project)

PRODUCT: <one paragraph: what it is and who uses it>

MAIN SCREENS: <the pages you expect, listed simply>

DATA: <the main things the app stores, for example clients, invoices>

LOGIN: <who can sign in, for example just one admin>

OUT OF SCOPE: <what NOT to build yet>

DONE MEANS: <the one flow that must work end to end>

<!--
EXAMPLE (delete once you write your own):
PRODUCT: A simple invoicing app for freelancers.
MAIN SCREENS: dashboard, clients, invoices, settings.
DATA: clients, invoices.
LOGIN: one admin.
OUT OF SCOPE: payments, email sending.
DONE MEANS: log in, create a client, create an invoice for them,
mark it paid, see it reflected on the dashboard.
-->

## Phase plan (Claude fills this in)

<!-- Claude: during the architecture step, expand "Your app" above into
numbered, project-specific phases here, each with a one-line done test.
Mirror the same phases into PROGRESS.md. Do not start building until this
list exists and the user has seen it. -->
