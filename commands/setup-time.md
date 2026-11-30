---
description: Admin. Configure time-tracking for your billing models, calendar tagging conventions, the billing register backend (a Google Sheets workbook or local files) and the accountant handoff. Captures clients with rates, categories, rounding rules, and — for a workbook register — your own layout: which tabs and columns you use, your packet format, and what detail your accountant gets. Re-run anytime to add or update clients.
---

# /setup-time

Short interview that captures what time-tracking needs to classify your calendar correctly and bill correctly.

---

## Step 0 — Resolve plugin config root

Resolve explicit override → `CORTEX_CONFIG_ROOT` → `~/.cortex/config-root` →
legacy pointer → default. Request access only to the resolved directory. If no root
has been intentionally configured, route to Cortex setup instead of creating a
plugin-specific pointer.

### Read shared identity

Read `<config-root>/memory/me/identity.md`. If populated, pre-fill company name, your name (for invoices), time zone, primary calendar. If missing, offer `/setup-identity` first or proceed inline.

For the rest of this document, **`<config-root>`** refers to the resolved path. This plugin's config file lives at **`<config-root>/plugins/admin.user-context.md`** and the time log at **`<config-root>/time-log.csv`**.

---

## Step 1 — Check existing config

Read `<config-root>/plugins/admin.user-context.md`. Populated → ask whether to update or restart. Missing → fresh interview.

If `<config-root>/plugins/clients.user-context.md` has populated engagements, offer:
> "I see active engagements in the clients plugin: [list]. Want to import those as billing-tracked clients? I'll just need rates and billing models for each."

If yes → use the clients plugin data as the client list, ask for billing models per client. If no → capture clients fresh in Section 2.

---

## Step 2 — Clients and billing models

For each active client, capture:

- **Client name** (matches the name in your CRM and the clients plugin config)
- **Client domain(s)** (for attendee-domain matching, e.g., `acme.com`)
- **Project tag** in calendar (e.g., `[ACME]` prefix in event titles, or a project name)
- **Billing model** — pick one:
  - **Hourly** → ask: hourly rate ($/hr); rounding (15 min / 30 min / actual)
  - **Retainer** → monthly amount; included hours cap (if any); overage rate ($/hr); cap behavior (warn / hard-stop / auto-bill overage)
  - **Flat-fee project** → total contract value; billing schedule (monthly / milestone / 50-50 / 100% upfront / 100% on completion)
- **Active period** (start date / end date or "open-ended")
- **Status** (active / on-hold / closed)
- **Billing contact** (email + name + address for invoices)

Repeat per client. Walk through one at a time — don't bulk-ask.

---

## Step 3 — Categories

Default categories for the time-log:
- `client-work` (billable client engagement)
- `internal` (team meetings, admin)
- `bizdev` (outreach, networking, prospecting)
- `learning` (research, courses, reading)
- `personal` (slipped into work calendar)

Ask: any custom categories? Anything you want to add or rename? (Some users add `creative` for content production, `mentoring` for advisory time, etc.)

---

## Step 4 — Calendar tagging conventions

How do you mark events in your calendar today? Pick what applies:

- **Attendee domain matching** — Acme employees email from `@acme.com` → I match those emails to the Acme Corp client
- **Title prefix** — `[ACME] Discovery call` → I match `[ACME]` to the Acme Corp client
- **Calendar color** — yellow = client A, blue = client B, etc.
- **Description tag** — first line of description has `client: acme`
- **Combination** — most users use 2 of these

Capture which method(s) apply per client.

---

## Step 5 — Default block rounding and prep/recap padding

- **Rounding rule** — round each event to nearest: 15 min / 30 min / actual minutes (default 15)
- **Prep/recap padding for client calls** — automatic add for prep time before and recap after a meeting (default: 0 min — disabled). If enabled, specify minutes (e.g., 15 min prep + 15 min recap).

Note: padding is opinionated. Some clients accept it, others don't. Default off.

---

## Step 6 — Invoice preferences

- **Invoice template** — immutable default at `references/templates/invoice-template.md`; customized copies live at `<config-root>/plugins/admin/templates/invoice-template.md`
- **Net terms** — net 0 (due on receipt) / net 7 / net 14 / net 30 (default net 14)
- **Invoice numbering** — start number, format (e.g., `INV-2026-001`, `BWA-25-04`, etc.)
- **Tax** — do you charge sales tax / GST / VAT? If yes: rate and basis
- **Delivery method** — email / client portal / Drive folder upload
- **From address** — your billing address (or "from identity" if `<config-root>/memory/me/identity.md` has it)
- **Payment instructions** — Stripe link / wire / check / ACH details

