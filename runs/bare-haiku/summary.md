<!-- Claude Code's closing message, verbatim. Models: claude-haiku-5-5. Turns: 18. Cost estimate: $0.02 -->

The overdue report now shows the 2% late fee, so Inês can read it off the report instead of working it out by hand. All 33 tests pass.

On Friday 27 November the report shows three fees totalling €13.08:
- LUM-2026-0146, Estação: €5.28 on €264.00
- LUM-2026-0150, Café Ponte: €3.68 on €184.00
- LUM-2026-0161, Café Ponte: €4.12 on €206.00

The rule, in `lume/invoicing.py`:
- **When:** an unpaid invoice that is 30 or more days past its due date gets the fee. That matches the existing "days over" count, so 30 days over means the fee applies.
- **How much:** 2% of the invoice total (ex VAT, delivery included), rounded half up to the cent.
- **How often:** once per invoice, not every month.

In `lume/report.py` there is a new "Late fee" column at the end of each row, and the footer shows the total fees next to the invoice total. The existing columns are unchanged. Invoices under 30 days overdue show a blank fee.

Changes are in `lume/invoicing.py`, `lume/report.py`, and the two test files. I haven't committed anything, and I haven't ticked the BACKLOG item because it's meant to be ticked when merged.

Two things to confirm with you or Rui:
- **Old invoices:** the fee applies to every overdue invoice, including the July–September ones. The terms are dated October, but nothing says whether they apply to earlier invoices. If they shouldn't, the fee rule needs a cut-off date.
- **The 30-day boundary:** I read "30 days after its due date" as the fee starting on day 30, not day 31. If you meant day 31, change `LATE_FEE_AFTER_DAYS` in `lume/invoicing.py`.
