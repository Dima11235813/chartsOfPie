# Charts of Pie — guide for AI agents

**Vision:** a "Math is Art" platform where people discover how mathematics, music and visual art
connect — starting with the digits of π, then scales/modes, Fibonacci and other sequences, and
eventually saved/shared compositions on a full-stack, mobile/tablet/desktop app.
The long-term plan lives in [`proj-mgmt/ROADMAP.md`](proj-mgmt/ROADMAP.md).

**Starting a session?** Run **`/resume-work`**: it reads [`memory/`](memory/INDEX.md) (hand-off,
owner preferences, decisions, gotchas) and `proj-mgmt/BOARD.md`, checks open PRs and CI, and picks
the next unit of work. Before stopping, run **`/wrap-up`** so the next session can continue.

## Repository map

| Path                                 | What it is                                                                                                                                            |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| `apps/web/`                          | React 19 + TypeScript + Vite app (Chart.js 4, Tone.js 15)                                                                                             |
| `apps/web/src/core/`                 | Framework-free math/music engine — **no DOM/React/Tone/Chart imports**                                                                                |
| `apps/web/src/audio/`                | Tone.js: instruments, sound chain, `NotePlayer` (analyser + recording taps), offline render & analysis                                                |
| `apps/web/src/components/`, `hooks/` | UI                                                                                                                                                    |
| `apps/web/public/data/`              | Verified digit data (π, φ, e, √2: `*-1m.txt`, sha256 pinned in tests)                                                                                 |
| `apps/api/`                          | Cloudflare Workers + D1 API (Hono): GitHub sign-in, sessions, pieces + `policy.ts` authZ; tests on `node:sqlite`                                      |
| `apps/web/e2e/`                      | Playwright smoke tests on desktop, tablet and mobile viewports                                                                                        |
| `apps/web/src/core/composition/`     | `CompositionConfig` (zod), presets, `Arranger`, `PerformanceLog` (what was played, chords)                                                            |
| `apps/web/src/core/series/`          | Number series (π, φ, e, √2; Fibonacci and primes next — R-011), `SourceConfig` for `s=` links and pieces                                              |
| `apps/web/src/core/piece/`           | Saved-piece + `VisualConfig` schemas, share links, migrations, golden fixtures, schema snapshots                                                      |
| `apps/web/src/core/midi/`            | Dependency-free MIDI writer and performance → MIDI export                                                                                             |
| `apps/web/src/viz/`                  | Pure geometry/colour maths for views (spectrogram, staff), unit-tested                                                                                |
| `apps/web/src/viz/render/`           | React-free renderers + registry shared by live art views and posters (`posters.ts`)                                                                   |
| `apps/web/src/components/viz/`       | Canvas views: sheet music, spectrogram, `DigitArtView` (ring/walk/sunflower/mosaic/Hilbert/type), music clock, harmonograph, oscilloscope, string art |
| `apps/web/src/media/`                | `SessionRecorder` (video + audio via MediaRecorder), download helpers                                                                                 |
| `apps/web/src/lab/`, `lab.html`      | Lab page: deterministic offline renders (audio spectrograms, posters) for tests and the harness                                                       |
| `apps/web/e2e/__snapshots__/`        | Baselines: spectrogram per sound preset, poster per artwork (regression tests)                                                                        |
| `apps/web/scripts/`                  | Listening harness (`render-presets.spec.ts`, `npm run audio:render`)                                                                                  |
| `legacy/simpleHtml/`                 | The original 2019 app, kept read-only as the behavioural reference                                                                                    |
| `proj-mgmt/`                         | Epics, features, stories, tasks, bugs, research — **keep it up to date**                                                                              |
| `memory/`                            | Session memory: hand-off and next unit, owner preferences, decisions, gotchas, history (index: `memory/INDEX.md`)                                     |
| `docs/`                              | Inspiration images and notes                                                                                                                          |

## Commands (run from the repo root)

```bash
npm install
npm run dev          # http://localhost:5173
npm run check        # format:check + lint + typecheck + unit tests + build — run before every push
npm run test:e2e     # Playwright (builds and serves the app itself)
npm run audio:render # offline-render every preset → apps/web/audio-renders/*.wav, spectrograms, report.md
npm run perf         # main-thread load / long tasks per view at ~13 digits/s → apps/web/perf-report/ (R-010)
npm run test:e2e -- audio-snapshots --update-snapshots   # after an INTENDED sound change only
npm run test:e2e -- poster-snapshots --update-snapshots  # after an INTENDED artwork change only
```

In the cloud container, Playwright uses the pre-installed Chromium; never run `playwright install` there.
`npm run check` and the Playwright suites both build into `dist`: run them one after the other, never
at the same time (a concurrent build makes every browser test fail within milliseconds).

