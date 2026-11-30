---
description: Admin. Generate the monthly billing packet for the accountant/bookkeeper — not client-facing invoices. Reads the billing register (a Google Sheets workbook or local files), decides what bills this period from the contract lines still to bill and each project's billing rules, validates before drafting (including contract caps and accounting-system invoices missing from the register), writes the packet and its register rows, and drafts the handoff email with every line spelled out. Sends nothing without explicit approval. `/invoices --reconcile` pulls issued invoices back from the accounting system and fills invoice numbers, dates and open balances into the register. A legacy client-facing invoice-document path remains behind `--legacy-documents`. Formerly `/generate-invoices` (kept as a deprecated alias).
---

# /invoices

Monthly (or ad hoc) billing packet generation. Turns the billing register, the time
log and any unit counts into complete, correct inputs for your accountant — not final
invoices sent to clients.

Modes:

- `/invoices` — build this period's packet (Steps 0–5).
- `/invoices 2026-10` — a specific month. `/invoices --adhoc <project>` — one project.
- `/invoices --reconcile` — after the accountant has issued the invoices, pull them
  back into the register (see **Reconcile mode**).
- `/invoices --legacy-documents` — also produce client-facing documents (see
  **Legacy path**).

---

## Step G — Config-root guard (run first)

Run cortex's `python3 scripts/cortex_cli.py root-status`. If it exits non-zero, **stop** and show its sentence verbatim; write nothing anywhere else and do not ask for folder access more than once per session. If cortex is not installed, require that the resolved config root is an existing directory containing `memory/`; otherwise stop and point to `/start-nucleus` (in a cloud session: "Your Nucleus files are on your Mac and this chat can't see them yet. In the Claude desktop app, use + → Add folder and pick ~/cortex-root, then send any message.").

## Step 0 — Preflight and read the register

Read `<config-root>/plugins/admin.user-context.md`. Require:
- Billing register backend configured under `## Billing register` (if not, route to
  `/setup-time` then `/seed-register`)
- Accountant recipients + packet format under
  `## Billing packet / accountant handoff`

Resolve the backend and read the register:

- **Google Sheets workbook** — follow `references/register-google-sheets.md` and
  the user's **layout map** (`### Workbook layout` in user-context). The map, not
  this command, says which tab and column holds what. Read the header rows first
  and stop if they no longer match the map. Then read the projects tab (rates,
  caps, terms, billing contacts, billing rules) and the whole register tab, and
  sort its rows by the map's row-type rule: **invoice rows** are what is already
  billed, **packet rows** are what is already in a packet, **to-bill rows** (if
  the layout has them) are what is left. Read any unit-count tabs in the map. If
  no layout map is recorded, route to `/setup-time`; never assume a layout. If
  the connector is unavailable, stop; do not substitute another source.
- **Local files** — read Customers, Projects, Line Items and the Billing Packets
  log per `references/register-schema.md`.
- **Airtable register (deprecated)** — stop and say the Airtable register backend
  was retired in 0.7.0; point to `/setup-time` to record a Google Sheets workbook
  or local files. Never read or write a backend user-context marks as retired.

If `--legacy-documents` is passed, or `Legacy invoice documents` is `on`, also run
the **Legacy path** at the bottom. It runs in addition to the packet, never instead
of it, unless no register is configured.

---

## Step 1 — Determine the period and validate

Default period: current month. Before drafting anything, validate and surface issues
at the top of the output, not buried:

- **Missing or duplicate billing events** — a contract line, installment or month
  that already has an invoice row or a packet row for this period; an installment
  whose predecessors are missing
- **Hours against fixed-fee projects** — time-log rows tagged to a project whose
  billing model isn't hourly or per-unit
- **Lines past the project end date**
- **Names that don't match the register** — a time-log `client`/`project` with no
  register record; a project or contract-line key on a register row that doesn't
  match the projects tab or its sibling rows character for character; a
  product/service that doesn't match the accounting catalog
- **Unconfirmed values** — anything still marked `NEEDS CONFIRMATION`
- **Over the cap** — any project where invoiced to date + already in a packet +
  what this packet would add exceeds its contract value or cap. Show the three
  numbers and the cap. Lines the contract places outside the cap (noted on the
  row) are excluded from the sum and listed as such. If the register has no cap
  field, say the check was skipped.
- **Accounting-system invoices with no register row** — if an accounting connector
  is configured, pull its invoices for every active customer and flag any invoice
  number that has no register row (or, on local files, no Billing Packets record).
  Read-only against the accounting system.

Each issue blocks only the affected line, not the whole packet. List every blocked
line with its reason.

---

## Step 2 — Determine what bills this period

**Google Sheets workbook.** For each active project, take its billing rules from
the projects tab and its **to-bill rows** from the register (if the layout has no
to-bill rows, work from the billing rules and what is already billed), and decide
for each contract line:

