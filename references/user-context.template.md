# admin user context (TEMPLATE)

_Run `/setup-time` to generate your real `<config-root>/plugins/admin.user-context.md` (gitignored)._

_Last updated: [filled by setup]_

## Clients and billing
[Per active client]

### [Client name]
- **Domains:** [comma-separated, for attendee matching]
- **Project tag:** [e.g., [ACME] prefix in event titles]
- **Billing model:** [hourly / retainer / flat-fee project]
- **Hourly rate:** $[/hr] (if hourly or overage)
- **Retainer:** $[/month] with [N] hrs cap (if retainer)
- **Flat fee total:** $[amount] over [duration] (if project)
- **Billing schedule:** [monthly / milestone / 50-50 / 100%]
- **Active period:** [start date – end date or open-ended]
- **Status:** [active / on-hold / closed]
- **Billing contact:** [name, email, address]

## Categories
- client-work
- internal
- bizdev
- learning
- personal
[+ user-customizable]

## Calendar tagging conventions
- **Method(s) used:** [domain matching / title prefix / color / description tag / combination]
- **Per-client mappings:** [how to map each client]

## Block rules
- **Rounding:** [15 min / 30 min / actual]
- **Prep/recap padding:** [enabled? minutes]

## Invoice preferences
- **Template:** references/templates/invoice-template.md
- **Net terms:** [net 0 / 7 / 14 / 30]
- **Numbering format:** [e.g., INV-2026-001]
- **Starting number:** ...
- **Tax:** [rate, basis, jurisdictions]
- **Delivery method:** [email / portal / Drive]
- **From address:** [or "from identity"]
- **Payment instructions:** [Stripe link / wire / ACH / check]

## Time-log location
- **File:** [default `<config-root>/time-log.csv`]

## Billing register
- **Backend:** [local files (default) / Google Sheets workbook]
- **Location:** [`<config-root>/plugins/admin-register/` (default for local) / spreadsheet name + Drive location]
- **Spreadsheet ID:** [Google Sheets only — stored here only, never in plugin code]
- **Retired:** [a previous register backend that must never be read or written, e.g. an old Airtable base — name and ID for reference only]
- **Accounting connector:** [none / QuickBooks / other — used by `/seed-register`]
- **Contract location:** [path or Drive location `/seed-register` reads signed contracts from]

### Workbook layout
[Google Sheets only. Your layout, captured by `/setup-time`. Roles are listed in `references/register-google-sheets.md`; leave out any you don't use.]
- **Register tab:** [tab name] — header row [n], data from row [n]
  - Columns: [role → column letter and header, typed / formula, text?] e.g. project key → B "Project"; amount → F "Amount" (typed); invoice number → G "Invoice #" (typed, text); status → J "Status" (formula)
  - Row types: [how you tell invoiced / in a packet / still to bill apart — e.g. "invoice number filled = invoiced; packet period filled and no invoice number = in a packet; neither = to bill", or a status column and its values]
  - Packet-row amount: [formula pointing at the packet / typed value]
  - New rows go: [next to the same contract line / at the end]
  - "Data as of" cell: [cell, or none]
- **Projects tab:** [tab name] — header row [n], data from row [n], total row [yes / no]
  - Columns: [role → column letter and header, typed / formula]
  - Active means: [status value]
- **Packet:** [a tab per period named <pattern> / a separate file / email only]
  - Block format: [fields that head each invoice · line columns · where totals go · which cells are formulas]
  - Period label cell: [cell, if formulas depend on it]
  - New period starts as a copy of the previous one: [yes / no]
  - Hours detail: [none / tab / attachment]
- **Unit-count tabs:** [optional — per tab: name, project it serves, columns, source (system, base, tables), rule for a billable unit, field to stamp when the packet is sent]
- **Features off:** [anything your layout doesn't support, e.g. "no estimate columns → no remaining-to-bill"]

## Billing packet / accountant handoff
- **Accountant recipients — to:** [name, email]
- **Accountant recipients — cc:** [names, emails]
- **Packet format:** [email text / .xlsx attachment / shared register view — default email + .xlsx. Note here if the accountant cannot open shared-drive links, so the workbook goes as a downloaded .xlsx attachment]
- **Prep day:** [day of month to prepare the packet, e.g. 1st]
- **Send day:** [day of month to send, e.g. 3rd — gives time to review before sending]
- **Legacy invoice documents:** [on / off — default off; when on, `/invoices` also produces the old client-facing invoice documents via `references/templates/invoice-template.md`]
