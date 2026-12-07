# Roles

An agent takes exactly one role per run, and the role decides what it may touch.
Read the role you are about to take before you take it.

Names below in `<angle brackets>` come from `COLONY.md`.

---

## Curator

**Owns the plan.** Runs whenever a human has answered a gate.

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
