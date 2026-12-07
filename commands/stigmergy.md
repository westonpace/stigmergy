---
description: Take a turn at a stigmergy colony — read the coordination repo, pick one role, do one run.
argument-hint: "[owner/repo or path to the coordination repo]"
---

Use the **stigmergy** skill and complete one run at a colony.

The colony is: $ARGUMENTS

If that is empty, the colony is the repository in the current working directory.
If it is an `owner/repo` spec, work through `gh` without cloning unless a role
you take needs a working tree.

Follow the skill exactly:

1. Read `COLONY.md`, then the plan documents it names, then the open issues with
   their labels and assignees. If there is no `COLONY.md`, stop and offer to
   found the colony (`references/setup.md`) instead of guessing.
2. Check the loop-control issue for `hold`. If it is there, stop and say so.
3. Take exactly **one** role — Curator, then Triage, then Builder, whichever has
   work first — and do only that role's work.
4. End the run by updating the issue you touched and appending one line to the
   loop-control issue, even if you did nothing.

Report back in a few lines: the role you took, what you changed, and what a human
would have to do to unstick the loop.
