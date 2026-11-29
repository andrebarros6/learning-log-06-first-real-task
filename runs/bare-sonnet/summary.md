<!-- Claude Code's closing message, verbatim. Models: claude-haiku-5-5, claude-sonnet-5-5. Turns: 15. Cost estimate: $0.27 -->

The overdue report now has **Late fee** and **To pay** columns, with totals, so Inês doesn't need to work the fee out on a phone. All 33 tests pass, including 5 new ones.

On today's data (29 November):

| Invoice | Café | Days over | Amount | Late fee | To pay |
|---|---|---|---|---|---|
| LUM-2026-0146 | Estação | 46 | €264.00 | €5.28 | €269.28 |
| LUM-2026-0150 | Café Ponte | 39 | €184.00 | €3.68 | €187.68 |
| LUM-2026-0161 | Café Ponte | 32 | €206.00 | €4.12 | €210.12 |

The other 13 overdue invoices have no fee yet. Fees total €13.08, making €2,386.08 to pay across all 16.

**Check before charging Estação:** LUM-2026-0146 is dated 30 September, and the terms are dated October 2026. They say the fee applies to "any invoice" but give no start date, so I applied it to this one too. If the fee was new in October and only covers invoices from then on, the €5.28 shouldn't be charged; tell me the cut-off date and I'll add it. The same question affects LUM-2026-0115 (Café Ponte, 16 September), paid 33 days after its due date. It isn't on the report because it's paid.

How I read the rest of the rule:
- **When it starts:** from day 31 past the due date. On day 30 there's no fee yet. If Inês has been counting day 30, this differs by one day; LUM-2026-0161 was at exactly 30 on Friday the 27th.
- **How much:** 2% of the invoice total, including any delivery charge, charged once rather than monthly. Half a cent rounds up.
- **Where it shows:** only on the overdue report. Reminder emails and the CSVs are unchanged.

The changes are in `lume/invoicing.py`, `lume/report.py` and the two matching test files. They aren't committed, and I left the backlog item unticked since it's ticked on merge.
