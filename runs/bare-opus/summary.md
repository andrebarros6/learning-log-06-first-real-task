<!-- Claude Code's closing message, verbatim. Models: claude-haiku-5-5, claude-opus-5-5. Turns: 19. Cost estimate: $0.48 -->

The overdue report now has a late fee column and an "Owed" column (amount plus fee), with totals for both. All 32 tests pass. Here's last Friday's report (27 November) with the change:

```
Invoice        Café              Due          Days over      Amount  Late fee        Owed
LUM-2026-0146  Estação           2026-10-14          44     €264.00               €264.00
LUM-2026-0150  Café Ponte        2026-10-21          37     €184.00     €3.68     €187.68
LUM-2026-0161  Café Ponte        2026-10-28          30     €206.00     €4.12     €210.12
...
16 invoices                                               €2,373.00     €7.80   €2,380.80
```

**How it works.** The fee is 2% of the invoice total, which includes delivery and excludes VAT. It's charged once and doesn't grow over time, and it's rounded to the nearest cent. The calculation is `late_fee()` in `lume/invoicing.py`, and the settings are constants at the top of that file. I added tests for when the fee starts, paid invoices, rounding, and the date cut-off.

**Two decisions for you and Inês.** The terms leave both open, and both change last Friday's numbers:

1. **Is the fee charged on day 30 itself?** The terms say "still unpaid 30 days after its due date", and I read that as charging it on day 30. So LUM-2026-0161 (Café Ponte, exactly 30 days over) gets €4.12. If the fee should only start on day 31, the same way the due date itself still counts as on time, that's a one-line change.
2. **Do older invoices get the fee?** I only charge it on invoices dated 1 October or later, because earlier orders were placed before the October terms existed. That's why LUM-2026-0146 (Estação, dated 30 September, 44 days over) shows no fee. If the earlier terms also had a late fee, I'll remove the cut-off and Estação would owe €5.28.

It would be worth checking both against what Inês has been working out on her phone.

I haven't committed anything. The backlog item is still unticked because the backlog says to tick items when they're merged.
