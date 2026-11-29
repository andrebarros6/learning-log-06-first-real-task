# The task

Torrefação Lume is a two-person coffee roaster in Porto. Inês runs the shop and the cafés it supplies; Rui roasts. Rui also wrote [`lume-books/`](lume-books/), the small Python program that keeps their books: who owes what, the payment reminders, and the overdue report Inês reads every Friday.

The business is invented. Every name, café and number is fictional.

It's a real codebase in the sense that matters: it has tests, it has a backlog, and it has rules it's supposed to follow, in [`docs/wholesale-terms.md`](lume-books/docs/wholesale-terms.md). "Today", for this exercise, is **Friday 20 November 2026**.

## The backlog

[`lume-books/BACKLOG.md`](lume-books/BACKLOG.md) has seven items. They're the shape of most backlogs: a few one-liners, a few real jobs, and one that's really a project. The exercise uses item 2:

> Late fee on the overdue report. The October terms have a 2% late fee and the report still doesn't show it, so Inês works it out on her phone every Friday.

Read it once. It sounds complete. It isn't: that line doesn't say which invoices get a fee, from which day, of how much, where it shows, or what mustn't change. Those answers are what "done" means, and if you don't write them down, the agent picks them for you.

## Writing acceptance criteria

A criterion is something you can check, pass or fail, without arguing about it. Questions that get you there for this task:

- **Which invoices?** Unpaid ones, but from which day? Is day 30 in or out?
- **How much?** 2% of what? Once, or every month?
- **Where does it show?** In the amount column, or next to it? In the total?
- **What mustn't change?** The books in `data/`? The reminder email?
- **How will you know?** Which command do you run, and what do you expect to see?

The last one matters most. "The report shows late fees" isn't checkable until you know what the report should say on 20 November. Run `python -m lume overdue --today 2026-11-20` and work it out from the terms. You'll get a number you can hold the agent to.

## The two runs

**Run A** gives Claude Code the backlog line and nothing else. That's how most first tasks are handed over.

**Run B** gives it the same line and your criteria.

Score both against the same criteria, the ones you wrote before either run. Then look for the third kind of result: places where a run did something you didn't mean and none of your criteria caught it. Those are what [LOG.md](LOG.md) table 4 is for.
