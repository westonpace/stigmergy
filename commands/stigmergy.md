---
description: Work a stigmergy colony — run the dispatcher loop when inside rex, otherwise take one turn.
argument-hint: "[owner/repo or path to the coordination repo] [--once | --dispatch]"
---

Use the **stigmergy** skill to work a colony.

The colony is: $ARGUMENTS

If that is empty, the colony is the repository in the current working directory.
If it is an `owner/repo` spec, work through `gh` without cloning unless a role
you take needs a working tree.

## Which mode

Check `REX_BLOCK`. Then:

| | Do |
|---|---|
| `--once` given | one turn |
| `--dispatch` given | the dispatcher loop |
| `REX_BLOCK` set | the dispatcher loop — you are in a rex terminal |
| otherwise | one turn |

Say which mode you picked and why in your first line, before anything else. The
difference between "this window is now the loop" and "this is one run" is the
difference between a terminal you can close and one you cannot.

## Dispatcher loop

Read `references/rex.md` first — it owns the mechanics. Then take over this
window as the colony's dispatcher and do not return:

1. Read `COLONY.md`, the plan documents it names, and the open issues and PRs —
   issues with their labels, assignees and newest comment, phase issues with
   their state. Coordination repo only. Never clone the target, never build,
   never read code.
2. Check the loop-control issue for `hold`. If it is there, stop and say so.
3. Run the decision procedure in `references/dispatcher.md`.
4. Work → open **one** worker window in this rex session and wait for it. No
   work → sleep for the colony's poll interval.
5. Log by the rules in `references/rex.md` — on every change, on a heartbeat
   otherwise, not on every pass.
6. Go back to 1.

Report each pass in the window as a line or two: what you found, what you fired,
what you are waiting on.

## One turn

1. Read `COLONY.md`, then the plan documents it names, then the open issues with
   their labels, assignees and newest comment. If there is no `COLONY.md`, stop
   and offer to found the colony (`references/setup.md`) instead of guessing.
2. Check the loop-control issue for `hold`. If it is there, stop and say so.
3. If the colony runs in phases, find the current one — the lowest-numbered open
   phase issue. Only its tasks may be built; any phase may be planned for.
   `references/phases.md`.
4. Take exactly **one** role — Curator, then Triage, then Reviewer, then
   Builder, whichever has work first — and do only that role's work.
5. End the run by updating the issue you touched and appending one line to the
   loop-control issue, even if you did nothing.

Report back in a few lines: the role you took, the phase you are in, what you
changed, and what a human would have to do to unstick the loop — including, if
the phase is drained, that closing its issue is what completes it.