---

## Step 7 — Time-log location

- **File path** (default `<config-root>/time-log.csv`) — anywhere you want, but keep it stable so the schema stays consistent

---

## Step 7.5 — Billing register and accountant handoff

This is what lets `/invoices` produce an accountant packet instead of
client-facing invoice documents. Ask:

- **Register backend** — one of:
  - **Local files** (default, under `<config-root>/plugins/admin-register/`)
  - **Google Sheets workbook** — a spreadsheet that is the register and, if the
    user wants, also the packet the accountant receives. **The user decides the
    layout.** Ask which applies:
    1. **"I already have a workbook."** Ask for it by name or link and resolve it
       through the connector. Read its tabs and header rows (read-only) and
       propose a layout map by matching headers to the roles in
       `references/register-google-sheets.md`. Walk the map with the user one tab
       at a time; they confirm or correct every role, say which columns are
       formulas and which are stored as text, and how they tell row types apart.
       Do not change the sheet to fit the plugin. For a role with no column, say
       which feature will be off and ask whether they want to add a column
       themselves, have it added (previewed, confirmed), or leave it.
    2. **"Set one up for me."** Show the starter layout in
       `references/templates/register-workbook-starter.md` and ask what to rename,
       drop, reorder or add before anything is created. Create the workbook only
       after they approve the final layout, in the location they choose.
    3. **"I'll describe what I want."** Capture their tabs and columns from
       scratch, then create it on approval.

    Then ask the format questions, without assuming answers:
    - **Packet**: a tab per period in the workbook (naming pattern?), a separate
      file, or the email only; what heads each invoice block, which line columns,
      where totals go; does a new period start as a copy of the last one?
    - **Hours detail** for hourly lines: none, a tab, or an attachment.
    - **Estimates**: one column or a low/high range, or none.
    - **Where new register rows go**: next to their contract line, or at the end.
    - **Unit-count tabs** (per-unit billing only): tab, the project it serves,
      its columns, where rows come from (system, base or file, tables), the rule
      that makes a unit billable, and the field to stamp once a packet is sent.

    Record in user-context: the **spreadsheet ID**, name and Drive location, and
    the whole map under `### Workbook layout`. The ID and layout are stored in
    user-context only, never in plugin content. Re-running setup re-reads the
    headers and offers to update the map if the workbook has changed.
  - Airtable as a register backend was deprecated in 0.7.0 and is not offered.
    If the existing config names one, ask what replaces it and record the old
    base as **Retired** (name and ID kept for reference; never read or written
    again). Do not delete the base.
- **Accounting connector** — none, or which one (QuickBooks first; others can be
  added later) — used by `/seed-register`
- **Contract location** — where signed contracts live, for `/seed-register` and
  `/setup-notice`
- **Accountant recipients** — to / cc, for the packet handoff email
- **Packet format** — email text / .xlsx attachment / shared register view
  (default email + .xlsx). Ask whether the accountant can open shared-drive
  links; if not, record "attach the workbook as .xlsx, no links" so `/invoices`
  tells you to download and attach it.
- **Prep day** — day of month to prepare the packet (default: 1st)
- **Send day** — day of month to send, after review (default: 3rd)
- **Legacy invoice documents** — on/off (default off). Only turn on if the user
  still wants `/invoices` to also produce client-facing invoice documents via
  `references/templates/invoice-template.md`.

If a register backend is chosen, mention: "Run `/seed-register` next to pull your
existing customers, projects, and product/service catalog instead of entering
everything by hand."

See `references/register-schema.md` for the backends and the local-file entities,
`references/register-google-sheets.md` for how a workbook is mapped, and
`references/templates/register-workbook-starter.md` for the optional starter
layout.

---

## Step 8 — Write the config

Populate `<config-root>/plugins/admin.user-context.md` with everything captured. Use the `references/user-context.template.md` structure.

---

## Step 9 — Confirm and offer next step

Summarize. Offer:

> "Setup done. Try `/track-time` for yesterday — see how the classification goes. If you configured a billing register, run `/seed-register` to bootstrap it from your accounting system and contracts. Refine setup later if anything's off."

If a register backend was configured, also offer to register a schedule through
`ops:register-schedules` using the prep/send days just captured (skip if `ops`
isn't installed, or the user declines).

---

## Behavior rules

- One section at a time. Don't flood.
- Capture clients one at a time — important to get the rates right.
- Idempotent. Re-running adds new clients or updates existing ones.
- If the clients plugin is configured, prefer importing client data from there to avoid drift.
