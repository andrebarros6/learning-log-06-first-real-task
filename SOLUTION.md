# Solution

My backlog sort, my criteria, and both runs on three models. My log is in [LOG.md](LOG.md); the diffs, reports and Claude Code's closing messages are in [`runs/`](runs/).

## How the runs were done

Claude Code 2.1.332, headless (`claude -p`), on 29 November 2026. One run per cell, each in a fresh copy of `lume-books/` with nothing in its context but the codebase and the prompt: no `CLAUDE.md`, no user settings, no MCP servers. That's what a fresh install sees. File edits and `python` commands were allowed without asking; anything else was refused.

Run A's prompt was the backlog line, verbatim ([prompt-bare.md](runs/prompt-bare.md)). Run B's was the same line and my seven criteria ([prompt-criteria.md](runs/prompt-criteria.md)), written before any run.

Two differences from your runs. Headless, the agent can't ask you anything, so where an interactive session might have asked, these guessed. And none of them knew "today" was 20 November, so their closing messages quote the report for the real date. The scores below come from running `python -m lume overdue --today 2026-11-20` on each result.

## What happened

From the backlog line, **three models produced three different reports from the same books**, and every one passed its own tests:

| Run A | LUM-2026-0146, 37 days | LUM-2026-0150, 30 days | Fees | Extra column |
|---|---|---|---|---|
| Haiku | €5.28 | €3.68 | €8.96 | none |
| Sonnet | €5.28 | none | €5.28 | "To pay" |
| Opus | none | €3.68 | €3.68 | "Owed" |

- **Sonnet** started the fee on day 31. "Still unpaid 30 days after its due date" reads either way, and the code already treats the due date itself as on time.
- **Opus** charged no fee on invoices dated before 1 October, because the terms are the October terms. Estação's invoice is dated 30 September.
- **Sonnet and Opus** both added a column of amount plus fee. The terms say "we'd much rather not charge it". A column headed "To pay" charges it.

With the criteria, **all three produced the report I'd specified**: €5.28 and €3.68, €8.96 in fees, no extra column. Every criterion passed on every model.

| | Haiku | Sonnet | Opus |
|---|---|---|---|
| Run A, criteria passed | 6 of 7 | 3 of 7 | 3 of 7 |
| Run B, criteria passed | 7 of 7 | 7 of 7 | 7 of 7 |
| Files changed, A / B | 4 / 4 | 4 / 4 | 4 / 4 |
| Cost estimate, A + B | $0.05 | $0.51 | $0.97 |

The smallest model did best on run A. Don't read much into that: its reading of the two open questions happened to match mine. One run each, and three readings of an ambiguous line, is what you'd expect from a coin.

## The part worth reading

**Every run A said where it had guessed.** All three closing messages named both open questions, the day-30 boundary and the pre-October invoices, and asked for a decision. Read [runs/bare-opus/summary.md](runs/bare-opus/summary.md): it's a good handover. That's the harness doing its job, and it helps only if you read the message and already know what you meant. If you'd skimmed "All 32 tests pass" and merged, Estação's €5.28 would have quietly vanished from Inês's Friday.

**And my criteria missed one.** I wrote "every unpaid invoice" without thinking about invoices sold before the late fee existed. Opus thought about it. The earlier terms (which aren't in the repo) had no late fee, so Opus's cut-off is defensible and may be right. That's a question for Inês, not a bug, and I'd only have found it by reading run A. Criteria make the agent do what you meant. They don't make what you meant complete.

## My backlog sort

| # | Item | My call | Why |
|---|---|---|---|
| 1 | "kindly remit" | Toy | One string. Nothing to check but reading it |
| 2 | Late fee | **First task** | Real (Inês does it by hand every week), two files, and the report on 20 November is a check you can write down in advance |
| 3 | Mercado 23 Lda | First task | Also good, but thin: one field in two places |
| 4 | Statement per café | First task, just | Bounded, but "what's on a statement" is a design question first |
| 5 | Credit notes | Too big | Changes the books' format and the total check. Plan it first (issue 8) |
| 6 | Restaurants, not cafés | Too big | A rename through every file and both CSV headers. A long task (issue 11) |
| 7 | A proper app | Too big | A project, not a task |
