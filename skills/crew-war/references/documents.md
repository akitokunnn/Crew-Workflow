# Document skeletons

Where these files live is up to the project. A common layout: the compass and taste notes in
`docs/`, everything for one batch in a git-ignored folder such as `<tasks>/<batch>/`.

## Project compass (`docs/compass.md`, owned by the user)

```markdown
# <Project>: compass

## What it is, and what it should be like
## Who it is for
## What "good" means here
(reference samples, known good and known bad, and where to open them; metrics are calibrated
against them)
## Not wanted
## When the AI must ask
(on top of the five cases in crew-war section 5)
## Long-term constraints
## How code is written here
(error-handling stance, testing conventions, what never to touch)
## Sub-projects
(a section each, instead of a compass of their own)
```

## Taste notes (`docs/taste.md` and `docs/taste-log.md`)

The user's verdicts, below the compass. Two layers, so they cost little context.

`docs/taste-log.md`: append only.

```markdown
| When | What was shown | Verdict | The user's words |
|---|---|---|---|
| <date> | <jump candidates A, B, C> | <picked B / pass / fail> | "<verbatim>" |
```

`docs/taste.md`: the short list checked before every hand-over, a few dozen lines at most.

```markdown
# <Project>: taste

- <what the user wants, in words a check can use> (<dates in the log>)
```


## Core document (top of the plan, one per batch)

The same shape as a crew mission's mission doc: see the crew-mission skill's
[references/mission-files.md](../../crew-mission/references/mission-files.md). Open it during
alignment and keep it current.

## War marker (`<tasks>/<batch>/war.md`, written once by the lead)

```markdown
War: <YYYYMMDD>-<HHMM>-<slug> <name>
```

One line, never edited. Every brief for this war starts with it, copied unchanged.

## The user's words (`<tasks>/<batch>/users-words.md`)

```markdown
| When | What the user said |
|---|---|
| <date time> | "<verbatim>" |
```

Append only. Never edit, summarize or translate an earlier line. Leave out "ok", "continue" and
similar.

## Board (`<tasks>/<batch>/board.md`)

```markdown
| # | From | To | What |
|---|---|---|---|
| 1 | <block> | <block> | <a cross-block need, decision or interface change> |
```

Append only, numbered. Only cross-block matters go here. Refer to entries by number ("see board #12").

## Progress log (`<tasks>/<batch>/progress.md`)

```markdown
| Block | Stage | Finished | Output |
|---|---|---|---|
```

A crew mission's progress file with a Block column. One line per finished stage, append only. It is what the watchdog's "last change" points to, and the raw
material for the report.

## Plan (`<tasks>/<batch>/plan.md`)

1. Core document
2. Usage paths (where you click -> what you see -> what the AI does -> how you know it is finished)
3. Milestones and interfaces between modules
4. Work split (who owns which files)
5. What the AI decided for you
6. Acceptance checks

Critique once, then rewrite in place.

## Leader brief

- First line: the war line from `war.md`, unchanged (the leader copies it into every brief it writes)
- Paths to the compass, the core document and the relevant module documents
- This block's usage paths and share of the work
- Where to change things; which files are not yours
- Dependencies on other blocks; where the board is
- Whom to report to, and when (done / need a decision / cannot fix)
- Its reviewer setup and round limit
