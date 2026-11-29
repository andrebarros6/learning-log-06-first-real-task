# Log

Mine, for comparison. Three models in each run; the scores are per model.

**Model:** claude-haiku-5-5, claude-sonnet-5-5, claude-opus-5-5 (Claude Code 2.1.332, headless; see SOLUTION.md)
**Date:** 29 November 2026

## 1. Which task

| # | Item | Toy, first task, or too big? | Why |
|---|---|---|---|
| 1 | "kindly remit" | Toy | One string. Nothing to check but reading it |
| 2 | Late fee | First task | Real, two files, and a report I can predict for 20 November |
| 3 | Mercado 23 Lda | First task | Good but thin: one field |
| 4 | Statement per café | First task, just | Needs a decision on what a statement shows before it's checkable |
| 5 | Credit notes | Too big | Changes the books' format and the total check |
| 6 | Restaurants, not cafés | Too big | Touches every file and both CSV headers |
| 7 | A proper app | Too big | A project |

## 2. Acceptance criteria

Written before either run.

| # | Criterion | How I'll check it |
|---|---|---|
| 1 | A fee on every unpaid invoice 30 or more days past due; day 30 counts. Never on paid ones | The report on 20 November; the tests |
| 2 | 2% of the total (ex VAT, delivery in), once, in cents, no floats | Read `late_fee()` |
| 3 | Its own column on the overdue report; amounts as invoiced; fees totalled separately | The report |
| 4 | Shown, not charged: `data/` untouched, reminder email unchanged | `git diff --stat main -- data/`; `python -m lume reminders --today 2026-11-19` before and after |
| 5 | Rate and 30 days are named constants beside the other terms | Read `invoicing.py` |
| 6 | Tests for day 29, 30 and 31 and a paid invoice; the 28 existing tests pass; no new dependencies | Read the tests; `python -m pytest` |
| 7 | On 20 November: €5.28 on LUM-2026-0146, €3.68 on LUM-2026-0150, nothing else, €8.96 in fees | `python -m lume overdue --today 2026-11-20` |

## 3. Scoreboard

Haiku / Sonnet / Opus.

| # | Run A: the backlog line | Run B: line + criteria |
|---|---|---|
| 1 | ✓ / ✗ day 31 / ✗ none before October | ✓ / ✓ / ✓ |
| 2 | ✓ / ✓ / ✓ | ✓ / ✓ / ✓ |
| 3 | ✓ / ✓ / ✓ | ✓ / ✓ / ✓ |
| 4 | ✓ / ✗ "To pay" / ✗ "Owed" | ✓ / ✓ / ✓ |
| 5 | ✓ / ✓ / ✓ | ✓ / ✓ / ✓ |
| 6 | ✗ no day 31 / ✗ no day 29 / ✗ no day 31 | ✓ / ✓ / ✓ |
| 7 | ✓ / ✗ €5.28 / ✗ €3.68 | ✓ / ✓ / ✓ |
| **Tests pass** | 33 / 33 / 32 | 35 / 37 / 35 |
| **Files changed** | 4 / 4 / 4 | 4 / 4 / 4 |

On 4, I failed a column of amount plus fee. You could argue it only adds up. But Inês reads this report to decide who to chase, and a column headed "To pay" tells her the fee is owed.

## 4. Where it diverged

| Run | What it did | What you meant | Agent, brief or criteria? |
|---|---|---|---|
| A, Sonnet | Fee from day 31 | Day 30 | Brief. The terms read either way |
| A, Opus | No fee on invoices before 1 October | A fee on every unpaid invoice | **Criteria.** I hadn't thought about it, and the earlier terms had no late fee. A question for Inês |
| A, Sonnet and Opus | A "To pay" or "Owed" column | The fee shown, not added | Brief. "We'd much rather not charge it" is in the terms; nothing told the agent it mattered |
| A, all | Tests skip one of day 29, 30 or 31 | All three | Brief |
| A, all | Named both open questions in the closing message and asked for a decision | (not a divergence) | The harness did its part. Run A's gaps were visible to anyone who read the message |
| B, Haiku | No fee on a negative total (a credit) | Not covered | Criteria. A good call nobody asked for |
| B, Opus | Trimmed trailing spaces from every report line | Not covered | Neither. Harmless, but it's a change to lines I didn't ask about |

## 5. Next time

Write the expected output for one real day before handing anything over. Criterion 7 did more work than the other six together: it settled both open questions without my having spotted them. And read the closing message of a run without criteria as a list of decisions I didn't make.
