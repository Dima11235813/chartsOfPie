# The owner and how they work

Owner: Dima (GitHub `Dima11235813`). Vision: a "Math is Art" platform (CLAUDE.md, ROADMAP).

## Workflow they expect

- **One slice per PR, merged when CI is green.** Develop on the branch the session names (so far
  `claude/epic-franklin-9ici20`), open a PR, watch CI (subscribe to PR activity), fix anything red
  yourself, merge when green, then restart the branch from master for the next slice.
- **Keep going.** "Proceed to the next step" / "let's continue" means: take the next item from
  `proj-mgmt/BOARD.md` (or the plan just agreed) without asking again.
- **Local first (2026-10-12):** "We can just work on local host, we don't need to worry about
  deployment for now." Don't spend time on deploys, Cloudflare or API redeploys unless asked.
- **proj-mgmt is the plan of record.** Plans go into R-/F-/S- files, not only into chat; every
  visualization from now on must plan its Game of Life board (CLAUDE.md rule 10).

## Asking questions

- When a decision is genuinely theirs (creative or product choices), ask **one structured
  question at a time with options and a recommended one first** (they asked for exactly this:
  "ask them here one after the other with some options with your recommendation"). They usually
  pick the recommendation, and sometimes refine it in free text (e.g. the Life seed must follow
  the mosaic's Show filter): read the free text carefully.
- Don't ask about things with a sensible default; pick it and say so.

## Reporting

- Short and concrete: what changed for them, what was verified (tests, measurements), what's
  next. They read on a phone: plain language, no wall of internals.
- Bugs they find get a **failing test first**, then the fix (rule 9, B-018); log them as B-xxx.

## What they care about

- **Music and math as art**: φ, Fibonacci, π, Life, sound. Enthusiastic about Conway's Game of
  Life ("that's a really cool feature") and about extending it everywhere (R-013).
- **Performance that never hurts the audio** ("we don't want to run too much computation to cause
  the audio to glitch"): measure first (R-010), throttle heavy drawing, keep notes on time.
- **Phones**: they test on their Android phone (Chrome). Layouts must work there (rule 6, B-025).
- **Tooling for agents**: Serena and Chrome DevTools MCP servers, skills, this memory folder.
