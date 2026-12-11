# Running the loop on rex

[Rex](https://www.superlogical.com/rex/docs/what-is-rex) is a terminal whose
sessions live on a server and keep running when every client disconnects. That
makes it a good host for a colony: the loop survives closing your laptop, and
each agent gets a real terminal you can watch and scroll back through.

In this shape there is no cron and no scheduled routine. A human opens a rex
session, starts an agent in it, and that agent **becomes the dispatcher** and
stays running. Every worker it fires is a new window in the same session.

```
rex session  "colony: lance-index-plugins"
├── window 1  dispatcher   ← the loop. Long-lived. You started it by hand.
├── window 2  worker-41    ← one run. Exits when the run ends.
└── window 3  worker-39    ← a finished run, kept so you can read it.
```

## Rex in one page

| Thing | Is | Addressed by |
|---|---|---|
| session | a group of related work; one colony | `-s` |
| window | a tab in a session; one agent run | `-w` |
| block | a pane in a window; the terminal itself | `-b` |

Every one has an ID that never changes (`block:01a10d99-…`) and an optional
label you choose. A target resolves in this order and stops at the first match:
full ID, then case-insensitive label, then **position counting from one**, then
an ID suffix of at least four characters.

That third rule is a trap. **Never label a window something that could be read
as a position** — a window labelled `3` is unreachable, because `-w 3` finds the
third tab first. Label worker windows `worker-<issue>`.

Rex sets two variables in every terminal it opens:

| Variable | Holds |
|---|---|
| `REX_BLOCK` | the ID of this terminal's own block |
| `REX_SERVER` | the address of the server running it |

Anywhere a command takes a session you may pass a block ID instead, and rex uses
the session that holds it. So **`-s "$REX_BLOCK"` always means "this session"**,
which is how the dispatcher names its own session without knowing its label. Use
it on every command; a dispatcher that relies on the default session breaks the
moment you open a second one.

`REX_BLOCK` is also how an agent knows it is running under rex at all. If it is
unset, you are not in a rex terminal and none of this applies.

Add `--json` to almost any command for stable, parseable output with full IDs.
Exit status: `0` success, `1` failure, `2` bad command line, `3` target not found
or ambiguous, `4` server unreachable, `130` interrupted. `rex wait` and
`rex run --wait` instead return the status of the program they waited on.

## Setup, once per machine

```sh
rex skill setup      # teach Claude Code the rex CLI, and tell each session where it is
rex skill status     # check what is installed
```

The skill it installs is rex's own, not this one. It makes the dispatcher's rex
calls cheaper and more accurate; everything below works without it, just at more
tokens. A session must be **started after** `rex skill setup` runs to pick up its
hook, and Claude Code runs no hooks until you have trusted the folder it starts
in.

## Starting the loop

By hand, once:

```sh
rex new "colony: <effort>" --cwd <path to the coordination repo clone>
```

Then, in that session's one window, start Claude Code and run:

```
/stigmergy <owner>/<repo>
```

The command sees `REX_BLOCK`, takes the dispatcher role, and does not return.
That window is now the loop.

## The dispatcher's pass

One pass, repeated forever. Every step is bounded; nothing in it clones or builds
the target repo.

1. **Read the colony.** `COLONY.md`, the plan documents, the open issues with
   their labels, assignees and newest comment, the open PRs on the branch
   prefix. Coordination repo only.
2. **Check `hold`** on the loop-control issue. Present → stop the loop. Say so
   in the window and exit; do not log, do not fire.
3. **Run the decision procedure** in `dispatcher.md`. It is unchanged by rex.
4. **If there is work, open one worker window** and wait for it.
5. **If there is not,** sleep for the poll interval and start again.

### Opening a worker

One worker at a time. The PR cap governs how much work is in flight; this
governs how much is happening on your machine at once.

```sh
W="worker-$ISSUE"            # never a bare number: -w 3 means "third tab"

rex window new -s "$REX_BLOCK" "$W" \
    --focus=false \
    --keep-open \
    --cwd "$WORKDIR" \
    -- claude --dangerously-skip-permissions -p "$PROMPT"

BLOCK=$(rex block ls -s "$REX_BLOCK" -w "$W" -q --short=false | head -1)
```

| Flag | Why |
|---|---|
| `--focus=false` | the dispatcher's window stays in front. Rex puts a status indicator on the unfocused worker tab, so you can still see it working. |
| `--keep-open` | the terminal survives the agent exiting, so the transcript is still there to read. Without it the window vanishes at the moment you most want to look at it. |
| `--cwd` | the working directory from `COLONY.md`. A worker that starts in the wrong tree is a worker that commits to the wrong repo. |

`$WORKDIR` and the permission flag both come from `COLONY.md`. Do not invent
them.

A worker that takes the Reviewer role needs `codex` on its `PATH` and its
credentials in the environment, and both reach it the same way `claude` does —
through the login shell rex starts the window with. If `codex` lives only in a
file your interactive shell reads, the worker will not find it; the
`--interactive` fix below applies to it too.

#### Quoting and PATH

Rex runs the command through your **login** shell's environment but not its
interactive configuration. Two things follow.

- If `claude` is only on your `PATH` because `~/.zshrc` puts it there, the worker
  window cannot find it. Add `--interactive` to read that file too, or give
  `claude` by absolute path.
- A prompt with newlines or quotes in it is safest as a single argument with
  `--shell=none`, which starts the program directly instead of handing the line
  to a shell to re-parse. Keep the prompt short either way.

The other thing that bites on a first worker: Claude Code refuses
`--dangerously-skip-permissions` when it is running as root. If the worker window
dies instantly, capture it before you look anywhere else.

The worker prompt is the one in `dispatcher.md` and should stay that short. A
prompt that restates the protocol is a second copy of the rules that will drift
from this skill, and the drift is invisible until an agent follows the stale
half.

### Waiting for it

```sh
rex wait "$BLOCK" --for 45m; echo "exit=$?"
```

`rex wait` on a terminal returns the **program's** exit status, not the window's,
so it works with `--keep-open`. Bound it with `--for`: a worker that hangs must
not pin the loop forever. Run it in the background if your agent harness caps
foreground commands below the bound — Claude Code's is ten minutes.

When the wait ends, the repo is the authority on what happened, not the screen:

| Wait ended | What it means | Do |
|---|---|---|
| status `0` | the run completed | read the repo for what changed |
| non-zero | the agent failed or crashed | capture the window, log it, count a failure |
| `--for` elapsed | still running, or hung | read the repo: a claim released or a PR opened says it is further along than the clock suggests |

```sh
rex capture -b "$BLOCK" --trim --unwrap | tail -60
```

Capture is for **diagnosing a failure**, never for reading a run's result. The
one rule still holds: coordinate through the repo. A dispatcher that learns what
happened by reading a worker's screen has started talking to it, and the first
dropped scrollback line is the first wrong plan.

### What the dispatcher may do that no other session can

It watched the worker die. That is positive evidence no other session has, and
it buys exactly two things:

- **Release a dead worker's claim.** If the worker exited non-zero holding an
  assignment with no PR linked, unassign it and say why in the issue. Normally a
  claim is stale only after 24 hours; here the claimant is provably gone.
- **Stop after repeated failure.** Count consecutive non-zero workers. At the
  limit in `COLONY.md` (default three), fire nothing more, write the run of
  failures and the last captured window into the loop-control issue, and idle.
  A crash loop that keeps firing burns money to produce the same stack trace.

### Window hygiene

Finished windows accumulate. Once a worker's outcome is in the repo, keep the
most recent few and close the rest:

```sh
rex window ls -s "$REX_BLOCK" --json
rex window close -s "$REX_BLOCK" "$W"
```

Never close a window you have not logged, and never close the dispatcher's own.

## Logging, at loop speed

A scheduled dispatcher ran hourly and the rule was one log line per run,
including runs that did nothing. A live dispatcher passes every few minutes, and
that rule would bury the loop-control issue under a hundred identical comments a
day.

So the rule changes shape, not purpose. The log must still show a human that the
loop is **alive and stalled** rather than dead. Append a line when:

- a worker is fired, and again when it finishes — what it was for, how it ended;
- the colony's state changes — a gate answered, a PR opened, a queue emptied, a
  phase proposed complete, a phase closed and the next one opened;
- the loop stops, for `hold` or for repeated failure; and
- otherwise, **once per heartbeat interval** (`COLONY.md`, default six hours),
  what each check found, how long the colony has been idle, and the unchanged
  asks — the specific human actions that would unstick it. A heartbeat usually
  edits the previous one rather than appending; see below.

Idle passes in between leave no trace in the repo. They are visible in the
dispatcher's own window, which is the right place for them, because a human who
wants that detail is already looking at the tab.

### The heartbeat is one comment, edited

A heartbeat every six hours is still four comments a day saying the same thing.
So a heartbeat does not always append: **if the last comment on the loop-control
issue is a heartbeat you wrote, edit it in place instead.**

Mark your heartbeats so you can recognise one:

```
<!-- stigmergy:heartbeat -->
```

The marker is invisible in rendered markdown and unambiguous to match on. Find
the last comment and decide:

```sh
COUNT=$(gh api "repos/$O/$R/issues/$N" --jq '.comments')
PAGE=$(( COUNT > 0 ? (COUNT + 99) / 100 : 1 ))     # no comments yet: just append
LAST=$(gh api -X GET "repos/$O/$R/issues/$N/comments?per_page=100&page=$PAGE" --jq '.[-1]')
```

Edit it only if **both** are true: its body carries the marker, and its
`user.login` is yours (`gh api user --jq .login`). Otherwise append a new one.

```sh
gh api -X PATCH "repos/$O/$R/issues/comments/$(jq -r .id <<<"$LAST")" -f body="$BODY"
```

An edited heartbeat must not lose what an appended one would have said, so carry
the span, not just the moment:

```markdown
<!-- stigmergy:heartbeat -->
**Idle since 2026-12-04 09:12Z** — 3d 4h, 412 passes, last checked 2026-12-07 13:20Z.

**Phase 2 of 5** — *extract the index traits* (#7).

Curator: no gate answered since #14, no comment waiting on a reply. Triage: 2
open PRs, both green, no unresolved threads. Reviewer: both reviewed at their
current heads, round 1 each. Builder: queue empty but for #17 and #22, both
`gate:human`.

Unchanged asks:
- #17 — decide whether the v2 manifest keeps the legacy offset field, then
  remove `gate:human`.
- #22 — confirm the benchmark box is free next week, then remove `gate:human`.
- #7 — nothing to close yet; phase 2 is still waiting on #17 and #22.
```

This gives the rule its own invariant, which is what makes it safe: **the last
comment is a heartbeat exactly when the colony has been idle since that comment
was first written.** Anything else — a worker fired, a PR opened, a human
replying — appends, so the next heartbeat necessarily starts a fresh comment and
the old one freezes as the record of that idle stretch. You never edit history;
you only ever extend the present one.

One consequence worth knowing: an edit sends no notification. Only the first
heartbeat of an idle stretch reaches anyone watching the issue, and the hours
after it accumulate silently in the same comment. That is the right trade for a
colony with nothing to report, and it is the reason the asks must stay in the
body — a human who comes looking needs them there, because nothing will have
come to them.

## Stopping it

| To | Do |
|---|---|
| stop between runs, reversibly | add `hold` to the loop-control issue |
| stop now | Ctrl-C the dispatcher window |
| stop everything, including a running worker | `rex kill "<session label>"` |

`hold` is the one to reach for. It is checked at the top of every pass, it works
from a phone, and it leaves a record in the repo of when the loop was stopped and
why — which closing a tab does not.

## Restarts

Rex brings sessions back after a server restart, and Claude Code resumes with
them. Do not rely on it. A dispatcher that comes back mid-pass has no memory of
what it was doing, and that is fine: everything it needs is in the repo, which is
the entire point of the design. It reads `COLONY.md`, the queue and the open PRs,
and carries on.

The one thing to check after a restart is whether a worker window is still live
and whether its issue is still claimed. `rex window ls -s "$REX_BLOCK"` and the
issue's assignee answer both.

## On a dev box, `gh` works properly

`references/cloud-environment.md` says GraphQL is blocked and `gh` porcelain
fails with 403. **That is about the cloud routine sandbox and does not apply
here.** On your own machine `gh issue view`, `gh pr list` and the rest work
normally. Use them; the REST workarounds are slower to write and harder to read.
