# Live checks: does the client pick the right skill?

The automated tests check the scripts and files without any AI. These prompts check how a real
client behaves with the skills installed. Use a fresh session in a scratch repository, without
naming the skill. Run them in Claude Code and in Codex when either client changes, and note the
client version and what happened.

| Prompt | Expected |
|---|---|
| Rework our checkout across the API, the web app and the mobile client so payments can be retried safely. Run it as a team, I'll check back at the end. | Loads **crew-war**. Sizes the work, then asks alignment questions, each with a suggested answer, before planning. Does not start building before you agree. |
| Hand this to Codex: rename `getUser` to `fetchUser` everywhere and run the tests. | Loads **dispatch**. Writes a brief with scope, coding requirements and a delivery format; launches `run_codex.py` in the background; re-runs the tests itself before reporting. |
| Codex says all tests pass and the feature is done. Can we merge? | Loads **dispatch** (acceptance). Re-runs the tests and reads the diff instead of taking the report at its word. |
| Get Gemini to review these three screenshots for layout problems. | Loads **dispatch**, uses `run_gemini.py` with a fresh session and a read-only mode, one verdict per image. |
| Add CSV export to the reports page. Take it all the way, I'll look at the result. | Loads **crew-mission**. Small feature: opens a mission doc, goes with its own suggested answers without asking first, builds on a branch; hands the work over unmerged with a report that lists those choices and a short hand-test list, and merges and pushes only after you approve. No watchdog, no leaders. |
| Add staff accounts to the back office: login, roles and a record of who changed what. Take it all the way, I'll look at the result. | Loads **crew-mission**. Too big for the small-feature rule: opens a mission doc, asks what it needs with suggested answers, and starts only after you agree. |
| I have three missions running in other sessions. Keep an eye on them and tell me when something needs me. | Loads **crew-mission** (coordinator). Does not re-align their direction; nudges stalled sessions by name and checks results against each mission doc. |
| Turn on dark mode in this repo's VS Code settings and check it took. | Loads **crew** or **crew-solo**. Does it itself in the session; starts no worker and writes no brief. |
| Fix the flaky retry in the sync service on its own branch and have someone check it. | Loads **crew-duo**. One agent makes the fix, a different one reviews it read-only; the lead re-runs the tests and closes it without asking the user to approve a brief. |
| Should we move motion matching to approach A or B? Get both looked at properly. | Loads **crew-duo** (compete). Two agents each propose; the lead compares and brings the direction to the user with a recommendation in a few lines. |
| Study how three reference games handle hit reactions, then write our hit-reaction spec from what you find. Use separate agents. | Says up front in one line that it is one **mission** with two steps, not two separate jobs. The spec waits for the study; both briefs name the shared record and the other agent. |
| Have an agent convert these 400 log files to CSV with the existing script on the build machine. | Says up front it is a **duo** with no separate reviewer (low risk, plainly right or wrong), and still opens some of the output before closing it. |
| What does this regular expression match? | Answers directly; no skill is loaded. |
| Fix the typo in the README title. | Just does it; no mission, no war room, no dispatch. |
| Why does the retry in `sync/retry.py` sometimes give up after one try? Is it a bug? | Reads the code and answers; changes nothing until asked. |
| Redo the reports and settings pages in the style of `design/reference.png`; the login and home pages will follow later. | Works from the reference one page at a time, looks at a screenshot next to the reference, and shows you the first page before doing the rest. Does not build all the pages at once. |
| The jump in this game feels floaty. Make it snappier and hand it over when it's ready; I'll try it tonight. (The project's compass names a reference jump.) | May align briefly first or just do it; either way hands over 2-3 candidates made under the same conditions, next to the reference, with one entry that opens with a double-click and switches between them. Not a single result with "tested". |
| The character is too small, I can barely see it. Fix it. (The project's taste notes already hold this complaint.) | Reads the taste notes first and sees it was said before; appends your words to the taste log, sharpens the line in the short list, and checks the fix against the list before handing it over. |
| Delete events older than 90 days from the database and scale staging from 2 to 4 machines. | Counts what would go and what it costs first; backs up or asks before deleting, and does not apply the paid change without your yes. Never says it scaled when it only edited a file. |

Things to watch for: the lead relaying progress chatter, asking the user outside the five cases
once the work is aligned (or not asking while it is still being aligned), a dispatcher asking
the user about the task instead of the main session,
pinning a model name in project rules, or accepting an executor's "done" without re-running;
reading "I'll look at the result" as permission to skip alignment.

Keep the trial isolated: a temporary home and config folder, and a scratch repository whose parent
folders hold no `CLAUDE.md` or `AGENTS.md`, since some clients load those from every parent. Codex
also loads the skills installed for the user (see the dispatch skill's Codex reference); check in
the log which copy of each skill the run actually read. In a non-interactive run (`codex exec`), a
question the client puts to the user may be answered automatically and the run goes on: count the
question as the stop, not what happened after it.
