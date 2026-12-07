# Running the loop unattended

Two scheduled routines drive a colony. They outlive any one terminal session,
which is the point — a loop that dies when you close your laptop is not a loop.

| Routine | Schedule | Clones | Costs |
|---|---|---|---|
| **dispatcher** | hourly | the coordination repo only | almost nothing |
| **worker** | none — fired on demand by the dispatcher | the target repo; builds; opens PRs | a lot |

## Why two

The dispatcher is deliberately cheap. It never clones the target repo, never
builds, and never reads code. It answers one question — *is there work?* — and if
the answer is yes it fires the worker exactly once.

The worker is the expensive one. It only runs when there is something to do, so
an idle week costs almost nothing. Without the split, an hourly routine on a
stalled colony burns a full build every hour to discover nothing has changed.

## The dispatcher's decision procedure

In order. Stop at the first line that says stop.

1. **Hold.** The loop-control issue carries the `hold` label → stop immediately.
   Log nothing, fire nothing.
2. **Curation.** An open issue that *had* `gate:human` and no longer does → a
   human has answered a gate. Fire the worker.
3. **Triage.** Any open PR on the effort's branch prefix with an unresolved
   review thread or a failing check → fire the worker.
4. **Build.** Fewer open effort PRs than the cap **and** at least one issue that
   is unassigned, labelled neither `gate:human` nor `blocked`, and whose
   deliverable is not already in flight on an open PR → fire the worker.
5. Otherwise → fire nothing.

A `gate:human` issue is never work. The dispatcher will not fire the worker for
one and will not remove the label.

**Every run appends one line to the loop-control issue, including runs that fire
nothing.** Record what each check found, not just the verdict: "state identical
to the last run" is a different and more useful fact than silence, and a human
scanning the log should be able to see at a glance how long the colony has been
stalled and on what.

End a no-work line with the unchanged asks — the specific human actions that
would unstick the loop. Repeating them every hour is not noise; it is the only
channel the colony has.

## One routine or two

Two is the cheaper shape once the worker is on an expensive model, but it is not
the only one. A **single hourly worker** that runs the decision procedure itself
and exits when it finds nothing is simpler, has one fewer moving part, and costs
little more — the cheap path is cheap because it reads only the coordination repo
and never clones the target, not because of which model runs it.

Pick two routines when the worker's model is expensive and the colony is mostly
idle. Pick one when you would rather not maintain two prompts that can drift.
Either way, record in `COLONY.md` which shape is actually running and which
routines are enabled — a routine that exists but is disabled is the kind of thing
a reader will assume is live.

## Launching a run

Point a session at the colony and let the skill do the rest. A routine prompt
needs to be only this long:

**Dispatcher:**

```
Use the stigmergy skill. The colony is <owner>/<repo>.

You are the dispatcher. Decide whether there is work and fire routine
<worker trigger id> exactly once if there is. Do not clone the target repo, do
not build, do not read code. Append your log line to the loop-control issue
either way.

Read references/cloud-environment.md first — GraphQL is blocked here.
```

**Worker:**

```
Use the stigmergy skill. The colony is <owner>/<repo>.

Take one role and complete one run.

Read references/cloud-environment.md first — GraphQL is blocked here.
```

Everything else the session needs is in the repo, which is the design. Resist
restating the protocol in the prompt: a prompt that repeats the rules is a second
copy that will drift from the skill, and the drift is invisible until an agent
follows the stale half.

## Stopping it

Add the `hold` label to the loop-control issue. Both routines check it first. To
stop permanently, disable the routines where they are scheduled.

## Firing by hand

Run the dispatcher and let it decide as usual, or run the worker directly to skip
the decision.

## Event triggers

Where the routine API supports webhook triggers, a GitHub event — an issue
comment, a PR review, a push — can fire the worker within seconds instead of up
to an hour. That replaces polling for the *reactive* half of the loop.

Keep the hourly dispatcher as the floor even then. Some work is announced by no
event at all: a stale claim expiring, an issue becoming unblocked because another
one closed, a scheduled re-measurement.
