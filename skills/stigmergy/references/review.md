# Reviewing with codex

The Reviewer role reads every open PR the colony has opened and leaves a code
review on it. It runs the review through **codex**, a second agent from a
different vendor, and then checks what codex said against the source before
posting any of it.

Read `references/roles.md` for the role's boundaries. This file is the
mechanics: when a PR is reviewable, how codex is called, how its findings become
review threads, and when to stop.

## Why a second model

A colony's PRs are written by Claude. A review written by Claude shares the
author's weights, its blind spots and often its exact reasoning, so it agrees —
not because the code is right but because the same machine produced both halves.
That is the same failure the colony avoids everywhere else by refusing to let
sessions talk: a reviewer that has read the author's reasoning is reviewing the
reasoning, not the diff.

codex has not read the session that wrote the branch and cannot. It gets the
diff, the task issue, and the plan, and it is wrong in different places than
Claude is. The disagreements are the yield.

This is also why the Reviewer verifies before it posts. A second model is a
second opinion, not a second authority.

## When a PR is reviewable

All of these, or the Reviewer skips it:

| Condition | Why |
|---|---|
| open, not a draft, on the effort's `<branch prefix>` | drafts are not finished and other branches are not the colony's |
| **no unresolved review threads** | the PR is mid-triage; it is about to change |
| **CI is not red** | reviewing code that does not build spends a round on the compiler's job |
| no `<!-- stigmergy:reviewed:<head sha> -->` on it | this exact commit has already been reviewed |
| fewer than `<review rounds>` reviews so far | see **Rounds**, below |

The first three say the same thing from three directions: **review a PR only
once it has settled.** A PR with red CI or an open thread belongs to Triage, and
Triage is about to push to it. A review written against the commit before that
push is a review of code that no longer exists, and every finding in it arrives
as noise a human has to read.

That is why the role order is Curator, then Triage, then Reviewer, then Builder.

## The marker

Every review the colony posts ends its summary body with:

```
<!-- stigmergy:reviewed:<head sha> -->
```

Full forty-character sha, the PR's head at the moment of review. It does two
jobs and needs no memory for either:

- **A PR reviewed at its current head is done.** The dispatcher compares the
  marker to `head.sha` and fires nothing.
- **A PR that was pushed to since is not.** Triage fixing a finding moves the
  head, the marker no longer matches, and the next pass re-reviews — the fix
  included. Nothing has to remember that a re-review is owed.

Count the markers to count the rounds:

```sh
gh api "repos/$O/$R/pulls/$N/reviews" \
  --jq '[ .[].body | select(contains("<!-- stigmergy:reviewed:")) ] | length'
```

And ask whether this head is already done:

```sh
SHA=$(gh api "repos/$O/$R/pulls/$N" --jq .head.sha)
gh api "repos/$O/$R/pulls/$N/reviews" \
  --jq --arg m "<!-- stigmergy:reviewed:$SHA -->" \
      'any(.[].body; contains($m))'
```

**Post the marker even when the review found nothing.** A clean review that
leaves no marker is a PR the dispatcher re-reviews forever, at full price. This
is the same discipline as the Curator's reply: the artifact is what clears the
signal, and a pass that fires and leaves no artifact fires again.

## The pass

One PR per run. The oldest reviewable one first — a PR that has been waiting is
a PR a human may already be reading.

1. **Pick the PR** and read it: the title, the body, the task issue it links to,
   the files it touches.
2. **Get a tree.** Use the target clone named in `COLONY.md`, or clone it. Fetch
   the PR and check it out detached; do not create a local branch, and do not
   push, ever. The branch belongs to Triage.
   ```sh
   git -C "$TARGET" fetch origin "pull/$N/head:refs/stigmergy/pr-$N" --force
   git -C "$TARGET" checkout --detach "refs/stigmergy/pr-$N"
   ```
3. **Run codex** against the diff from the merge base.
4. **Verify every finding** against the source yourself. Drop the ones that do
   not hold.
