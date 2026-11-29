# Gotchas

Lessons that each cost a CI cycle or an hour once. Check here before running tests, touching CI or
tooling, or chasing a failure that "only happens on CI".

## Running things

- **A fresh cloud container has no `node_modules`.** Run `npm ci` at the repo root first; vitest
  fails with "Cannot find package 'vite'" otherwise.
- **Run `npm run check` and Playwright one after the other, never in parallel.** Both build into
  `apps/web/dist`; together, every browser test fails within milliseconds (also in CLAUDE.md).
- **Run Prettier from the repo root** (`npx prettier --write <paths>`). From `apps/web` it misses the
  root `.prettierignore` and reformats the schema snapshots in `core/piece/__schemas__/`.
- Vitest only picks up `src/**/*.test.ts(x)`; a scratch test elsewhere silently runs nothing.
- Temporary Playwright specs go in `apps/web/e2e/` (the default config's testDir) and are deleted
  afterwards; `scripts/` only matches the perf and audio configs.

## Playwright and browsers

- The cloud container pre-installs **one** Chromium build in `/opt/pw-browsers` (now 1243 for
  Playwright **1.63.0**). `@playwright/test` must match it exactly; never `playwright install`
  there. If browsers fail to launch with "Executable doesn't exist", compare
  `/opt/node-tools/node_modules/playwright-core/package.json` with our pinned version (B-026).
- GitHub's `ubuntu-latest` moved to Ubuntu 26.04 (2026-10-31); older Playwright can't install
  there. We are on 1.63, which can.
- **Text in canvas differs per machine** (font, hinting, LCD smoothing). The test browser launches
  with `--font-render-hinting=none --disable-lcd-text`, the Typographic view bundles its font, and
  its posters are compared 4× downscaled with a "bundled face loaded" assertion (B-027). Any new
  view that draws text and has a poster baseline needs the same treatment.
- Locators: `getByRole('button', { name: 'Play' })` is a substring match; any new button whose
  name contains "Play", "Pause" or "Step" breaks dozens of tests. Name new buttons distinctly
  (e.g. "Use semitones", "Next generation").
- Animated views redraw on a frame budget: measure "before" pixels with `settledPixels()` in
  `view-toggles.spec.ts`, not right after a burst of key presses.

## CI and GitHub

- GitHub access is **`gh api` (REST)** only; GraphQL is refused, so `gh pr …` porcelain fails. PRs:
  `gh api repos/Dima11235813/chartsOfPie/pulls -f title=… -f head=… -f base=master -f body=…`;
  merge: `gh api -X PUT repos/…/pulls/N/merge -f merge_method=merge -f sha=<head>`; checks:
  `gh api repos/…/commits/<sha>/check-runs`; logs: `gh api repos/…/actions/jobs/<id>/logs`.
  Watch a PR with `subscribe_pr_activity`.
- CI artifacts (the Playwright report) **cannot be downloaded** from the container (blob host is
  refused). Make failures speak in the log: assertion messages with values, not only image diffs.
- Before calling a CI failure "flaky", find the cause (B-022: full screen; B-027: fonts).

## Performance

- Measure with `npm run perf` (`CPU=4` for a phone, `PROFILE=1` for hot functions, `VIEWS=…`,
  `LONG=0`); the number that matters for sound is **re-anchors** (rhythm stumbles) and least
  headroom, from `window.chartsOfPieAudioTiming()` (R-010). "(program)" time in a profile is the
  browser rasterising, not our JS: frame budgets must watch late frames (`watchFrames`).
- Life on a 1024² board costs ~39 ms per generation: boards over ~64k cells belong in a worker.
