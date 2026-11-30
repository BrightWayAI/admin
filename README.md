# Admin

Calendar-driven time tracking and month-end billing packets for solo consultants and small agencies.

The pain: you do the work, your calendar reflects it, and then you either spend an hour at month-end manually reconstructing billable time, or you forget and undercount. This plugin closes the loop. Pull calendar daily/weekly, classify by client, log to a simple file, and hand your accountant a complete, checked billing packet at month-end.

## What it does

1. **`/track-time`** (daily or weekly) — pulls calendar events, classifies each as billable / non-billable / unknown by client, prompts for confirmation, and logs to `<config-root>/time-log.csv` by default.
2. **`/invoices`** (monthly) — builds a billing packet for your accountant or bookkeeper, not client-facing invoices. It reads the billing register, works out what bills this period from the contract lines still to bill, and checks first: nothing already billed, nothing over a contract cap, no invoice in your accounting system that the register doesn't know about. It writes the packet (one block per invoice, every line spelled out), records each line in the register, and drafts the handoff email. Nothing is sent until you approve. The packet is checked against the register and time log by the cortex `verifier` agent; a failed line is blocked and shown with the evidence. `/invoices --reconcile` runs after your accountant has issued the invoices: it pulls invoice numbers, dates and open balances back into the register and reports anything unmatched or duplicated. Client-facing invoice documents are still available with `--legacy-documents`. (`/generate-invoices` is a deprecated alias.)
3. **`/seed-register`** (once, or to refresh) — builds or refreshes the billing register from your accounting system (customers, projects, invoices) and your signed contracts, without duplicating rows that are already there.
4. **`/setup-notice`** (per new client or project) — adds the project to the billing register from the signed contract, with one to-bill line per contract line (each phase, milestone or fee), produces a setup sheet for your accountant, and drafts the handoff email. Never sends. A contract change updates the same rows. The clients plugin's `/project-setup` runs the same logic as a required step at kickoff.

## The billing register

One place that says what each contract allows, what has been invoiced and paid, what is in this month's packet, and what is left to bill. Two backends:

- **Google Sheets workbook** — a spreadsheet that is the register and, if you like, also the packet your accountant receives. **You choose the layout**: your tabs, your columns, your packet format, and how much detail your accountant gets. `/setup-time` reads an existing workbook and maps it with you, or builds one from an optional starter layout that you can change first. See [`references/register-google-sheets.md`](references/register-google-sheets.md) and the [starter layout](references/templates/register-workbook-starter.md). The workbook is edited in place and never recreated.
- **Local files** — CSVs under `<config-root>/plugins/admin-register/`.

Airtable as a register backend was deprecated in 0.7.0. The spreadsheet ID, tab names and all billing data live in your own settings and workbook, never in this repo.

## Install

Recommended: via the [BrightWayAI marketplace](https://github.com/BrightWayAI/nucleus).

```
/plugin marketplace add BrightWayAI/nucleus
/plugin install admin@nucleus
```

## First-time setup

Run `/setup-time`. The interview captures:

- **Clients and billing models** — for each active client: hourly rate / retainer / project flat fee
- **Categories** — billable client work, internal time, business development, learning, etc.
- **Calendar tagging conventions** — how you mark events as billable in your calendar (attendee domain matching / event title prefix / project tag)
- **Default block rounding** — round to 15 min, 30 min, or actual
- **Invoice preferences** — template, due-on-receipt vs net-30, where to deliver (email / portal / Drive folder)
- **Billing register and accountant handoff** — the backend (for a Google Sheets workbook: the spreadsheet and its tab names), accounting connector, contract location, accountant recipients and packet format

Saved to `<config-root>/plugins/admin.user-context.md`.

## Companion plugins

- **the clients plugin** — provides engagement data (client name, contract value, deliverables, start/end dates). When configured, Admin imports billing context rather than re-asking.
- **`cortex`** — captures time-related observations ("Acme calls always run 15 min over") into memory.
- **`growth`** — pipeline-analyst can surface deal value alongside billable time for a "where am I making money vs. spending time" view; if not installed, note "Growth not installed; pipeline analysis skipped."
- **Anthropic skills (`invoice`, `docx`)** — used only by `/invoices --legacy-documents` for client-facing invoice documents.

Works without companions, but the integrations make billing more accurate.

## What's inside

```
.claude-plugin/plugin.json
commands/
  track-time.md             Daily/weekly calendar → time-log
  invoices.md               Monthly register + time-log → billing packet; --reconcile
  seed-register.md          Build or refresh the billing register from accounting + contracts
  setup-notice.md           New client/project setup notice for the accountant
  generate-invoices.md      Deprecated alias → /invoices
  setup-time.md             Interview
skills/
  <one per command>/SKILL.md  Fires the matching command from plain language
  setup/SKILL.md            Auto-fires on setup phrases
references/
  user-context.template.md  Structure (committed)
  register-schema.md        Register backends and the local-file format
  register-google-sheets.md How a Google Sheets register is mapped, and its write rules
  setup-notice-generation.md  How setup notices are built
  time-log-schema.md        Documentation of the time-log file format
  templates/
    invoice-template.md     Immutable starter invoice template
    register-workbook-starter.md  Optional starter layout for a workbook register
```

## The time-log file

Lives at `<config-root>/time-log.csv` by default (configurable in setup). Plain CSV for portability:

```csv
date,start,end,duration_min,client,project,category,billable,description,invoiced
2026-05-08,09:00,10:30,90,Acme Corp,AI Op Model,client-work,true,"Stakeholder interview with COO",false
2026-05-08,10:30,11:00,30,Acme Corp,AI Op Model,client-work,true,"Synthesis notes from interview",false
2026-05-08,11:00,11:30,30,Internal,BD,bizdev,false,"LinkedIn outreach batch",false
```

Hand-editable. Backup-friendly. Works offline. The plugin reads + appends; never destroys.

<!-- OPENAI-SUPPORT:START -->
## ChatGPT and Codex

Admin ships as a native OpenAI plugin as well as a Claude plugin. In
ChatGPT desktop Local Work, enable **Admin** and ask naturally or mention
`@Admin`. In Codex, use natural language or the namespaced skills exposed
by the plugin. Claude slash-command names in this README remain workflow aliases.

All hosts resolve the same `<config-root>` used by Cortex, so Claude, ChatGPT desktop,
and Codex can share identity, voice, memory, and per-plugin settings without copying
them. The installed plugin directory is read-only at runtime. See
[`references/openai-portability.md`](references/openai-portability.md) for capability
mapping, connector checks, permissions, and honest degraded behavior.

Import the full catalog from
[`BrightWayAI/nucleus`](https://github.com/BrightWayAI/nucleus); Nucleus is the master
marketplace, while each plugin remains independently installable.
<!-- OPENAI-SUPPORT:END -->


## License

MIT.
