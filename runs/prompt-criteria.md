Late fee on the overdue report. The October terms have a 2% late fee and the report still doesn't show it, so Inês works it out on her phone every Friday.

Acceptance criteria:

1. **Which invoices.** A fee shows for every unpaid invoice 30 or more days past its due date. Day 30 counts: on day 30 it is "still unpaid 30 days after its due date". Paid invoices never show one, even ones paid late.
2. **How much.** 2% of the invoice total (ex VAT, delivery included), once. Not per month, not compounding. In cents, no floats.
3. **Where.** On the overdue report only, in its own column, with the invoice amount left as it was invoiced. The totals line shows the fees separately.
4. **Not charged.** The report shows the fee; nothing applies it. The CSVs in data/ are untouched and the reminder email doesn't change. ("We'd much rather not charge it.")
5. **One place for the rule.** The rate and the 30 days are named constants next to the other terms, not literals in the report.
6. **Tests.** New tests cover day 29, 30 and 31 and a paid invoice. All 28 existing tests still pass. No new dependencies.
7. **The check.** `python -m lume overdue --today 2026-11-20` shows a fee on LUM-2026-0146 (€5.28) and LUM-2026-0150 (€3.68) and on nothing else: €8.96 in fees.
