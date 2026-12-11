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
3. **Phase opening.** The current phase's issue carries no
   `<!-- stigmergy:phase-open -->` comment, or some open issue that is neither a
   phase issue nor the loop-control issue carries no `phase:<n>` label at all →
   the queue does not yet match the phase. Fire a worker.
4. **Correspondence.** Any open issue, other than the loop-control issue, whose
   newest comment is not one of the colony's → someone is waiting on a reply.
   Fire a worker. **A `gate:human` issue counts here**, and that is the point of
   this check.
5. **Triage.** Any open PR on the effort's branch prefix with an unresolved
   review thread or a failing check → fire a worker.
6. **Review.** Any open, non-draft PR on the effort's branch prefix that has
   **no** unresolved review thread, **no** failing check, fewer than
   `<review rounds>` colony reviews on it, and no review body carrying
   `<!-- stigmergy:reviewed:<its current head sha> -->` → the PR has settled and
   nobody has reviewed this commit. Fire a worker.
7. **Phase completion.** The current phase has no open task issues **and** no
   open effort PRs **and** its phase issue's newest comment does not already
   carry `<!-- stigmergy:phase-complete -->` → the phase is ready to be proposed
   done. Fire a worker.
8. **Build.** Fewer open effort PRs than the cap **and** at least one issue that
   is unassigned, labelled with the current phase, labelled neither `gate:human`
   nor `blocked`, and whose deliverable is not already in flight on an open PR →
   fire a worker.
9. Otherwise → fire nothing.

Checks 3, 7 and 8 are skipped entirely in a colony that declares no phases in
`COLONY.md`; check 8 then drops the phase condition and reads as it always did.
Check 6 is skipped in a colony whose `COLONY.md` says `Review: no`.

Checks 5 and 6 are deliberately mutually exclusive — a PR has a red check or an
open thread, in which case it is Triage's, or it has neither, in which case it
is the Reviewer's. A PR is never both, which is what stops the two roles racing
for the same branch. Check 5 comes first so that a PR settles before anyone
spends a review on it.

`gate:human` stops an issue being **built**. It does not stop it being
**answered**. The dispatcher will never fire a builder for a gated issue and
nothing but a human ever removes the label — but a gated issue with an
unanswered comment is work, and skipping it deadlocks the colony: the human asks
a follow-up question and waits for an answer, while the loop waits for a label
the human is waiting on that answer to remove. Check 4 is what breaks that.

The loop-control issue is excluded from check 4 because the dispatcher writes to
it constantly, so "newest comment is not mine" means nothing there. It is a log,
not a conversation; a question that needs an answer belongs in an issue of its
own.

### Finding the current phase

```sh
gh issue list --label phase --state open --json number,title,labels \
  --jq '[ .[] | {number, title,
                 n: ([ .labels[].name
                       | select(startswith("phase:"))
                       | ltrimstr("phase:") | tonumber ] | first) } ]
        | sort_by(.n) | first'
```

The lowest-numbered open phase issue is the current phase, and `phase:<n>` with
that number is the only label a Builder may work. Phases closed out of order are
not an error to repair; the lowest open one is current regardless.

An empty result means every phase issue is closed. There is then no current
phase, nothing may be built, and checks 3, 7 and 8 all find nothing. Check 6
still runs: a PR left open across the last phase close is still reviewable, and
still Triage's to tend. That is a finished colony, not a stalled one — log it as
such, and say that a human opens the next phase issue or stops the loop.

Phase markers are read the same way as the reply marker, and a phase issue is
*not* exempt from check 4: a human replying under a completion proposal is
waiting for an answer like anyone else. What a human closing the issue does is
make the next phase current, which check 3 then picks up. See
`references/phases.md`.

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

### Finding the reviewable PRs

One call lists the effort's open PRs with the head sha and draft flag:

```sh
gh api -X GET "repos/$O/$R/pulls?state=open&per_page=100" \
  --jq '[ .[] | select(.head.ref | startswith("'"$PREFIX"'"))
              | {number, draft, sha: .head.sha} ]'
```

Then, per PR, the three facts that decide it:

```sh
gh pr view "$N" -R "$O/$R" --json reviewThreads \
  --jq '[ .reviewThreads[] | select(.isResolved | not) ] | length'   # 0 → settled
gh api "repos/$O/$R/commits/$SHA/check-runs" \
  --jq '[ .check_runs[] | select(.conclusion == "failure") ] | length'
gh api "repos/$O/$R/pulls/$N/reviews" --jq '[ .[].body ]'  # markers and rounds
```

Review threads are the one fact with no REST path, so under scheduled routines
the first call becomes `gh api repos/$O/$R/pulls/$N/ccr/review_threads` — see
`references/cloud-environment.md`. On a dev box the porcelain above is right.

The marker tells both halves apart with no memory: a body containing
`<!-- stigmergy:reviewed:$SHA -->` means this commit is reviewed, and the count
of bodies containing `<!-- stigmergy:reviewed:` is how many rounds the PR has
had. Compare that count to `<review rounds>` from `COLONY.md`; at or past it,
the PR is finished with review whatever its head sha says, and what moves it now
is the `gate:human` issue the last review opened. See `references/review.md`.

Note that these PRs live in the **target** repo, not the coordination repo. That
is the one place the dispatcher reads something outside the colony, and it is
still cheap: it reads the PR's metadata and never its diff, never its files, and
never clones anything.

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

Name the current phase in every line — `phase 2 of 5` costs four words and is
the first thing a human scanning the log wants to know. A pass that fires a
completion proposal, and every pass after it until the phase issue closes, should
end with the ask in full: *phase 2 is drained; closing issue #7 completes it.*
That is the one human action the whole loop is waiting on, and it will keep
waiting, silently, until someone clicks.

Name the role a fired worker was fired *for the signal of*, not the role it
took — the dispatcher does not know that. "Fired on an unreviewed PR #312" is a
fact; "fired a Reviewer" is a guess the worker may contradict for good reason.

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
