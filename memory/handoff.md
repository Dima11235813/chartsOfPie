# Hand-off

_Rewritten at the end of every session by `/wrap-up`. Last: 2026-11-29._

## Where we stopped

- master is green at the merge of PR #41 (shared Life engine, Playwright 1.63, bundled
  Typographic font) plus this memory PR. No work in progress on `claude/epic-franklin-9ici20`.
- The mosaic's Game of Life runs on the shared engine (`viz/life/engine.ts`); the mosaic-specific
  seed still lives in `viz/life.ts`.

## Next unit of work

**S03.21.2 — LifeBoard contract, seed policies and a generic Life view**
([story](../proj-mgmt/stories/S03.21.2-life-board-contract.md), status `ready`). Acceptance
criteria are in the story. The mosaic moves onto the contract with **no visible change**: its
existing e2e cases (launch, step, filters, back, one tap while playing, phone layout) are the
regression net. After it: S03.21.3 (raster fallback, Life on every view), then the musical boards.

## Open PRs from other sessions (not ours to merge without the owner)

Check their state before starting; they may conflict with what you touch.

| PR  | Branch                               | What                                                                | Note                                                               |
| --- | ------------------------------------ | ------------------------------------------------------------------- | ------------------------------------------------------------------ |
| #36 | claude/project-thread-7rcvoe         | Fibonacci in base 12, place-value wall, Dozenal mallets, Learn page | New; overlaps F05.5 (alphabets) and E04 (lessons)                  |
| #27 | claude/number-series-plan-tku609     | Fibonacci and primes, written out / last digits                     | Fibonacci parts superseded by #29/#30; primes (F05.4) still useful |
| #32 | claude/project-thread-8yad1b         | Offline mode for the published site, configurable ports             | Draft; deployment-related (owner: not a priority)                  |
| #20 | claude/audio-distortion-squq3s       | Stop distortion when Original is made louder                        | Touches audio; needs `audio:render` and snapshot review            |
| #18 | claude/show-all-default-7sdx0a       | Mosaic: every digit by default, groups opt-in                       | Draft; mosaic has moved on since                                   |
| #17 | claude/fill-screen-zoomed-out-fzipja | Mosaic sweep fills the screen                                       | Draft; superseded by #22 and #35                                   |

## Owner actions pending

- None blocking. The Cloudflare API redeploy (for new series ids in saved pieces) is parked: the
  owner works on localhost for now.
