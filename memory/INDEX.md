# Memory — index

What an agent (or a person) needs to pick up this project where the last session left it, beyond
what the code and `proj-mgmt/` already say. Read this index first, then only the files the task
needs. Start a session with **`/resume-work`** (`.claude/skills/resume-work/`), end one with
**`/wrap-up`** (`.claude/skills/wrap-up/`).

| File                         | Read it when                                 | What it holds                                                                                            |
| ---------------------------- | -------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| [handoff.md](handoff.md)     | **Every session start**                      | Where the last session stopped, what is open (PRs, branches), and the next unit of work                  |
| [owner.md](owner.md)         | Every session start; before asking the owner | How the owner works: workflow, how to ask, how to report, what they care about                           |
| [decisions.md](decisions.md) | Before changing a behaviour someone chose    | Product and design decisions with the reason and where they are recorded (R-xxx, F-xxx, PR)              |
| [gotchas.md](gotchas.md)     | Before running tests, CI work, tooling, perf | Environment and engineering lessons that cost time once: test runs, CI, Playwright, fonts, GitHub access |
| [history.md](history.md)     | For context on how a feature came to be      | One line per merged PR (#1–#41) and the arc of the work, oldest first                                    |

## Where everything else lives

- **What to build next and why:** `proj-mgmt/BOARD.md` (status tables), then the feature and story
  files it links (`proj-mgmt/features/`, `proj-mgmt/stories/`); research notes `proj-mgmt/research/R-*`
  hold the reasoning and measurements; bugs `proj-mgmt/bugs/B-*`.
- **Rules and commands:** `CLAUDE.md` (rules 1–10, repository map, commands).
- **How to add things:** the skills in `.claude/skills/` (`add-visualization`, `add-scale`,
  `proj-mgmt`, `verify-parity`).

## Maintaining memory

- Memory records what is **not** derivable from the code, git history or `proj-mgmt/`: preferences,
  reasons, lessons, and the hand-off. Don't copy story statuses or code facts here; link to them.
- `handoff.md` is rewritten at the end of every session (`/wrap-up`); the other files are appended
  to or edited in place, newest information winning. Date new entries (`2026-11-29`).
- Keep each file short enough to read in a minute; when one grows past ~150 lines, move older
  detail into the R-/B- notes it belongs to and leave a one-line pointer.
- Memory changes go through a PR like any other change (rule 7: tracked in the same commit as the
  work they describe).
