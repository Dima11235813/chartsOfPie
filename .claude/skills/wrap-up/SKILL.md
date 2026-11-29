---
name: wrap-up
description: End a working session on Charts of Pie — consolidate what happened into memory/ (hand-off, decisions, gotchas, history) and proj-mgmt, and leave everything committed and pushed so /resume-work can continue later. Use when the owner says "wrap up", "let's stop here", "save progress" or "consolidate the session".
---

# Wrap up a session

The next session starts from `memory/handoff.md` and `proj-mgmt/BOARD.md` with no memory of this
conversation. Leave them true.

## 1. Finish or park the work in progress

- A PR of ours that is green and mergeable: merge it (the owner's standing workflow).
- A PR that is red or still running: leave it open, and say in the hand-off exactly what is
  failing and what was tried.
- Uncommitted changes: commit them on the working branch (WIP commits are fine) and push; never
  leave work only in the container, which is deleted.

## 2. Update proj-mgmt (the plan of record)

- Story / feature / bug statuses and checkboxes match reality; BOARD.md tables too, and its
  "Last updated" line.
- New bugs found this session have B-xxx files; new reasoning or measurements went into R-xxx.

## 3. Update memory (only what code, git and proj-mgmt don't already say)

- `memory/handoff.md` — **rewrite**: where we stopped, the next unit of work (link the story),
  our open PRs and branches, other sessions' open PRs (from
  `gh api 'repos/Dima11235813/chartsOfPie/pulls?state=open'`), owner actions pending. Date it.
- `memory/decisions.md` — add any choice the owner made or approved this session (what, when,
  where recorded).
- `memory/gotchas.md` — add any lesson that cost real time (a CI cycle, an hour of debugging),
  phrased as what to do next time.
- `memory/owner.md` — add new preferences the owner stated.
- `memory/history.md` — one line per PR merged this session.
- `memory/INDEX.md` — only if a file was added or its purpose changed.

## 4. Ship it

Commit memory and proj-mgmt together ("Wrap up: …"), run `npx prettier --check .` from the repo
root, push, and open a PR (or add to the open one). Tell the owner in a few lines: what was done,
what's next, and that `/resume-work` picks it up.