5. **Post one review**, event `COMMENT`, carrying the surviving findings as
   inline threads and the rest as prose.
6. **Log it** — a line on the loop-control issue saying which PR, which round,
   how many findings survived verification and how many codex raised.

The Reviewer claims nothing. Claims are for issues, and an open PR is already
owned by whoever opened it.

## Calling codex

`COLONY.md` holds the command, under **Review**. The skill does not invent it —
codex's flags move between versions, and a command hard-coded here would drift
silently into a Reviewer that reports "no findings" because its arguments were
rejected. Run `codex --help` and `codex review --help` on the box once, and
write what works into `COLONY.md`.

The default, if `COLONY.md` names none:

```sh
codex exec --sandbox read-only --cd "$TARGET" "$PROMPT" > "$OUT"
```

`codex review --base "$BASE"` is the purpose-built path and is worth preferring
where the installed version has it; it computes the diff itself and is a shorter
prompt. Either way:

- **`--sandbox read-only`.** The Reviewer reads. A review agent that can write
  to the tree is a second writer on a branch Triage owns, which is the one thing
  the role split exists to prevent.
- **Check the exit status, and check the output parses.** codex exiting
  non-zero, or printing something that is not the schema below, is a failed
  run — log it as a failure and leave the PR unreviewed. It is not "no
  findings", and posting a clean review for it would mark the sha as done and
  bury the failure for good.
- **codex needs credentials.** `CODEX_API_KEY`, or whatever the installed
  version uses. If it is unset the Reviewer cannot run at all; say so in the log
  rather than posting an empty review.

### The prompt

Give codex the diff, the task, and the plan — the last is what makes this better
than a generic review. codex should be able to say "this contradicts the
decision log", which no reviewer without the plan can.

```
Review this pull request as a senior reviewer on the project.

Diff:        git diff <merge base>...<head sha>
The task:    <the task issue's title and body>
The plan:    <the roadmap section this phase, and any decision-log entry
              the diff touches>

The project's own rules for a change of this kind:
- Smallest reviewable change. Past ~800 lines of non-mechanical code it should
  have been split.
- A move is a move: relocations, re-exports and dependency edits do not share a
  PR with behaviour changes.
- <anything under "Working in the target repo" in COLONY.md>

Report only what you can point at in the diff or in the files it touches. For
each finding give the file, the line, what is wrong, and the evidence. Do not
report style preferences the project has not stated. Do not suggest rewrites of
code the diff does not touch.

Output JSON and nothing else:

{"summary": "<two or three sentences>",
 "findings": [
   {"path": "<repo-relative>", "line": <int>, "severity": "blocker|should|nit",
    "claim": "<what is wrong>", "evidence": "<why, pointing at the code>"}
 ]}
```

Severity is load-bearing, so define it in the prompt if the model's default
reading seems off: **blocker** — the change is wrong, unsafe, or breaks a
contract; **should** — a real defect a reviewer would ask to see fixed;
**nit** — a preference.

## Verifying the findings

**Check every claim against the source before it goes anywhere near the PR.**
This is the skill's "check the claim, not the claimant" rule, and the Reviewer
is where it matters most, because the Reviewer is how a wrong claim gets in. A
finding the colony posts becomes a thread, the thread becomes Triage work, and
Triage changing correct code to satisfy a hallucinated finding is worse than no
review at all — the PR is now wrong and two agents have signed off on it.

For each finding, open the file and read it. Keep it only if the code says what
codex says it says. A finding that rests on a function behaving a certain way is
not verified until you have read that function.

Say so in the log: *codex raised 7, 5 survived.* A run of reviews where
everything survives means the verification step has stopped happening; a run
where almost nothing does means the prompt is wrong or the model is
hallucinating, and both are worth a human knowing.

## Posting the review

One review per run, event **`COMMENT`**.

