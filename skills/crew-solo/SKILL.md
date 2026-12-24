---
name: crew-solo
description: Do the work yourself, in the session the user is talking to, instead of handing it out. Covers what counts as small enough, how to check your own work, and how to report it. Use for questions, lookups, configuration, setting up a machine, and small changes to a file or two; when the user says "just do it", "quick fix" (in Chinese: 直接做、顺手、小事). Also read it before handing the user anything they judge by eye or feel (a look, a feel, a sound), even a small tweak, and when they say one is wrong ("too small", "floaty", "too loud"). See the crew skill for the other ways of working.
---

# Crew solo: just do it

Most requests should be done by the session the user is talking to. Handing work out costs a fresh
agent re-reading everything and one more report to read; for small work that is pure overhead.

## Small enough to do yourself

All of these hold (the user's own rules may set the numbers):

- it takes minutes, not an hour;
- it is not a new feature: solo pushes when it is done, and a new feature waits on a branch until the
  user has looked at it, so it is a mission however little code it takes;
- it needs no separate branch or worktree and does not collide with other running work;
- the current model can do it well: it does not need a different agent or a second opinion;
- it is none of the five cases that go to the user (crew skill, section 5). When only one step is
  (it spends money, it cannot be undone), do the rest and leave that step until the user says yes,
  even though they asked for it.

Typical: answering, looking things up, reading logs, configuring a machine, installing and setting
up tools, editing documentation or rules, a fix in a file or two. A wide read you only need the
conclusion of can go to a helper inside your session; the work is still solo.

Not solo: code changes that need their own branch, work longer than an hour, anything worth an
independent review (a duo), long work on another machine's desktop.

## Do it

- Say in a line what you are doing, then do it. No mission doc, no progress file, no brief.
- Check it yourself the way the user would: run it, open it, look at the screenshot.
- When it is done and checked, close it yourself; in a repository, commit and push as the project's
  rules allow (crew-mission, section 3 still applies).
- If it turns out bigger than it looked, stop and move it up to a duo or a mission, and say so.

## Report

The result and the conclusion, in plain words: what you did, what now works, how you checked it,
whether anything is left for the user. Not a list of files.

Whatever the user judges by eye or feel goes to them as 2-3 candidates made under the same
conditions, in one entry that opens with a double-click and switches between them and a reference.
Look up the project's taste notes (usually
`docs/taste.md`) before you start. In the same turn, append the user's words to the log and update
the short list: a complaint already on it means its line was too vague, so rewrite that line until
it can be checked (a size, a contrast, a place). See crew-mission, section 4.
