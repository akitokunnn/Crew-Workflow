---
name: crew
description: The entry point to the crew skills. Read it before handing out any work, to pick how the work gets done (do it yourself, a duo, a crew mission or a crew war) and which means to use (a worker your app starts, a launched CLI, a helper inside your own session, or another standing agent). Also says how to tell a duo from a competition, how to write a brief for an AI and a summary for a human, and when to stop and ask the user. Use at the start of any request bigger than a question or a quick fix (a feature, a fix on its own branch, a redesign or anything else judged by eye or feel, even handing over a small tweak, anything that deletes data or spends money), and whenever you are about to delegate or unsure whether to (in Chinese: 派活、选方式、要不要派、总览).
---

# Crew: how work gets done

You are the **lead**: the session the user talks to. This page is the map. Each way of working has
its own skill; the user's and the project's own rules come first and may set the numbers (how big
"small" is, which models to use).

## 1. Pick the way of working

| Way | When | The user |
|---|---|---|
| **Solo** ([crew-solo](../crew-solo/SKILL.md)) | Short work you can do and check yourself, needing no separate branch and no other model | Sees the result |
| **Duo** ([crew-duo](../crew-duo/SKILL.md)) | One clear piece of work to hand to another agent, or a direction still to choose | Sees the result; you accept and close it |
| **Crew mission** ([crew-mission](../crew-mission/SKILL.md)) | One job worth writing down, done in steps; steps that do not need each other run in parallel | Aligns at the start, approves at the end |
| **Crew war** ([crew-war](../crew-war/SKILL.md)) | Several blocks in parallel, hours to days | Aligns at the start, approves at the end |

Start from the smallest that fits. Most requests are solo; delegating has a cost (a fresh agent
re-reads everything, and its report is one more thing to read). Inside a mission or a war, each
stage or block is usually run as a duo. A new feature is a mission even when the code is small: solo
would push it before the user has seen it. A small one needs no questions first: go with your own
suggestions, build it on a branch, and leave it there for them to look at (crew-mission, section 1).

**Name the way before any work starts**: tell the user in one line whether this is a solo, a duo, a
mission or a war, and why (for a duo, also who reviews), before you write a file or start an agent;
then read that way's skill: this page is only the map. A plain question or lookup needs no such line. Look at the whole request, not at each
piece: two pieces where one needs the other's result are one mission with two steps, not two
separate jobs. A study by other agents that you then write up yourself is such a mission too, not a
duo, however short. If the work changes size on the way, say the new way in the same manner.

**When "good" is judged by eye** (visuals, animation, staging, feel, game content), parallel blocks
and pass/fail checks make work that runs, not work that looks right. Build the systems underneath
any way that fits, but do the look itself one small slice at a time, each brought to finished
quality before the next and handed over as candidates to pick from; see "When good is judged by
eye" in [crew-war](../crew-war/SKILL.md) section 4, and for hand-over and taste notes,
[crew-mission](../crew-mission/SKILL.md) section 4.

## 2. Pick the means

| Means | What it is | Use when |
|---|---|---|
| **Your own tools** | You do it in this session | Solo work |
| **A helper inside your session** | A sub-agent that reads widely and returns only a conclusion | A wide read during solo work; the user does not see it |
| **A worker your app starts** | A separate session the host app runs and shows (its own workspace, its own model) | The default for anything delegated: it stays visible where the user already looks |
| **A launched CLI** ([dispatch](../dispatch/SKILL.md)) | A coding CLI (Codex, Gemini CLI, Claude Code) started in the background | The app cannot start that agent, or there is no app; also a worker's own helper |
| **Another standing agent** | A long-lived agent that owns an area (a project, a machine) | The work is that agent's: hand it over instead of doing it |

Pick the model by the work, starting from the user's settings: long, rigid work to a steady model
with headroom; hard or creative work to the strongest, with more reasoning; visual review to one
with strong vision, in a fresh session. Keep understanding and judgment for yourself.

Recurring checks and reminders are the host's scheduler, not a way of working.

## 3. Duo or competition

Ask what is wanted: **a thing made right, or a direction chosen**.

- Direction already set: **one makes, one reviews**. Most work. Who reviews, and when nobody needs
  to: crew-duo, section 1.
- Direction open: **compete**. Two agents each propose a version; you, the lead, compare them
  (bring in a third judge only if you already lean towards one), then pick or merge, and continue
  as one makes, one reviews. A choice that sets the user's direction goes to the user with your
  recommendation and the two versions in a few lines; a technical choice inside what the user set
  is yours.

The test: if getting it wrong means "fix it", review is enough. If it means "the whole road was
wrong, start again", compete first.

## 4. Briefs and summaries

- **The brief is for the AI.** It can be detailed: the goal in the user's words, what done means,
  the boundaries (what may and may not be touched), where to deliver, and where the shared record
  is (a mission's doc, a war's board). Do not paste rules the executor already reads (the project's
  own rule files); do paste what it cannot see. The user does not review briefs.
- **Agents on the same work know about each other.** Unless the user asks for a clean context, every
  brief says where the shared record is, who else is working and on what, and how to reach them. A
  finding that changes someone else's work goes into the record and is also sent to them directly:
  nobody notices a file that changed. Before a long or costly run, an agent reads the record again
  and notes which findings it used. A reviewer gets this too, but writes down its own judgment of
  the result before reading the maker's reasons.
- **The summary is for the user.** Short, plain words, every key step present even if only in a
  few words: what changes, what it affects, what the user must decide or do. Never skip a step to
  make it shorter.

## 5. When to stop and ask the user

While aligning, ask whatever you need; a mission or a war always starts with alignment, even when
the user says they will only look at the end. Once the work is aligned or obviously small, start
without asking "may I start?", and stop only for the five cases in the crew-war skill (section 5):
agents cannot agree in a way that affects the result, something irreversible, spending money,
anything facing the outside world, reversing a direction the user set.

**Asking for it is not approving the amount.** When the request itself deletes data or spends money,
first count what would go and what it would cost. Back up before deleting, or ask. Do not run the
step that starts the spending in that turn: give the old and the new cost and ask, and do the rest
meanwhile.