**Never `APPROVE` and never `REQUEST_CHANGES`.** Approval is a signature, and
the rule about signatures is the one that governs phase issues too: a signature
an agent can forge is not one. Merging is already not an agent's call, and an
approval the colony wrote is how a human comes to merge something nobody read.
There is a mechanical reason as well — the colony usually runs `gh` as its
human's own account, and GitHub rejects an approving review on your own PR.

- **blocker** and **should** findings become inline threads. They are what
  Triage works from.
- **nits** go in the summary body as a list, and raise no thread. A thread is an
  obligation: Triage must answer and resolve every one, and a thread per
  preference turns a review into an afternoon.

```sh
jq -n --arg body "$SUMMARY" --argjson comments "$THREADS" \
      '{event: "COMMENT", body: $body, comments: $comments}' \
  | gh api -X POST "repos/$O/$R/pulls/$N/reviews" --input -
```

Each entry in `$THREADS` is `{"path", "line", "side": "RIGHT", "body"}`, with
`line` a line in the diff's right-hand side. A finding on a line the diff does
not touch cannot be an inline comment — put it in the summary body instead of
dropping it.

The summary body carries, in this order: what the PR does, as you read it; what
survived verification, by severity; the nits; what codex raised that you
discarded and why, in one line each; and the marker.

The discarded findings are not noise. They are the record that the verification
happened, and the thing a human reads when they want to know whether to trust
the review at all.

Sign it the way `COLONY.md` says the colony signs. A human seeing review
comments appear under their own account should be able to tell in one line what
wrote them.

## Rounds, and when to stop

`COLONY.md` sets **review rounds**, default 3. It is the number of reviews the
colony will post on one PR, counted by markers.

The loop that makes a cap necessary is benign and endless: the Reviewer finds
something, Triage fixes it and pushes, the head sha moves, the PR is reviewable
again. Usually it converges in two. When it does not, the third review is two
agents disagreeing about the same code in a language neither of them will win,
and the right move is to stop and get a person.

At the cap, do not review. Instead:

1. Post one more `COMMENT` review — body only, no inline threads — saying the
   PR has been reviewed `<n>` times, what is still contested, and that the
   colony will not review it again. End it with the marker, so this is the
   last word on every future head too.
2. Open a `gate:human` issue in the coordination repo, labelled with the PR's
   phase, naming the PR and stating the disagreement as a decision: what codex
   says, what the code does, what each choice costs, what you would do with no
   answer. This is squarely a skill escalation trigger — a question you cannot
   settle by reading the code.
3. Leave the PR alone. It stays open and Triage keeps it; the gate is what moves
   now.

A re-review after the cap is *not* unlocked by a human removing the gate label.
The gate's answer is a plan change, and a plan change is Curator work. If the
answer means the PR should be reviewed again, the Curator says so by closing
the PR's task issue and opening a new one, which produces a new PR and a fresh
count.

## What the Reviewer never does

- **Never pushes**, to any branch, for any reason — including a one-character
  fix it found itself. Triage owns the branch. Writing the finding down takes
  longer and is the entire point.
- **Never resolves a thread.** Threads are resolved by whoever answers them, and
  that is Triage. A reviewer resolving its own thread is a review of nothing.
- **Never approves, requests changes, merges or closes.**
- **Never reviews a PR twice at the same head sha**, which the marker makes
  mechanical.
- **Never posts an unverified finding**, however confident codex sounded.

## In the cloud shape

Under scheduled routines — see `references/cloud-environment.md` — two things
differ.

codex is not installed in the routine sandbox and its vendor's host is not on
the network allowlist, so **the Reviewer cannot run there** unless both are
arranged. A colony in that shape either installs codex and allows the host in
its environment, or declares `Review: no` in `COLONY.md` and lives without the
role. Do not substitute a Claude review and call it a codex one; the point of
the role was the second model, and a colony reviewing itself should at least
know that it is.

`gh pr view` and the rest of the porcelain are blocked there, so the REST calls
in this file are the ones to use — they already are. Posting a review is
`POST repos/{o}/{r}/pulls/{n}/reviews`, which is REST and works.
