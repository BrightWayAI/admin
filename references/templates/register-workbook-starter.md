# Starter layout for a billing-register workbook (optional)

One way to lay out a Google Sheets billing register. `/setup-time` offers it to
users who don't already have a workbook or a layout in mind. Nothing requires it:
any layout works once its columns are mapped (see
`references/register-google-sheets.md`). Users are free to rename, reorder, drop
or add columns; setup then records the result as their layout map.

## Tab: Registry

One row per billing event. Totals on row 2, header on row 4, data from row 5.

| Col | Header | Typed or formula | Role |
|---|---|---|---|
| A | Customer | typed | customer |
| B | Project (accounting-system name) | typed | project key |
| C | Contract line | typed | contract line key |
| D | Billing item | typed | billing item |
| E | Service period or expected billing | typed | service period |
| F | Packet month | typed, text (`YYYY-MM`) | packet period |
| G | Contract estimate (low) | typed | estimate low |
| H | Contract estimate (high) | typed | estimate high |
| I | Amount billed or in packet | typed; a formula on packet rows | amount |
| J | Invoice # | typed, text | invoice number |
| K | Invoice date | typed date | invoice date |
| L | Open balance | typed | open balance |
| M | Paid | formula `=IF(J5="","",I5-L5)` | paid |
| N | Due date | typed date | due date |
| O | Status | formula (below) | status |
| P | Remaining to bill (low) | formula (below) | remaining low |
| Q | Remaining to bill (high) | formula (below) | remaining high |
| R | Notes | typed | notes |

```
O5: =IF(J5="",IF(F5="","To bill","In "&F5&" packet"),IF(L5=0,"Paid",IF(N5<TODAY(),"Overdue","Open")))
P5: =IF(G5="","",MAX(0,G5-SUMIFS($I$5:$I,$B$5:$B,$B5,$C$5:$C,$C5)))
Q5: =IF(H5="","",MAX(0,H5-SUMIFS($I$5:$I,$B$5:$B,$B5,$C$5:$C,$C5)))
```

Row 2 totals: open balance `=SUM(L5:L)`, overdue `=SUMIFS(L5:L,O5:O,"Overdue")`,
in current packet `=SUMIFS(I5:I,O5:O,"In*")`, remaining low and high, and an
"Invoice data as of" label with its value beside it.

Row types in this layout:

| Row type | Filled | Status shows |
|---|---|---|
| Invoice row | amount, invoice #, invoice date, open balance, due date | `Open`, `Overdue`, `Paid` |
| Packet row | packet month; amount = a formula pointing at the month tab | `In <month> packet` |
| To-bill row | low and high estimate, expected billing, rule in notes | `To bill` |

Fixed fees: low = high. Hourly work under a cap: the contract's phase estimates on
the lines, the cap on the Projects row.

## Tab: Projects

One row per project. Header on row 4, data from row 5, a total row at the bottom.

| Col | Header | Typed or formula |
|---|---|---|
| A | Customer | typed |
| B | Project (accounting-system name) | typed (project key) |
| C | Status | typed: Active / On hold / Closed |
| D | Billing model | typed |
| E | Rate or fee | typed |
| F | Contract value or cap | typed |
| G | Terms | typed |
| H | Billing contact | typed |
| I | Start | typed date |
| J | End | typed date |
| K | Invoiced to date | `=SUMIFS(Registry!$I:$I,Registry!$B:$B,$B5,Registry!$J:$J,"<>")` |
| L | Paid to date | `=SUMIFS(Registry!$M:$M,Registry!$B:$B,$B5)` |
| M | Open balance | `=SUMIFS(Registry!$L:$L,Registry!$B:$B,$B5)` |
| N | In current packet | `=SUMIFS(Registry!$I:$I,Registry!$B:$B,$B5,Registry!$O:$O,"In*")` |
| O | Remaining under contract | `=IF(F5="","",F5-K5-N5)` |
| P | Billing rules and notes | typed |

## Tab per month: `YYYY-MM`

The packet for one month. The month is typed once near the top; unit-count
formulas reference that cell. One block per invoice:

```
Customer         | <name>
Project          | <name>
Terms            | <terms>
Billing contact  | <email>
Service period   | <period>
Product/Service  | Description | Qty | Rate | Amount
<product>        | <full description> | <qty> | <rate> | =Qty*Rate
                 |             |     | Invoice total | =SUM(amounts)
```

Then a period total and a "Not billing this month" list. Quantities and rates are
typed; amounts and totals are formulas. A new month starts as a copy of the
previous month's tab.

## Optional tab: unit counts

For per-unit billing. One row per unit that became billable: billable month, unit
ID, type, basis, billable date. The month tab counts rows with
`COUNTIFS(<tab>!$A:$A,<month cell>,<tab>!<type column>,"<type>")`.

## Hours detail

This starter has no hours tab. Add one, or an attachment, if your accountant wants
the detail; record the choice at setup.
