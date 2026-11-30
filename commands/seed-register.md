---
description: Admin. Build or refresh the billing register from your accounting system and signed contracts. Pulls customers, projects and invoices through the configured accounting connector (QuickBooks first), reads signed contracts from the configured location, and drafts the missing projects, invoice rows and to-bill lines for your confirmation. Safe to re-run: it matches what is already there and never duplicates a row. Never guesses a rate or term — unclear fields are marked NEEDS CONFIRMATION. Writes only to your configured backend (a Google Sheets workbook or local files), never into the repo.
---

# /seed-register

Build the billing register — or refresh it — from what already exists in your
accounting system and your signed contracts, instead of entering everything by
hand.

---

## Step 0 — Preflight

Read `<config-root>/plugins/admin.user-context.md`. Require a billing register
backend to be configured (route to `/setup-time` if not). Confirm:
- Accounting connector (if any) — QuickBooks supported first; structured so
  others can be added without redesign
- Contract location

If no accounting connector is configured, say so and offer to proceed
contract-only (Step 2 below, skipping Step 1).

Resolve the backend. **Google Sheets workbook:** using the user's layout map
(`### Workbook layout` in user-context; rules in
`references/register-google-sheets.md`), read the whole projects tab and register
tab first; that snapshot is what every later step matches against. No layout map
recorded → route to `/setup-time`. An Airtable register
(deprecated) or a backend marked retired: stop and point to `/setup-time`.

---

## Step 1 — Pull from the accounting system

If an accounting connector is configured:
- Pull the customer list → draft Customer records (accounting name exact,
  billing contact/address/terms as available; `NEEDS CONFIRMATION` for anything
  the connector doesn't expose).
- Pull projects/sub-customers (or jobs/classes, depending on the accounting
  system's terminology) → draft Project records.
- Pull the product/service list → this becomes the set of valid
  `accounting_product_service` values Line Items must match exactly.

**Google Sheets workbook:** also pull every invoice for those customers (number,
date, due date, lines, total, open balance) and compare with the register tab:
- an invoice with no register row → draft an invoice row, placed with its project
  and Contract line
- an invoice that matches a packet row → leave it; say `/invoices --reconcile`
  will convert it
- an invoice already on a row → refresh only its Open balance
- a customer or project with no row on the projects tab → draft one

This step never invents an accounting name — only names the connector actually
returns are used.

---

## Step 2 — Read signed contracts

Read contracts from the configured location. For each, extract finance-only
terms (billing model, rate(s), contract value, cap/NTE, invoicing cadence,
payment terms, start/end dates) and draft:
- Project fields not already covered by Step 1 (contract value or cap, billing
  model, rate, terms, dates, billing rules)
- **Google Sheets workbook:** one to-bill row per contract line (phase,
  milestone, sprint fee, installment) that has no to-bill row yet, with low and
  high estimates as in `references/setup-notice-generation.md` Step 1a
- **Local files:** Line Item records — invoice description, unit, rate, billing
  rule

Cost Assignment records are deprecated and no longer drafted.

Match each project to its accounting-system counterpart from Step 1 by name
where possible; if no confident match exists, mark the project's
`accounting_name` `NEEDS CONFIRMATION` rather than guessing.

---

## Step 3 — Confirm with the user

Present every drafted record, grouped as **new rows**, **changed cells** (with
before and after) and **already present, left alone**, with all
`NEEDS CONFIRMATION` fields called out at the top. Walk confirmations — don't bulk-accept rates or
terms the user hasn't reviewed.

---

## Step 4 — Write

Write confirmed records to the configured backend. Never to the repo, and never
to a retired backend.

**No duplicates.** Match before inserting: a project by its exact
accounting-system name; an invoice row by invoice number (plus contract line when
one invoice spans several); a to-bill row by Project + Contract line. A match is
updated in place or left alone; only a true miss is inserted.

**Google Sheets workbook:** insert rows in place, copy the formula columns from the
row above, never retype a value into a formula column, never recreate the file or
replace a tab, never add or reorder columns. When invoice data was refreshed,
update the "data as of" cell if the layout has one. Read back and report the
register totals before and after.

---

## Behavior rules

- Never guesses a rate, term, or accounting name — see
  `references/register-schema.md`'s `NEEDS CONFIRMATION` rule.
- Read-only against the accounting system and contracts; all writes go to the
  user's configured register backend only, after explicit confirmation.
- Idempotent — safe to re-run as new customers/projects/contracts appear; a
  second run with nothing new writes nothing.
