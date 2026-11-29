---
name: resume-work
description: Start a working session on Charts of Pie — read memory and proj-mgmt, check open PRs and CI, sync the branch, and pick the next unit of work. Use at the start of every session, or when the owner says "resume", "continue", "next step" or "pick up where we left off".
---

# Resume work

Get from a cold start to "working on the right thing" in a few minutes, without asking the owner
what was going on. Report back briefly, then start the work unless step 5 says to ask.

## 1. Read memory (in this order)

1. `memory/INDEX.md` — what each memory file holds.
2. `memory/handoff.md` — where the last session stopped, the **next unit of work**, open PRs.
3. `memory/owner.md` — how the owner wants to work and be asked.
4. `memory/gotchas.md` — before running any test or touching CI.
5. `memory/decisions.md` — only for the area you will change.

## 2. Read the plan of record

- `proj-mgmt/BOARD.md`: the "Next" / "Now" tables give the current priority.
- The story or feature file for the next unit (linked from the hand-off and the board): its
  acceptance criteria are the definition of done.
- The research note it cites (`proj-mgmt/research/R-*`) when you need the reasoning.

If the hand-off and the board disagree, the board wins (it changes with the work); say so in your
report and fix the hand-off at `/wrap-up`.

## 3. Check the live state

Run these together (they don't depend on each other):

```bash
git fetch -q origin master && git status -sb | head -3 && git log --oneline -3 origin/master
gh api 'repos/Dima11235813/chartsOfPie/pulls?state=open' --jq '.[] | "#\(.number) draft=\(.draft) \(.head.ref) — \(.title)"'
gh api repos/Dima11235813/chartsOfPie/commits/$(git rev-parse origin/master)/check-runs --jq '.check_runs[] | "\(.name) \(.conclusion)"'
```

- **master red?** That is the first unit of work (find the cause; see `memory/gotchas.md`).
- **One of our own PRs open** (branch named in the hand-off)? Finish it before anything new:
  subscribe to its activity, fix CI, merge when green.
- **New PRs from other sessions** not in the hand-off: note them; if one overlaps the next unit,
  tell the owner before building on top of the same files.

## 4. Prepare the branch and tools

- Restart the working branch from master if its last PR merged:
  `git checkout -B <branch> origin/master` (branch name from the session instructions).
- Fresh container: `npm ci` at the repo root before any test (gotchas).
- Confirm the baseline once: `npm run check` (unit tests, lint, types, build). Run Playwright only
  after it finishes, never alongside.

## 5. Pick the next unit of work

In order of precedence:

1. Something the owner just asked for in this conversation.
2. A red master or one of our open PRs (step 3).
3. The hand-off's "Next unit of work", if the board still lists it as `ready`/`in-progress`.
4. The first `ready` story in the board's "Next" table, then the first `backlog` one there.

Ask the owner (one structured question, options, recommended first — see `memory/owner.md`) only
when the choice is genuinely theirs: two plausible next units with different value, a creative
choice the story leaves open, or work that would overlap another session's open PR. Otherwise
state what you picked and why in one line, and start.

## 6. Work the unit

Follow CLAUDE.md (rules 1–10) and the relevant skill (`add-visualization`, `add-scale`,
`proj-mgmt`, `verify-parity`). One slice → one PR → CI green → merge → restart the branch.
Update the story's status in the same commit as the code (rule 7).

## 7. End of session

Run `/wrap-up` before stopping, so the next `/resume-work` starts from a true hand-off.
