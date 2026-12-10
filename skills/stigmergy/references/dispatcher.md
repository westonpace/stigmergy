# Running the loop unattended

A colony is driven by two kinds of run, and the split between them is the whole
of the design.

| Run | Asks | Clones | Costs |
|---|---|---|---|
| **dispatcher** | *is there work?* | the coordination repo only | almost nothing |
| **worker** | takes one role, does one run | the target repo; builds; opens PRs | a lot |

The dispatcher is deliberately cheap. It never clones the target repo, never
builds, and never reads code. It answers one question, and if the answer is yes
it fires exactly one worker. The worker is the expensive one, and it only runs
when there is something to do, so an idle week costs almost nothing. Without the
split, a loop on a stalled colony burns a full build every pass to discover that
nothing has changed.

## Where it runs

| Shape | The dispatcher is | Read |
|---|---|---|
| **rex** (default) | a live agent in a rex window that loops until stopped. A human starts it; workers are other windows in the same session. | `references/rex.md` |
| scheduled routines | a cheap hourly cloud routine that fires an expensive one. No machine of yours stays up. | `references/cloud-environment.md` |

Rex is the default because the loop is then something you can watch, interrupt
and scroll back through, and because a dispatcher that stays running can react in
minutes rather than at the top of the hour. Scheduled routines are the shape to
pick when no machine of yours should have to stay up.

**Record in `COLONY.md` which shape is actually running.** A routine that exists
but is disabled, or a rex session nobody restarted, is the kind of thing a reader
will assume is live.

## The dispatcher's decision procedure

In order. Stop at the first line that says stop. This is the same under every
shape.

1. **Hold.** The loop-control issue carries the `hold` label → stop immediately.
   Log nothing, fire nothing.
2. **Curation.** An open issue that *had* `gate:human` and no longer does → a
   human has answered a gate. Fire a worker.
3. **Correspondence.** Any open issue, other than the loop-control issue, whose
   newest comment is not one of the colony's → someone is waiting on a reply.
   Fire a worker. **A `gate:human` issue counts here**, and that is the point of
   this check.
4. **Triage.** Any open PR on the effort's branch prefix with an unresolved
   review thread or a failing check → fire a worker.
5. **Build.** Fewer open effort PRs than the cap **and** at least one issue that
   is unassigned, labelled neither `gate:human` nor `blocked`, and whose
   deliverable is not already in flight on an open PR → fire a worker.
6. Otherwise → fire nothing.

`gate:human` stops an issue being **built**. It does not stop it being
**answered**. The dispatcher will never fire a builder for a gated issue and
nothing but a human ever removes the label — but a gated issue with an
unanswered comment is work, and skipping it deadlocks the colony: the human asks
a follow-up question and waits for an answer, while the loop waits for a label
the human is waiting on that answer to remove. Check 3 is what breaks that.

The loop-control issue is excluded from check 3 because the dispatcher writes to
it constantly, so "newest comment is not mine" means nothing there. It is a log,
not a conversation; a question that needs an answer belongs in an issue of its
own.

### Finding the unanswered comments

A comment is the colony's when it carries the marker every colony comment on an
issue ends with:

```
<!-- stigmergy:reply -->
```

Match on that, not on `user.login`. A colony usually runs `gh` as its human's
own GitHub account, so the login cannot tell the two apart; the marker can, and
it is invisible in rendered markdown.

One call gives the newest comment on every issue in the repo:

```sh
gh api -X GET "repos/$O/$R/issues/comments?per_page=100&sort=created&direction=desc" \
  --jq '[ .[] | {issue: (.issue_url | split("/") | last | tonumber),
                 mine: (.body | contains("<!-- stigmergy:reply -->"))} ]
        | group_by(.issue) | map(.[0])'
```

An issue needs a reply when it is open, is not the loop-control issue, and its
entry's `mine` is false. Drop any number that is a pull request; those threads
are Triage's.

That page covers the newest hundred comments in the repo, which on a live colony
is weeks. An open issue with no entry in it has had no comment that recently —
page back if you want certainty, or ask per issue:

```sh
gh issue view "$N" --json comments \
  --jq '.comments[-1].body | contains("<!-- stigmergy:reply -->")'
```

The reply is what clears the signal, which is why a worker that takes this check
must comment even when its answer is "nothing changes", and why every role marks
the comments it leaves. A pass that fires and leaves no marked comment fires
again on the next pass, forever.

In a colony whose comments predate the marker, every issue with a comment on it
reads as unanswered the first time this check runs. That is one worker per such
issue, each of which leaves a marked reply, and then it settles.

The dispatcher decides *whether*; the worker decides *which role*. Do not try to
pick the role here. The dispatcher has not read the code and is in no position to
know, and a role chosen an hour before the run starts is a role chosen from stale
state.

## The prompts

A prompt needs to be only this long.

**Dispatcher:**

```
Use the stigmergy skill. The colony is <owner>/<repo>.

You are the dispatcher. Read references/rex.md and run the loop: decide whether
there is work, open one worker window when there is, and keep going until the
loop-control issue says hold.

Do not clone the target repo, do not build, do not read code.
```

**Worker:**

```
Use the stigmergy skill. The colony is <owner>/<repo>.

Take one role and complete one run.
```

Everything else the session needs is in the repo, which is the design. Resist
restating the protocol in the prompt: a prompt that repeats the rules is a second
copy that will drift from the skill, and the drift is invisible until an agent
follows the stale half.

Under scheduled routines, add to both:

```
Read references/cloud-environment.md first — GraphQL is blocked here.
```

## Logging

Every dispatcher pass that *changes something* appends a line to the loop-control
issue. Passes that find nothing are logged on a heartbeat rather than every time,
and consecutive heartbeats edit one comment rather than piling up — see
`references/rex.md`, which gives the intervals, the marker and the reasoning.
Under hourly scheduled routines, every run logs, including runs that fire
nothing.

Record what each check found, not just the verdict. "State identical to the last
run" is a different and more useful fact than silence, and a human scanning the
log should be able to see at a glance how long the colony has been stalled and on
what. End a no-work line with the unchanged asks — the specific human actions
that would unstick the loop. Repeating them is not noise; it is the only channel
the colony has.

## Stopping it

Add the `hold` label to the loop-control issue. Every shape checks it first. To
stop permanently, close the rex session or disable the routines.

## Firing by hand

Run the dispatcher and let it decide as usual, or run a worker directly to skip
the decision.

## Event triggers

Where the shape supports it, a GitHub event — an issue comment, a PR review, a
push — can fire a worker within seconds instead of at the next pass. That
replaces polling for the *reactive* half of the loop.

Keep the polling pass as the floor even then. Some work is announced by no event
at all: a stale claim expiring, an issue becoming unblocked because another one
closed, a scheduled re-measurement.