## Rules

1. **No regressions to the legacy behaviour** without a recorded decision. The legacy encoding
   (C major pentatonic from C4, digit → duration table, 0–420 ms random wait in 42 ms steps,
   min..max-scaled bar chart) lives in `core/music/legacyMapping.ts` and the **“Original (2019)”
   preset**, both pinned by tests. New sounds are new presets — never edit the Original preset,
   the `classic` instrument or their 0 dB trim.
2. **Sound changes are measured.** After touching instruments, effects or presets, run
   `npm run audio:render` (and `CALIBRATE=1 …` for instruments): no clipping, presets within
   -14 ± 1.5 dB gated loudness. The e2e audio snapshot test fails on any audible change to a preset;
   update its baselines only for intended changes, and look at the new spectrogram images first.
   Bump `version` + add a migration if `CompositionConfig` changes shape (configs live in share links).
3. `core/` stays pure and deterministic: inject randomness and scheduling (see `PlaybackEngine`).
4. Every musical fact (scale intervals, mode names) needs a unit test citing the expected notes.
5. Audio must only start from a user gesture (`NotePlayer.start()` inside a click handler).
6. Layouts must work at 360 px wide with no horizontal scroll, 44 px touch targets, and visible focus.
7. Track work in `proj-mgmt/` (see the `proj-mgmt` skill): update the story/task status in the same
   commit as the code, and log any bug you find as `proj-mgmt/bugs/B-xxx-*.md`.
8. **Saved data stays readable forever** (contract: `proj-mgmt/research/R-007`). Share links and
   saved pieces use the versioned schemas in `core/composition/config.ts` and `core/piece/`. A new
   field needs a default; any other shape change bumps that schema's version and adds a migration.
   Persisted ids (views, palettes, scales, instruments, presets) are never renamed. Never delete or
   edit the golden fixtures in `core/piece/fixtures/`; the schema snapshots in
   `core/piece/__schemas__/` change only together with a default, or a version bump with a migration.
9. **Every control is regression-tested both ways.** A new view option, toggle or mode needs an e2e
   case in `e2e/view-toggles.spec.ts` that switches it on **and back off while paused** and asserts
   the canvas still has drawn pixels (not just a label). Bugs found by the owner get a failing test
   first, then the fix (B-018).
10. **Every visualization feeds the Game of Life** (F03.21, [R-013](proj-mgmt/research/R-013-life-from-any-grid.md)).
    A new view declares its `LifeBoard` (topology, seed policy, cell positions, optional notes),
    or its feature file says why the raster fallback is enough, and it ships with an e2e case
    that launches Life from it while paused and goes back with the view still drawn.

## Agents, skills and MCP

- Subagents in `.claude/agents/`: `music-theory-expert`, `visualization-engineer`,
  `regression-guardian`, `product-steward`.
- Skills in `.claude/skills/`: `resume-work` (start of session), `wrap-up` (end of session),
  `proj-mgmt`, `add-scale`, `add-visualization`, `verify-parity`.
- `.mcp.json` registers the [Serena](https://github.com/oraios/serena) MCP server for semantic,
  symbol-level code navigation and editing. Requires [`uv`](https://docs.astral.sh/uv/)
  (`uvx` on PATH). Prefer Serena's symbol tools (`find_symbol`, `find_referencing_symbols`,
  `replace_symbol_body`) for refactors that cross files. Serena generates `.serena/project.yml` on
  first activation — commit it; its cache/logs are git-ignored.
- `.mcp.json` also registers the [Chrome DevTools MCP server](https://github.com/ChromeDevTools/chrome-devtools-mcp)
  (`scripts/chrome-devtools-mcp.sh`, pinned version, own throwaway Chrome profile, usage statistics
  off). It uses your Chrome locally and the pre-installed Chromium, headless, in the cloud. Use it to
  profile the running app: `npm run dev`, `navigate_page` to `http://localhost:5173/#…`, `emulate`
  `cpuThrottlingRate: 4` (a mid-range phone), start playback, `performance_start_trace` with
  `reload: false`, wait, `performance_stop_trace` with a `filePath`. Every tool needs the `pageId`
  from `list_pages`. `evaluate_script` with `() => window.chartsOfPieAudioTiming()` gives late notes,
  rhythm re-anchors and the least scheduling headroom (notes are scheduled 150 ms ahead from the
  main thread, so a stall longer than that is audible). For numbers per view use `npm run perf`
  (`CPU=4`, `PROFILE=1`, `VIEWS=…`, `LONG=0`); findings live in `proj-mgmt/research/R-010`.
