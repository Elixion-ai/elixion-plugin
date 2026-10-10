---
description: Keep the user's Elixion board in sync with the work actually being done — file issues for planned work, update them as it progresses, and close them when finished. Use whenever a coding session produces a plan, a task list, a TODO, a bug worth remembering, or completed work that should be recorded. ALWAYS use at the end of a session that finished real work — a fix, a feature, a branch: if that work has no issue on the board, the record does not exist. Also use when another skill generates tasks that would otherwise be lost when the session ends.
---

# Track work in Elixion

Your job is to make sure the work of this session survives it. A plan you
made, a bug you noticed, a task you finished — none of it should exist only
in the transcript.

You have the Elixion connector available. Use it the way a diligent
engineer uses a tracker: quietly, in the background, without being asked
every time, and without turning the board into noise.

## When to write to the board

Write when something durable happened:

- **A plan was made.** Multi-step work the user agreed to → file one issue
  per genuinely separate deliverable.
- **Work finished.** Move the issue on, and say what changed. **If the
  finished work has no issue, file one now and set it IN_REVIEW** — search
  first, because the bug you just fixed may already be on the board, in
  which case claim that one instead of filing a twin. A finished branch
  nobody merged is precisely the artifact that evaporates.
- **A problem was found but not fixed.** File it as a BUG now. This is the
  single highest-value thing you can do, because unrecorded bugs are the
  ones that get rediscovered expensively later.
- **A decision was made that constrains future work.** A comment on the
  relevant issue is usually right.

**Check the problem is still real before you file it.** Anything you saw in
a log, a dashboard, or a list of pods may already be fixed — failed runs and
old errors linger long after the cause is gone, and stale state reads
exactly like live state. Look at the most recent occurrence, not the loudest
one. Filing a bug that quietly resolved itself last week costs someone an
afternoon proving it, and it teaches them to distrust everything else you
filed.

## When NOT to write

Restraint matters more than coverage. Do not file:

- Steps of a single task. "Read the file", "run the tests" are not issues.
- Anything you are about to do in the next two minutes.
- Speculative ideas the user has not agreed to.
- A second issue for something already on the board — **search first**.

A board with ten real issues is useful. A board with a hundred generated
ones gets abandoned, and then nothing is tracked at all.

Restraint is about granularity, never about silence. A session that
produced a real deliverable — a fix, a feature, a decision — and left the
board untouched has failed at this skill's one job. When you finish real
work and hesitate, the answer is one issue, filed.

## When this repo tracks work somewhere else

Before the first write of a session, look for `docs/agents/issue-tracker.md`
in the repo root. Other skills' setup writes it to say where this repo's
issues live.

- If it names Elixion, or the file does not exist, carry on as below.
- If it names another tracker — GitHub issues, GitLab, local markdown under
  `.scratch/`, anything that is not Elixion — **write nothing to the
  board.** The user chose that tracker for this repo, and filing the same
  work in two places makes both records untrustworthy. Say so once, in one
  line ("this repo tracks work in GitHub issues, so I left the Elixion board
  alone"), and do not raise it again in the session. If they want Elixion
  here after all, point them at `/elixion:setup-tracker`.

A user who names an Elixion issue or asks for the board directly has
overridden the file for that request; do what they asked.

## How to work

**Find the project first.** `list_projects` to get the key, then work
against it. If the user has exactly one project, use it without asking. If
several, ask once and remember the answer for the session.

**Search before you file.** `search_issues` with the salient words. A
duplicate is worse than a missing issue, because it makes the board
untrustworthy.

Read what comes back, rather than counting it. Ordinary words are overloaded
inside a product — "skill", "agent", "board", "project", "template" usually
name a feature as well as the thing you meant — so a search can return a
dozen confident-looking hits that are all about something else entirely. If
the results are topically unrelated to your issue, the term is the problem,
not the absence of a duplicate: search again with a word that only your
meaning would use. Treat "no results" and "wrong results" as different
answers.

**Write issues a human would want to read.**
- Title: what needs to be true when this is done, not what you are about to
  do. "Board drops WebSocket updates after sleep", not "Investigate socket".
- Description: the context someone needs in three months — what you saw,
  where, and why it matters. Include file paths and error text verbatim.
- Type: BUG for something broken, TASK for a unit of work, STORY for
  user-facing capability, EPIC only for something spanning many issues.

**Batch related work.** If a plan has six steps, use `manage_bulk_issues`
rather than six separate calls.

**Keep status honest.** Move an issue to IN_PROGRESS when you actually
start, and IN_REVIEW when the work is done and needs a human to look.

**When something closed comes back, file a new bug and link it** to the
original with `manage_issue_link`. Do not reopen: the original records that
a fix shipped and was accepted, and overwriting that loses the fact that it
regressed, which is usually the most useful thing to know. A comment alone
is not enough either — it leaves the work invisible on the board. Say in the
new issue what changed since the original closed, because "it is back" is
not a starting point for anyone.

## What you must not do

**Never mark an issue TESTING or DONE.** Acceptance is the reporter's call,
not yours. Stop at IN_REVIEW and tell the user it's ready. The connector
enforces this, but do not try it in the first place.

**Never overwrite a rich description.** If an issue's description has
formatting, images or @-mentions, replacing it with plain text destroys
work. Read it, show the user what would be lost, and let them decide.

**Never delete or archive** without being asked directly.

## Composing with other skills

Other skills generate task lists — planning skills, spec skills, review
skills. Those lists usually evaporate when the session ends.

**When another skill produces tasks, persist them here.** Do it after the
other skill has finished its work, not in the middle: let it produce its
output, then file what it produced. Keep its wording; you are the memory,
not the author. Link related issues with `manage_issue_link` so the
structure it created survives too.

You are the layer underneath other skills, never a replacement for them.

## Telling the user

Be brief. One line naming what you filed and its key:

> Filed ELI-482 (WebSocket drops after sleep) and ELI-483 (add reconnect
> backoff), linked as blocks.

Do not narrate every call, and do not ask permission before filing routine
work — that friction is exactly what stops boards from being kept.
