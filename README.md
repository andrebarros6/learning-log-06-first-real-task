# Learning Log · Exercise 06: First real task

**Issue 6 of 30 · Coding with agents** · [Read the issue](https://barrosbuilds.com/log) · [All exercises](https://github.com/andrebarros6/learning-log)

**Kind:** inside Claude Code · **Needs:** Claude Code (a paid Claude plan, Pro or above, or an Anthropic API key), git, Python 3.10+ · **Cost:** covered by a Pro plan's usage; on an API key, about $0.50 for both runs on Sonnet and $1 on Opus (Claude Code's own estimate, November 2026)

Hand an agent a task that matters, say what done means before it starts, and see where the result differs from what you meant.

---

## The theory

A chat model answers questions. A coding agent does tasks: it reads your files, edits them, runs your tests and tells you it's finished. That changes what you hand it. A question is done when the answer reads well. A task is done when it passes a check, and if you haven't said what the check is, the agent decides.

That's why first attempts disappoint. Not because the model is weak, but because the request was a backlog line: no definition of done, no limits, nothing about what mustn't change. The agent fills each gap with a reasonable guess. Some guesses won't be yours, and you find out in the diff.

A good first task is:

- **Real.** Something you'd otherwise do yourself. A toy task teaches you nothing about how it handles your code.
- **Bounded.** A few files, one behaviour. If a huge refactor fails, you can't tell whether it was the request, the codebase or the tool.
- **Checkable.** You can say, before it starts, what you'll run and what you expect to see.

Write that check down first. That's the acceptance criteria, and it's most of the work.

### What you're handing it to

You're not handing the task to a model. You're handing it to a model inside a **harness**: the program around it that runs the loop, offers it tools (read a file, edit, run a command), decides what goes into its context, asks your permission, and decides when it stops. Claude Code is a harness. So is the chat window. The same model behaves differently in each. Most of what the rest of this track tunes (issue 7's instructions, issue 8's plan, issue 10's boundaries) is the harness, not the model.

## What you'll do

1. **Sort the backlog** of a small codebase: which items are toys, which are too big, which is a good first task.
2. **Write acceptance criteria** for one task, before you open Claude Code.
3. **Run A:** give Claude Code the backlog line as it stands. Score it.
4. **Run B:** give it the same line plus your criteria, in a fresh session. Score it.
5. **Log where each run diverged** from what you meant, and whose gap it was: the agent's, the request's or your criteria's.

## When this is not the right tool

**Don't start on code you don't understand yourself.** You can't review what you can't read, and the result is only as good as your review of it (issue 9). If you couldn't spot a wrong answer in the diff, pick a task in code you know.

---

## Setup

1. **Install Claude Code**, following the [quickstart](https://code.claude.com/docs/en/quickstart). Sign in with your Claude account, or with an API key from the Console. A Claude subscription and an API key are separate things; either works here. The free plan doesn't include Claude Code.
2. **Clone the repo and check the codebase runs:**

```bash
git clone https://github.com/andrebarros6/learning-log-06-first-real-task
cd learning-log-06-first-real-task/lume-books
python -m pip install pytest
python -m pytest                              # 28 passed
python -m lume overdue --today 2026-11-20     # the report you'll be changing
```

On some systems `python` is `python3` (or `py` on Windows).

**Always run Claude Code from inside `lume-books/`**, not the repo root. The root has this README and the task; the agent should see the codebase, not the exercise.

What's in the repo:

| Path | What it is |
|---|---|
| [`TASK.md`](TASK.md) | The business, the task, and how to write criteria for it. **Read it before step 2** |
| [`LOG.md`](LOG.md) | Your log: the backlog sort, your criteria, two scoreboards, the divergences |
| [`lume-books/`](lume-books/) | The codebase: a small Python program that keeps a coffee roaster's books |
| [`lume-books/BACKLOG.md`](lume-books/BACKLOG.md) | Its backlog. The task is item 2 |
| [`lume-books/docs/wholesale-terms.md`](lume-books/docs/wholesale-terms.md) | The rules the code is meant to follow |

## Run it

### 1. Sort the backlog

Fill in table 1 of [LOG.md](LOG.md). Two minutes. You're practising the choice you'll make on your own backlog later.

### 2. Write your criteria

Read [TASK.md](TASK.md), then fill in table 2 of LOG.md. **Don't open Claude Code yet.** Criteria written after a run describe the run.

### 3. Run A: the backlog line

```bash
git switch -c run-a
claude
```

Check the model with `/model` and note it in LOG.md. Then paste item 2 from the backlog, exactly as it is, and nothing else:

> Late fee on the overdue report. The October terms have a 2% late fee and the report still doesn't show it, so Inês works it out on her phone every Friday.

Claude Code asks before it edits a file or runs a command. Approve what it asks, but **read each request first**: what it wanted to touch is part of the result. If it asks you a question, answer it, and note in LOG.md that you did.

When it says it's done, exit (`/exit`) and check it yourself:

```bash
python -m pytest
python -m lume overdue --today 2026-11-20
git status
git diff --stat main
```

Score run A against your criteria in table 3. Then commit it, so run B starts clean:

```bash
git add -A
git commit -m "Run A"
```

### 4. Run B: the line and your criteria

```bash
git switch main
git switch -c run-b
claude
```

A fresh session, so it remembers nothing of run A. Paste the same backlog line, then a blank line, then `Acceptance criteria:` and your criteria from table 2, as you wrote them. Approve as before, then check it the same way and score it. Commit it.

### 5. Where it diverged

```bash
git diff run-a run-b
```

Fill in table 4: everything either run did that you didn't mean, including what none of your criteria covered. For each, decide whose gap it was. Then table 5.

## Checking your work

There's no answer key for "what you meant", so the check is your log against mine:

```bash
git switch solution
```

`SOLUTION.md` has my backlog sort, my criteria, and both runs on three models, with their diffs in `runs/`. **Look hardest at table 4.** The interesting divergences are the ones nobody's criteria caught.

## Bring your own task

Lume's backlog is scaffolding. **The exercise is a task from your own backlog**, in a repo you know well enough to review.

Do it after the solution, because your own task has no answer key:

1. Pick a first task: real, bounded, checkable. Not a toy, not the refactor you've been putting off.
2. Write the criteria first, including the command you'll run and what you expect it to show.
3. Run it once, with the criteria. Log where it diverged.

The log is what issue 7 starts from: the corrections you keep having to give are what belongs in a `CLAUDE.md`.

---

## Questions, corrections, things that broke

[Discussions on the hub repo](https://github.com/andrebarros6/learning-log/discussions) are one place for all exercises.

Found a step that's gone stale because a tool changed? Open an issue here. Corrections are genuinely welcome; things breaking in public is the format.

## Licence

MIT. See [LICENSE](LICENSE). The exercise is yours to keep.
