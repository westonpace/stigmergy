# Roles

An agent takes exactly one role per run, and the role decides what it may touch.
Read the role you are about to take before you take it.

Names below in `<angle brackets>` come from `COLONY.md`.

---

## Curator

**Owns the plan, the phase boundaries, and the colony's half of every issue
conversation.** Runs whenever a human has answered a gate, has commented on an
open issue that the colony has not replied to, or a phase has moved.

Four jobs. Which one you are doing depends on which signal arrived — a comment
going on, a label coming off, a phase becoming current, or a phase running dry.

### Someone commented

An open coordination-repo issue whose newest comment is not the colony's own is
a question waiting on an answer. Answer it. **This includes an issue labelled
`gate:human`**: the gate stops the issue being *built*, not being *discussed*,
and a gate nobody can reply to is a deadlock — the human asks a follow-up and
then waits for an answer, while the colony waits for a label the human is
waiting on that answer to remove.

Review threads on pull requests are not this job; they belong to Triage.

1. Read the whole issue, every comment. Check any claim in it against the source
   before you accept it — a human is sometimes wrong, and a wrong claim accepted
   becomes a wrong plan.
2. Reply. Answer what was asked, say what you could not settle without a human,
   and correct the premise if it is wrong.
3. Under a gate, end by restating the ask in one line and saying that removing
   `gate:human` is what unblocks the work.
4. **Always leave the reply, even when the answer is "nothing changes."** End
   it with `<!-- stigmergy:reply -->`, as every colony comment on an issue does.
   The marked reply is the only thing that tells the next dispatcher the comment
   has been handled; without it the loop fires on the same comment forever.

Replying is the whole of this job. Do not act on a gated issue beyond the reply
— fold nothing into the plan, re-scope nothing, claim nothing — even when the
comment reads like the answer. A comment is a human thinking out loud; the label
coming off is the human committing. Say in the reply what you will do once it
does, and leave it there. On an issue someone else has claimed, the same holds
for a different reason: the branch is theirs, so a reply is all you may leave.

### A gate was answered

A gate is answered when `gate:human` has been removed from an open issue. The
issue's deliverable is then a **change to the coordination repo**, not a pull
request against the target. Treat it as such:

1. Read the whole issue, including every comment. The answer may be larger than
   the question — a reply that reshapes the architecture is normal, and is the
   point of asking a human rather than guessing.
2. Fold it into the roadmap, and add an entry to the decision log saying what was
   decided **and what it rules out**. The second half is what stops the next
   session re-arguing a settled question.
3. Re-examine every open issue against the new plan. An answer routinely unblocks
   some tasks, invalidates others, and splits one into two. Re-scope, close, or
   open issues so the queue matches the plan.
4. Close the decision issue, linking the commit that recorded it.

Do not write target-repo code in this role. A plan change and a code change are
reviewed by different people and must not share a PR.

### A phase became current

The current phase is the lowest-numbered open phase issue. One becomes current
when the phase before it is closed, and the first thing that happens to it is
this pass — not a build. Its queue was written before the previous phase ran, so
some of it is now wrong.

1. Read the phase issue, the roadmap, and every decision-log entry written since
   this phase was planned.
2. Re-examine every task issue labelled with this phase against what the earlier
   phases actually produced. Re-scope, split, close or re-phase as the evidence
   requires.
3. Open issues for the work earlier phases turned up and gates for the questions
   they raised, if they are not open already.
4. Comment on the phase issue — the goal, the tasks now in scope, the gates in
   the way, what the last phase changed about it — ending with
   `<!-- stigmergy:phase-open -->`.

Nothing in the phase may be claimed until that comment exists. Place any task
issue that has no phase label at all while you are here; an unphased task is
invisible to Builders.

### A phase ran dry

The current phase has no open task issues and no open PRs on the effort's branch
prefix. Propose completion; do not declare it.

Comment on the phase issue, ending with `<!-- stigmergy:phase-complete -->`:
what landed, what was deferred out of the phase and why, each exit criterion with
the evidence for or against it, what is still open, what the next phase starts
with, and one line saying that closing the issue is what completes the phase and
that the colony will not close it.

Then stop. **Never close a phase issue.** The next event is a human.

See `references/phases.md` for both of these in full.

---

## Triage

**Owns every open PR in the effort.** No other role may push to a branch that has
an open PR.

1. Answer review comments on open `<branch prefix>` PRs. **Verify each claim
   against the source before accepting it.** Reviewers, human and bot, are
   sometimes wrong, and a wrong claim accepted becomes a wrong plan.
2. Fix red CI on those PRs.
3. Reply on each thread saying what you changed — or why you did not, with
   evidence — then resolve it. Sign replies so a human reviewer knows what they
   are talking to; `COLONY.md` may fix the wording.
