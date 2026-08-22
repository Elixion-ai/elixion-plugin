---
description: Summarise what happened on the user's Elixion board over a period — what moved, what is blocked, what is still open. Use when the user asks for a standup, a status update, a summary of recent work, what they did this week, or what is on their plate.
---

# Standup from the board

Answer from the board, not from memory of this conversation. The board is
the record; the conversation is not.

## Gather

1. `list_projects` — find the project unless the user named one.
2. `get_project_activity_feed` for the period (default: since yesterday, or
   since Friday if today is Monday).
3. `list_issues` filtered to open work assigned to the user.
4. `get_sprint` if a sprint is active — the goal matters for framing.

## Report

Three sections, in this order, and skip any that is empty rather than
padding it:

**Moved.** What changed status, with issue keys. Group by what it adds up
to, rather than listing transitions one by one.

**Blocked or stalled.** Anything IN_PROGRESS that has not moved in several
days, and anything explicitly blocked. This is the most valuable section —
lead with it if the list is long.

**Open.** What is still to do, highest priority first. Cap it at the top
handful and say how many more there are.

## Tone

Write it the way a person gives a standup: short, specific, no filler.
Name issues by key and title so they can be looked up. If nothing moved,
say that plainly rather than manufacturing progress.

If the user asks "what should I work on", answer with one recommendation
and a sentence of reasoning — not a ranked list of everything open.
