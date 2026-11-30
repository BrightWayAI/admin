# Billing register: Google Sheets workbook backend

A Google Sheets workbook can be the billing register, and optionally also the packet
the accountant receives. **The user decides how the workbook is laid out.** This
plugin does not fix tab names, column order, header rows, row types or the packet
format. `/setup-time` captures a **layout map** — which tab and column plays which
role — and stores it in `<config-root>/plugins/admin.user-context.md` under
`## Billing register` → `### Workbook layout`. Every command works from that map.

Nothing about a user's workbook (its ID, tab names, columns, customers, amounts)
is ever written into plugin code, templates or docs.

A ready-made layout is available for anyone who wants one:
`references/templates/register-workbook-starter.md`. It is an option offered at
setup, not a requirement.

## The layout map

The map records, in the user's own terms:

### Register tab (billing events)

Tab name, header row, first data row, then a column for each role the workbook has.

| Role | Needed for | Notes |
|---|---|---|
| **Project key** | everything | Required. The exact accounting-system project name, or whatever the user keys on |
| **Amount** | everything | Required. Amount billed or in a packet |
| **Invoice number** | telling billed from unbilled; reconcile | Required |
| Customer | packet blocks, reconcile | |
| Contract line key | per-line tracking and remaining-to-bill | Without it, tracking is per project |
| Billing item / description | readable packets | |
| Service period / expected billing | deciding what bills now | |
| Packet period | marking rows as "in a packet" | |
| Contract estimate (one column, or low and high) | to-bill lines, remaining-to-bill | |
| Invoice date, due date | reconcile, overdue | |
| Open balance | reconcile | |
| Paid, status, remaining to bill | display | Usually formulas |
| Notes | billing rules, `NEEDS CONFIRMATION` | Strongly recommended |

For each mapped column the map also says whether it is **typed** or a **formula**,
and whether it must be stored as **text** (invoice numbers and period labels
usually are).

The map also records:

- **How to tell row types apart.** The default rule: invoice number filled → an
  *invoice row*; no invoice number but a packet period → a *packet row*; neither,
  with an estimate → a *to-bill row*. A user may instead name a status or type
  column and its values, or use fewer row types (for example no to-bill rows).
- **How a packet row gets its amount**: a formula pointing at the packet's amount
  cell, or a typed value.
- **Where new rows go**: next to the other rows for the same project and contract
  line (default), or appended at the end.
- **A "data as of" cell**, if the workbook has one.

### Projects tab (contract terms)

Tab name, header row, first data row, whether there is a total row at the bottom,
and a column for each role present: customer, **project key** (required), status
(and which value means active), billing model, rate or fee, contract value or
cap, terms, billing contact, start, end, billing rules and notes, plus any
running-total columns (formulas). A workbook may keep customers on a separate tab;
the map says so.

### Packet

- **Where the packet lives**: a tab per period in this workbook (with its naming
  pattern), a separate file, or the email only.
- **Its format**: the user's own. The map records the block layout (which fields
  head each invoice, the line columns, where totals go), which cells are typed and
  which are formulas, where the period label is typed if formulas depend on it,
  and whether a new period starts as a copy of the previous one.
- **Hours detail**: none, a tab, or an attachment — the user's choice. If the map
  says none, never add an hours tab or attachment.

### Unit-count tabs (optional)

For per-unit billing: tab name, the project it serves, its columns (billable
period, unit ID, the type the packet counts on, and anything else), where its rows
come from, the rule that makes a unit billable, and the field to stamp once a
packet is sent.

### When a role is missing

A command never invents a column. If a role it needs is not mapped, it says which
feature is off and carries on with the rest:

- no estimate columns → no to-bill rows and no remaining-to-bill; what bills is
  decided from the project's billing rules alone
- no cap column → the over-cap check is skipped, and the output says so
- no packet period or no packet tab → packet rows are not written; the register
  is updated at reconcile time instead
- no open-balance column → reconcile fills invoice numbers and dates only

Adding a column to close a gap is the user's decision, offered once, never done
unasked.

## Rules that hold for every layout

- Use the Google Sheets connector. If it is unavailable, stop the register steps
  and say so. Do not fall back to another store: a second copy of the register is
  how double-billing happens.
- **Edit the workbook in place.** Never recreate it, copy it to a new file, or
  replace a whole tab. (Creating a brand-new workbook from the starter layout at
  setup, when the user asks for one, is the only time a file is created.)
- Preview every write — tab, rows, cells — and get confirmation first.
- **Read the header row before every run** and check it still matches the map. If
  a mapped column has moved, been renamed or disappeared, stop and ask; offer to
  update the map. Never write by remembered position.
- **Formula columns stay formulas.** Before writing a row, read the formula from
  the same column in the row above (the entered formula, not the displayed value)
  and copy it with the row reference adjusted. Never type a value into a formula
  column. The one exception is converting a packet row to an invoice row, where
  the amount formula is replaced by the invoiced amount.
- **Keys match exactly.** Project and contract-line strings are copied from an
  existing row or the Projects tab, never retyped, because the workbook's own
  formulas match on them.
- **One row per billing event.** Search by the key columns, the packet period and
  the invoice number before inserting. Never add a second row for something that
  already has one.
- Never delete a row. A cancelled packet row is cleared with the user's
  confirmation and the reason goes in notes.
- A contract change (amendment, cap increase, renewal) updates the existing
  project row and its lines. It never creates a second project.
- When reading a unit-count source, page through all records.
- After writing, read the rows back and check they show what was intended.

## Traceability

Every packet line traces to one register row, and every register row to one
project row. `/invoices` checks this before drafting and again after writing.
