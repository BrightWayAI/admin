---
description: Admin. Put a newly signed project into the billing register and draft the accountant setup notice. From the signed contract it adds the project (rates, cap, terms, billing rules) and one to-bill line per contract line (each phase, milestone, sprint fee or other billing line, with low and high estimates), produces a setup sheet, and drafts (never sends) the handoff email. A contract change (amendment, cap increase, renewal) updates the same rows instead of adding a second project. The same logic clients:project-setup runs as a required step when a contract executes; use this command to run it by hand.
---

# /setup-notice

Put a signed project into the billing register and draft the setup notice for the
accountant, outside the `clients:project-setup` flow. Also the command to run when
an existing contract changes (amendment, cap increase, renewal).

---

## Step 0 — Preflight

Read `<config-root>/plugins/admin.user-context.md`. Require:
- Billing register backend configured (if not, route to `/setup-time`)
- Accountant recipients configured under `## Billing packet / accountant handoff`
  (if not, ask for them now and offer to save)

Resolve the backend. Google Sheets workbook: confirm the connector is available
and read the projects and register tabs (per the layout map) so an existing project is found before
anything is drafted. An Airtable register (deprecated) or a backend marked retired:
stop and point to `/setup-time`.

Ask which project this is for, and where the signed contract lives (default:
the contract location from user-context). Only an executed contract counts.

---

## Step 1 — Generate

Follow `references/setup-notice-generation.md` Steps 1–5 exactly: decide new
project vs. contract change → draft the project record and one to-bill line per
contract line → confirm with user → write to the register → generate the setup
sheet → draft the accountant email.

---

## Step 2 — Output

Show the register rows written (the project row, each to-bill line with its low
and high estimate, and the project's resulting remaining-to-bill range), every
`NEEDS CONFIRMATION` item, the setup sheet, and the drafted email. Ask whether to send the email now (explicit approval required — never
send by default).

---

## Behavior rules

- Never writes a register record without user confirmation.
- Never sends the email without explicit approval, separate from the confirmation
  in Step 1.
- Never guesses a rate, amount, accounting name, or term — marks
  `NEEDS CONFIRMATION` per `references/register-schema.md` and tells the user.
- A contract change updates the existing project and its lines; never a second
  project.
- Edits a Google Sheets register in place; never recreates the file.
