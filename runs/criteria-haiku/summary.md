<!-- Claude Code's closing message, verbatim. Models: claude-haiku-5-5. Turns: 28. Cost estimate: $0.02 -->

The overdue report now shows a 2% late fee in its own column, and the check gives exactly what you specified. `python -m lume overdue --today 2026-11-20` shows fees on LUM-2026-0146 (€5.28) and LUM-2026-0150 (€3.68) and nothing else, with €8.96 on the totals line. The suite passes: the 28 original tests plus 7 new ones, 35 in all.

What changed:
- **Rule** (`lume/invoicing.py`): `LATE_FEE_AFTER_DAYS = 30` and `LATE_FEE_PERCENT = 2` sit next to `PAYMENT_DAYS`. A new `late_fee()` returns the fee in cents, once, and only for unpaid invoices at 30 or more days past due.
- **Report** (`lume/report.py`): a "Late fee" column after Amount. Rows with no fee show `-`. The totals line shows the invoice total and the fees total under their columns.
- **Tests**: day 29 gives no fee, day 30 gives one, day 31 still gives the same single fee, a paid invoice gives none, plus rounding and a report test.

Choices I made that you didn't specify:
- **Rounding**: half up to the cent, so €20.50 becomes 21 cents. The CSVs don't hit a case that needs it.
- **Credits**: a negative total (the `fmt` docstring mentions credits) gets no fee, so a credit can't produce a negative one.

Not touched: the CSVs in `data/`, the reminder email, and `docs/wholesale-terms.md`. Nothing is committed. Git warned about CRLF line endings on the four edited files; that is a line-ending notice and I didn't change any endings.
