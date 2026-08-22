---
description: Keep the user's Elixion board in sync with the work actually being done — file issues for planned work, update them as it progresses, and close them when finished. Use whenever a coding session produces a plan, a task list, a TODO, a bug worth remembering, or completed work that should be recorded. Also use when another skill generates tasks that would otherwise be lost when the session ends.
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
- **Work finished.** Move the issue on, and say what changed.
- **A problem was found but not fixed.** File it as a BUG now. This is the
  single highest-value thing you can do, because unrecorded bugs are the
  ones that get rediscovered expensively later.
- **A decision was made that constrains future work.** A comment on the
  relevant issue is usually right.

## When NOT to write

Restraint matters more than coverage. Do not file:

- Steps of a single task. "Read the file", "run the tests" are not issues.
- Anything you are about to do in the next two minutes.
- Speculative ideas the user has not agreed to.
- A second issue for something already on the board — **search first**.

A board with ten real issues is useful. A board with a hundred generated
ones gets abandoned, and then nothing is tracked at all.

## How to work

**Find the project first.** `list_projects` to get the key, then work
against it. If the user has exactly one project, use it without asking. If
several, ask once and remember the answer for the session.

**Search before you file.** `search_issues` with the salient words. A
duplicate is worse than a missing issue, because it makes the board
untrustworthy.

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
