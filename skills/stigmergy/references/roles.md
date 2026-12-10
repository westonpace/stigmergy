# Roles

An agent takes exactly one role per run, and the role decides what it may touch.
Read the role you are about to take before you take it.

Names below in `<angle brackets>` come from `COLONY.md`.

---

## Curator

**Owns the plan, and the colony's half of every issue conversation.** Runs
whenever a human has answered a gate, or has commented on an open issue that the
colony has not replied to.

Two jobs. Which one you are doing depends on which signal arrived — a label
coming off, or a comment going on.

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

Merging is not an agent's call unless `COLONY.md` says otherwise. An approved,
green, mergeable PR that nobody has merged is a fact for the log line, not a
button to press.

---

## Builder

**Opens new work.** Never touches a branch that already has an open PR — once a
builder's PR is open, it belongs to Triage.

1. Claim a task issue by assigning yourself.
2. Branch from the default branch as `<branch prefix><slug>`.
3. Land the smallest reviewable change that completes the task.
4. Open the PR, comment the PR link on the issue, and release the claim.

A task whose deliverable is already in flight on someone else's PR is not
eligible, even if its issue is open and unassigned — the branch belongs to Triage
and a second PR would duplicate it.

---

## Why the roles are separated

The split is by **ownership of a branch**, not by subject matter. Two agents
editing one branch is the failure this prevents, and it is a failure that costs a
human a confusing review rather than a clean error.

The Curator exists for a second reason: an answered gate changes what every other
issue means, so folding the answer into the plan has to happen before anyone
builds against the old plan. A colony without a Curator accumulates issues that
contradict their own roadmap.

It owns replies for a third. The issues are the colony's only channel to a
human, and a channel that only one side can write to is not a channel. Every
other role is defined by a branch it may touch; the Curator touches no branch,
which is why it is the role that can still speak when everything else is
blocked.