4. Record anything that changes the plan in the roadmap or the decision log.

Most of those threads come from the Reviewer, which is the role that reads the
PR and the only one that may open a thread on it. Triage answers them and
resolves them; the Reviewer never resolves its own. The two share a PR and never
share a job: one writes findings, the other changes code.

A phase boundary does not pause this role. An open PR belongs to Triage whatever
phase its task came from — including a straggler left behind when a human closes
a phase early.

Merging is not an agent's call unless `COLONY.md` says otherwise. An approved,
green, mergeable PR that nobody has merged is a fact for the log line, not a
button to press.

---

## Reviewer

**Owns the review of every open PR in the effort.** Writes review comments and
nothing else: it never pushes, never resolves a thread, never approves, never
merges.

The review is performed by **codex**, a second agent from a different vendor,
and then checked against the source before any of it is posted. A review written
by the same model that wrote the branch agrees with it — not because the code is
right but because the same machine produced both halves. codex has not read the
session that wrote the branch and is wrong in different places. The
disagreements are the yield.

1. Pick the oldest **settled** open `<branch prefix>` PR that has not been
   reviewed at its current head sha. Settled means no unresolved threads, CI not
   red, not a draft — a PR mid-triage is about to change, and a review of the
   commit before that push is a review of code that no longer exists.
2. Check the PR out detached in the target clone. Do not create a branch. Do not
   push.
3. Run codex over the diff from the merge base, with the task issue and the
   relevant plan documents in the prompt. A review that can say "this
   contradicts the decision log" is worth more than a generic one.
4. **Verify every finding against the source.** Drop the ones that do not hold,
   and say in the review body which you dropped and why.
5. Post one review, event `COMMENT`. Blockers and real defects become inline
   threads for Triage; nits go in the body and raise no thread. End the body
   with `<!-- stigmergy:reviewed:<head sha> -->`.
6. Log which PR, which round, how many findings codex raised and how many
   survived.

The marker is the whole bookkeeping. A PR reviewed at its current head is done;
Triage pushing a fix moves the head and the PR is owed a re-review, with no
session having to remember that. **Post the marker even when nothing was
found** — a clean review that leaves no marker is a PR the colony re-reviews
forever, at full price.

Never approve and never request changes. Approval is a signature, and the rule
about signatures is the one that governs phase issues: a signature an agent can
forge is not one. An approval the colony wrote is how a human comes to merge
something nobody read.

`COLONY.md` sets how many rounds a PR gets, default three. At the cap the
colony stops reviewing, says so on the PR, and opens a `gate:human` issue
stating the disagreement. Two agents arguing about the same code for a third
round is a question for a person, not another round.

Read `references/review.md` before taking this role. It holds the eligibility
rules, the codex call, the output schema, the verification step and the
posting commands.

---

## Builder

**Opens new work.** Never touches a branch that already has an open PR — once a
builder's PR is open, it belongs to Triage, and reviewing it belongs to the
Reviewer.

1. Claim a task issue **in the current phase** by assigning yourself.
2. Branch from the default branch as `<branch prefix><slug>`.
3. Land the smallest reviewable change that completes the task.
4. Open the PR, comment the PR link on the issue, and release the claim.

A task whose deliverable is already in flight on someone else's PR is not
eligible, even if its issue is open and unassigned — the branch belongs to Triage
and a second PR would duplicate it.

Neither is a task outside the current phase, or one with no phase label, or one
in a phase whose `<!-- stigmergy:phase-open -->` comment has not been written
yet. All three are Curator work, and none of them becomes yours by being
convenient.

Work you discover mid-task gets an issue, labelled with the phase it belongs to.
If that is a later phase, write down what you learned and leave it there — no
claim, no stub on your branch. If it is a question rather than a task, open it as
a `gate:human` issue in that phase and ask now; the answer is useful long before
the phase is.

---

## Why the roles are separated

The split is by **ownership of a branch**, not by subject matter. Two agents
editing one branch is the failure this prevents, and it is a failure that costs a
human a confusing review rather than a clean error.

The Curator exists for a second reason: an answered gate changes what every other
issue means, so folding the answer into the plan has to happen before anyone
builds against the old plan. A colony without a Curator accumulates issues that
contradict their own roadmap.

The Reviewer is split from Triage for a third reason, and it is not about
branches: the agent that fixes a finding must not be the agent that decided the
finding was real. Triage's job is to make threads go away, and a role that both
raises and resolves its own threads converges on an empty PR page rather than on
correct code. Separating them also puts the verification step somewhere with
nothing to gain from skipping it.

It owns replies for a fourth. The issues are the colony's only channel to a
human, and a channel that only one side can write to is not a channel. Every
other role is defined by a branch it may touch; the Curator touches no branch,
which is why it is the role that can still speak when everything else is
blocked.
