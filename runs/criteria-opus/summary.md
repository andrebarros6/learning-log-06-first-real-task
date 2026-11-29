<!-- Claude Code's closing message, verbatim. Models: claude-haiku-5-5, claude-opus-5-5. Turns: 14. Cost estimate: $0.49 -->

The overdue report now has a late fee column. All 35 tests pass: the 28 existing ones and 7 new ones. Nothing is committed yet.

**The check** (`python -m lume overdue --today 2026-11-20`):
```
Invoice        Café              Due          Days over      Amount   Late fee
------------------------------------------------------------------------------
LUM-2026-0146  Estação           2026-10-14          37     €264.00      €5.28
LUM-2026-0150  Café Ponte        2026-10-21          30     €184.00      €3.68
LUM-2026-0161  Café Ponte        2026-10-28          23     €206.00
...
7 invoices                                                €1,187.00      €8.96
```
Only those two invoices get a fee, €8.96 in total. The Amount column and the €1,187.00 total are unchanged.

**What changed:**
- **The rule:** `LATE_FEE_PERCENT = 2` and `LATE_FEE_AFTER_DAYS = 30` sit next to `PAYMENT_DAYS` and the delivery terms in `lume/invoicing.py`. A new `late_fee(inv, today)` there returns cents. It is 0 if the invoice is paid or less than 30 days past its due date, and otherwise 2% of the total, charged once.
- **The report:** `lume/report.py` adds a "Late fee" column, blank when there's no fee, and puts the fee total on the totals line. It also trims trailing spaces from the lines, which is what made blank fee cells work.
- **Not charged:** the CSVs, `store.py` and the reminder email are untouched. The fee exists only in the report.
- **Tests:** day 29 gives no fee, day 30 gives €3.68, and day 31 gives the same €3.68. An invoice paid late gets no fee, and the fee stays the same months later. There are also tests for the report layout, for whole cents, and that the reminder email never mentions a fee. No new dependencies.

**Decision for you:** when 2% isn't a whole number of cents, I round half a cent up (€123.25 → €2.47). It doesn't affect any invoice in the books today, because every total is in whole euros and 2% of whole euros is always whole cents. The terms don't say how to round, so change it if you'd rather round down.

I haven't ticked the backlog item, since Rui's note says to tick when it's merged.
