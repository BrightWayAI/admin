# New customer/project setup-notice generation

Shared procedure for putting a newly signed engagement into the billing register
and drafting the accountant setup-sheet email. Invoked by:

- `admin:setup-notice`, run manually against a chosen project.
- `clients:project-setup` Step 6.4/6.5, as a **required** step whenever a contract
  executes and `admin` has a billing register configured.

Both callers follow the same steps below; only the trigger and the surrounding
confirmation flow differ.

## Inputs

- The executed contract/SOW (finance-zone fields only — billing model, rate(s),
  contract value, cap/NTE, phases or milestones with their estimates, invoicing
  cadence, payment terms).
- Customer accounting name, billing contact, and billing address (ask the user if
  not already known).
- The register backend and location from `admin.user-context.md`.
- Accountant recipients from `admin.user-context.md`'s
  `## Billing packet / accountant handoff` section.

## Step 1 — Draft register records

**First decide: new project, or a change to an existing one?** Search the register
for the customer and project. An amendment, cap increase, renewal or extension
**updates the existing rows** (Step 1c). It never creates a second project.

### 1a — Google Sheets workbook

Work from the user's layout map (`### Workbook layout` in user-context; rules in
`references/register-google-sheets.md`). Fill the columns the map has; never add
one.

1. **One row on the projects tab.** Every typed column the layout has — typically
   customer, project (exact accounting-system name), status, billing model, rate
   or fee, contract value or cap, terms, billing contact, start, end, and the
   billing rules in full sentences. Formula columns are copied from the row above
   when the row is written.
2. **To-bill rows on the register tab: one per contract line in the SOW** — each
   phase, milestone, sprint fee, installment or other billing line. Each row
   carries the contract line, what it bills, the expected billing period, the
   contract estimate, and the billing rule in notes.
   - Layout with a low and a high estimate: fixed fee → low = high; hourly work
     under a cap → the SOW's phase estimates, with the cap on the project row,
     not on the lines.
   - Layout with one estimate column: the contract figure; a range goes in notes.
   - A line with no estimate in the contract: leave it blank and say so in notes.
   - Layout with no to-bill rows or no estimate column: put the contract lines
     and their estimates in the project row's billing rules instead, and tell the
     user the register won't track remaining-to-bill per line.

### 1b — Local files

One Customer (reuse an existing one — never a duplicate), one Project, and one Line
Item per distinct billable thing, per `references/register-schema.md`. Cost
Assignment records are deprecated and no longer drafted.

### 1c — A contract change

Update the same project row (cap, end date, rate, and a dated note describing
the change) and the same to-bill rows (revised estimates; a new to-bill row only
for a genuinely new contract line). Never touch invoice rows. Show the
before and after for every changed cell.

### Never guess

Any rate, amount, term, or accounting name that can't be sourced with confidence
from the signed contract or the accounting system is **not** filled in. In a
workbook the cell stays blank and `NEEDS CONFIRMATION: <what is unclear>` goes in
the row's Notes; in local files the field holds the literal `NEEDS CONFIRMATION`.
List every such item for the user.

## Step 2 — Confirm with the user

Show the drafted rows (and, for a change, the before/after) before writing
anything. The user can edit, confirm, or reject each. Nothing is written to the
register until confirmed.

## Step 3 — Write to the register

Write confirmed records to the configured backend, following its write rules
(workbook: insert rows in place, copy the formula columns from the row above, never
recreate the file; read each row back and check its Status). Never write to the
repo; never write finance data into a shared/project-safe surface (cortex client
node, calendar descriptions, etc.) — this output is finance-zone only. Never write
to a backend user-context marks as retired.

Report what was written: the project row, each to-bill row, and the project's
resulting remaining-to-bill figure if the layout computes one.

## Step 4 — Generate the setup sheet

A single document (markdown, suitable for pasting into an email body or attaching)
with:

- Customer name and billing contact
- Project name (exact accounting-system name)
- Terms
- Contract value or cap
- Billing schedule
- Every contract line: product/service, description, unit, rate or estimate
- Start date
- First expected invoice (date + what it will cover)

Any `NEEDS CONFIRMATION` items are called out at the top, not buried in the table.

## Step 5 — Draft the accountant email

Draft (never send) one consolidated email to the accountant recipients from
`admin.user-context.md`, with the setup sheet as the body or attachment per the
configured packet format. Present it for explicit approval before any send action.

## What this does NOT do

- Never sends the email itself.
- Never writes to an accounting system directly.
- Never invents a rate, accounting name, or term it isn't confident about.
- Never adds a second project for a contract that changed.
