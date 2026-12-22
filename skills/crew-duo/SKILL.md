---
name: crew-duo
description: Hand one clear piece of work to another agent. One makes it and someone who did not make it reviews it (the lead by default, a separate reviewer when the work calls for one, nobody when it is low-risk and plainly right or wrong); when the direction is still open, two agents each propose a version first and the lead compares them (a competition). The lead accepts and closes the work itself. Use for delegated work that needs no alignment with the user beyond the request: a fix with its own branch, a deployment, an investigation, a technical choice between approaches; when the user says "have one build it and another check it", "get two proposals" (in Chinese: 一主一审、主做挑刺、两版比较、竞争). Inside a crew mission or a crew war, each stage or block is usually a duo.
---

# Crew duo: one makes, one reviews

You are the **lead**. You write the briefs, start the agents (crew skill, section 2: prefer workers
your app starts), and accept the result yourself. The user sees the result, not the process.

## 1. One makes, one reviews (the default)

- **Maker**: gets a brief (crew skill, section 4) and does the work.
- **Reviewer**: someone who did not make the work; who that is, see below. Read-only: it gets the goal, what done means and the change (the diff, the output, the report), and looks
  only for real problems: it does not do what was asked, an error real use will hit, a misjudged
  premise. It names what must be fixed; it does not fix it.
- The maker fixes the must-fix items; a re-review checks only those. Two rounds are usually enough;
  what remains goes into the report as a known limit.
- **Accept only what you re-ran or looked at yourself** (dispatch, section 9). Then close it and
  tell the user the result.

**Who reviews**, lightest first:

- **Nobody**: low risk, and right or wrong shows at a glance. You go straight to accepting it.
- **You, the lead** (the default): you did not make it, so you are the second pair of eyes.
- **A separate agent**, ideally a different model, when any of these holds: good or bad is a matter
  of judgment (a look, a feel, wording); a mistake is costly or hard to undo; the approach is
  yours, or you already lean towards it; there is so much to check that it would crowd out your
  own context.

Reviewing can be skipped, accepting cannot. Whoever reviews, and you when you accept, examine the
result itself: run it, open it, go through it piece by piece. A report or a metric is not the
result.

## 2. Compete (when the direction is open)

Use it when getting it wrong means starting over, not fixing: choosing a technical route, an
approach, a design.

1. Give the same brief to two agents, ideally different models, and ask each for a proposal, not
   the finished work: the approach, why, the risks, what it costs, and a small proof where one is
   cheap.
2. **You judge**, since neither version is yours. Bring in a third agent as judge only if you
   already lean towards one.
3. Pick one, or merge the strengths. A choice that sets the user's direction goes to the user:
   your recommendation and the two versions in a few lines. A technical choice inside what the user
   set is yours: record it as decided by the AI.
4. Continue as one makes, one reviews.

## 3. Shared record

When the work is long or exploratory, keep the findings in one file both agents read first: what
is confirmed, what is still a hypothesis, what was tried and how it came out. A crew mission's doc
already has this section (crew-mission, references/mission-files.md); for a standalone duo, put the
file in the project's git-ignored task folder and name it in every brief.
