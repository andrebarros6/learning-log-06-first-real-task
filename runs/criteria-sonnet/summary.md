<!-- Claude Code's closing message, verbatim. Models: claude-haiku-5-5, claude-sonnet-5-5. Turns: 7. Cost estimate: $0.24 -->

The overdue report now has a **Late fee** column, with the fees totalled separately from the invoice amounts. All 37 tests pass: the 28 existing ones and 9 new ones.

`python -m lume overdue --today 2026-11-20`:

```
Invoice        Café              Due          Days over      Amount  Late fee
-----------------------------------------------------------------------------
LUM-2026-0146  Estação           2026-10-14          37     €264.00     €5.28
LUM-2026-0150  Café Ponte        2026-10-21          30     €184.00     €3.68
LUM-2026-0161  Café Ponte        2026-10-28          23     €206.00
LUM-2026-0174  Miradouro         2026-11-04          16     €118.00
LUM-2026-0194  Café Ponte        2026-11-18           2     €210.00
LUM-2026-0196  Miradouro         2026-11-18           2     €124.00
LUM-2026-0201  Grão Fino         2026-11-18           2      €81.00
-----------------------------------------------------------------------------
7 invoices                                                €1,187.00     €8.96
```

| Criterion | Result |
|---|---|
| 1. Which invoices | Unpaid invoices get a fee from day 30. Paid ones never do, even if paid late. |
| 2. How much | 2% of the invoice total, once, in integer cents. |
| 3. Where | Its own column on the overdue report. Invoice amounts are unchanged. |
| 4. Not charged | The fee is only calculated for display. `data/` and the reminder email code are unchanged. |
| 5. One place for the rule | `LATE_FEE_PERCENT` and `LATE_FEE_AFTER_DAYS` are in `lume/invoicing.py`, next to the other terms. |
| 6. Tests | Cover day 29, 30 and 31 and a paid invoice, plus charging only once, rounding and the report columns. No new dependencies. |
| 7. The check | Fees on 0146 (€5.28) and 0150 (€3.68) only, €8.96 in total. |

- **Rounding:** neither the terms nor your criteria say what to do with half a cent, so I round it up (€2.465 becomes €2.47). Whole-euro totals, like those in the report above, never need rounding. If you'd rather round in the café's favour, it's a one-line change.
- **Today's report:** run for 29 November, it also shows €4.12 on LUM-2026-0161 (Café Ponte, 32 days over), for €13.08 in fees altogether.

The changes are not committed, and I left the backlog item unticked since it says to tick when merged.
