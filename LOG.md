# Log

Fill this in as you go. It's what you'll compare against the `solution` branch.

**Model:** <!-- what Claude Code says it's using: type /model in the session -->
**Date:**

## 1. Which task

Sort the backlog before you pick. For each item in [lume-books/BACKLOG.md](lume-books/BACKLOG.md): **toy** (done in a minute, teaches nothing), **first task** (real, bounded, obvious pass/fail), or **too big** (you couldn't tell why it failed).

| # | Item | Toy, first task, or too big? | Why |
|---|---|---|---|
| 1 | "kindly remit" | | |
| 2 | Late fee | | |
| 3 | Mercado 23 Lda | | |
| 4 | Statement per café | | |
| 5 | Credit notes | | |
| 6 | Restaurants, not cafés | | |
| 7 | A proper app | | |

The exercise uses item 2, so your log lines up with the solution. Your own backlog comes after.

## 2. Acceptance criteria

**Write these before you open Claude Code.** Not after run A: once you've seen a result, you'll write criteria that describe it.

Each one should be something you can check, pass or fail. If you can't say how you'd check it, it isn't a criterion yet.

| # | Criterion | How I'll check it |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |

## 3. Scoreboard

For each criterion, pass or fail. If you're unsure, it's a fail.

| # | Run A: the backlog line | Run B: line + criteria |
|---|---|---|
| 1 | | |
| 2 | | |
| 3 | | |
| 4 | | |
| 5 | | |
| **Tests pass** (`python -m pytest`) | | |
| **Files changed** (`git diff --stat main`) | | |

## 4. Where it diverged

Every place a run did something other than what you meant, including things none of your criteria covered. For each, say whose it was:

- **Agent:** it was in the request, and the agent didn't do it.
- **Brief:** it was only in your head. The agent made a reasonable call and it wasn't yours.
- **Criteria:** your criterion was wrong, or the agent's version is better.

| Run | What it did | What you meant | Agent, brief or criteria? |
|---|---|---|---|
| | | | |

## 5. Next time

Two or three sentences. What will you write down before you hand over the next task, that you didn't think to write down for this one?