- A fixed fee, installment or sprint fee bills when the rule says this period is
  its turn and no invoice or packet row already covers it.
- An hourly line bills when the time log has billable, un-invoiced hours for that
  project and phase in the period. Quantity = those hours; rate from the project.
- A per-unit line bills the units listed on its unit-count tab for this billable
  month (Step 3 refreshes that tab first).
- A milestone bills only if the user confirms it was accepted this period (ask).
- If the rule doesn't clearly answer "does this bill now?", ask. Never infer a
  rate or an amount.

**Local files.** Apply each Line Item's `billing_rule` (`monthly_during_term`,
`installment_x_of_n`, `actual_hours`, `on_milestone_acceptance`) as defined in
`references/register-schema.md`, checking the Billing Packets log for prior
installments.

For hourly lines, pull time-log rows where `client`/`project` match,
`billable = true`, `invoiced = false`, and `date` falls in the period.

Projects with nothing billing this period are listed separately with the reason.

---

## Step 3 — Write the packet

Show the planned packet and get confirmation before writing to the register.

**Google Sheets workbook.** Write the packet where and how the layout map says —
a tab per period in the workbook, a separate file, or the email only — in the
user's own block format:

1. **Refresh unit counts.** For each unit-count tab in the map, read its source as
   configured (for example a production tracker): the units that are billable and
   have not been stamped as invoiced. **Page through all records in every source
   table** — do not stop at the first page. Append any unit not already on the
   tab; never rewrite existing rows. Show the added rows and the resulting counts
   by type. A unit billable in an earlier period and still unstamped is shown to
   the user as a carry-forward, not added silently.
2. **Create the period's packet.** If the map says a new period starts as a copy
   of the previous one, copy that tab inside the same workbook so formatting
   carries over. If this period's packet already exists, update it in place; never
   make a second one for the same period.
3. **One block per invoice**, with the fields and line columns the map records.
   Typed cells are typed and formula cells are formulas, as the map says; a unit
   quantity is a count against the unit-count tab where the layout does it that
   way.
4. The **period total** and the **not billing this period** list with reasons,
   wherever the layout puts them.

Hours detail follows the map's setting: none, a tab, or an attachment. If it says
none, add neither.

**Local files.** Produce the same blocks as text or a generated `.xlsx`, and for
every hourly line attach the detailed hours log (date, person, hours, description,
project).

---

## Step 3.5 — Record the packet in the register (Google Sheets workbook)

Before the email is drafted, add **one packet row per contract line in the packet**
to the register tab (per project, if the layout has no contract-line column):

- Packet period = this period, stored as the map says (usually text).
- Amount = a formula pointing at that line's amount in the packet, or a typed
  value, whichever the map records for packet rows.
- Invoice number, dates and open balance stay blank, so the row reads as "in a
  packet" under the map's row-type rule.
- Place each row where the map says (by default next to the other rows for its
  contract line) and copy the formula columns from the row above.
- If a packet row for this project + contract line + period already exists, update
  it; never add a second.

If the layout has no packet-period column or no packet rows, skip this step, say
so, and note that the register will be updated at reconcile time.

Read the rows back: each must read as "in a packet", the register's in-packet
total must equal the packet's period total, and no project may now be over its
cap. A mismatch is a blocking issue.

---

## Step 4 — Draft the email

Draft (never send) an email to the configured accountant recipients (to and cc
exactly as configured):

- **Every line spelled out, in tables**, one table per invoice with the same
  columns as the packet, followed by the period total and the not-billing list.
  The email must be complete on its own: the accountant should be able to key
  every invoice without opening anything else.
- **Workbook as an attachment, when the packet format says so.** If user-context
  says the accountant cannot open shared-drive links, do not put a link in the
  email. Tell the user: "Download the workbook as Excel (File > Download >
  Microsoft Excel (.xlsx)) and attach it to this draft before sending." The
  connector cannot attach it for you; say so plainly.
- Otherwise use the configured format (email text / generated .xlsx / link).

---

## Step 4.5 — Independent check

Before asking for approval, have the cortex `verifier` agent check the packet
against the register and the time log. Step 1 validates the inputs; this step
checks that the packet says what the inputs say.

1. **List the claims.** One per invoice line: customer, project, product/service,
   quantity, rate, amount, and service period. Add one claim per invoice total, one
   for the period total, and one per "not billing this period" reason.
2. **Cite sources.** `time-log.csv` is a file; cite it by path and row. A register
   read through a connector (the project rows, the register rows, the unit-count
   rows used) is saved to a temporary file outside `<config-root>` and cited.
3. **Invoke `verifier`** with the claims and sources, and with the already-billed
   history (the register's invoice and packet rows, or the Billing Packets log) as
   reference material so anything already billed is caught. Do not pass your
   working or the Step 1 issue list.
4. **Arithmetic is not the verifier's job.** Recompute every amount (quantity ×
   rate), every invoice total, and the period total yourself and show the sums.
   Hours on an hourly line must equal the sum of the matching time-log rows; a unit
   quantity must equal the count of matching unit-count rows.
5. **Show the result at the top of the Step 5 draft**, next to the validation
   issues: the counts, then every `fail` and `unverifiable` line with the evidence.
   A failed line is blocked the same way a Step 1 issue blocks a line.
6. **Do not silently fix.** A correction is the user's call; after it, re-check the
   changed lines.
7. **If cortex is not installed or the verifier fails,** print "Not independently
   checked: <reason>" at the top of the draft. Never state or imply it was checked.

Delete any temporary files when the step is done. A clean check does not approve the
send: Step 5 still requires explicit approval.

---

## Step 5 — Confirm and finalize

Show the full draft (validation issues, the Step 4.5 result, packet, not-billing
list, email). The email stays a draft; the user sends it, or approves sending
explicitly.

**Only after the user confirms the packet was sent:**

- **Stamp the source tracker.** For each unit-count source in user-context that
  names a field to stamp (for example an "invoiced on" date), set it to the send
  date on exactly the units in this packet — no others. Preview the record list
  first. This is what stops the same unit being billed next month. It is the only
  write this command makes outside the register and the time log.
- **Mark time-log rows** `invoiced = true` for the hours billed. This is the only
  place `/invoices` mutates existing time-log rows.
- **Local files only:** write the Billing Packets record (period, projects, total,
  date sent, status `sent`).

No separate packets table is written for a Google Sheets workbook: the register's
packet rows are the record. Never write to a retired backend.

If the packet is not sent, leave the source tracker and the time log untouched. The
month tab and packet rows stay as a draft that a re-run updates in place.

---

## Reconcile mode — `/invoices --reconcile`

Run after the accountant has issued the invoices (and any time to refresh balances).
Requires an accounting connector; read-only against it. Google Sheets workbook
backend; every column below is found through the layout map.

1. **Pull invoices** from the accounting system for every customer on the
   projects tab: number, date, due date, customer/project, lines, total, open
   balance.
2. **Match packet rows.** For each packet row in the register, find the invoice
   that carries it (same customer and project, issued for that packet period, line
   matching the contract line and amount). Show the proposed matches before
   writing. On confirmation, for each matched row: **replace an amount formula
   with the invoiced amount as a value**, and fill the invoice number, invoice
   date, due date and open balance (whichever of these the layout has). The row
   is now an invoice row.
   - One invoice may cover several register rows. Unpaid: each row's open balance
     is its own amount. Paid in full: zero. Partly paid: ask how to allocate; never
     guess.
   - If the invoiced amount differs from the packet amount, show both and ask
     before writing.
3. **Refresh open balances** on every invoice row that is not yet paid.
4. **Update the "data as of" cell**, if the map names one, with today's date and
   the source.
5. **Report**, without changing anything:
   - accounting-system invoices with no matching register row
   - packet rows with no invoice yet
   - duplicates: an invoice number whose register rows sum to more than the
     invoice total, the same billing event on two rows, or one packet row matching
     two invoices

Never type into a formula column; paid, status and remaining amounts recompute.

---

## Behavior rules

- **Never double-bill.** Anything with an invoice row or a packet row, any
  `invoiced = true` time, and any unit already stamped is excluded.
- **Validate before drafting, not after.** Issues surface at the top.
- **Every invoice line traces to a register row** (a register-tab row in a
  workbook; a Line Item in local files). No line is invented from the time log or a tracker
  alone — a missing register row is a validation issue, not a silent invoice line.
- **Drafts only.** Never send email without explicit approval.
- **One source of truth.** Edit the configured workbook in place; never recreate
  it, copy it, or keep a parallel register.
- **The user's layout, not ours.** Tabs, columns, row types and the packet format
  come from the layout map in user-context. Never assume a layout, add a column,
  or restructure a tab unasked.
- **Idempotent.** Re-running for a period updates the same month tab and packet
  rows and reports "nothing new to bill" for lines already covered.

## Out of scope

- Transaction coding, payment collection, sending invoices to clients — those stay
  with the accountant and the accounting system.
- Writing to the accounting system. It is read-only here.

## Legacy path — client-facing invoice documents

When enabled (`--legacy-documents` or the user-context setting), also run the
pre-register workflow: group time-log rows by client, apply each client's billing
model from `## Clients and billing`, and hand off to `anthropic-skills:invoice`
(or output structured markdown inline) using
`references/templates/invoice-template.md`. This produces client-facing invoice
documents, not an accountant packet, and does not touch the billing register. Off
by default.
