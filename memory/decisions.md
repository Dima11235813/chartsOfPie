# Decisions

Product and design choices that a later change must not silently undo. Newest last within each
section. The record of reasoning is the linked note; this is the index of what was chosen.

## Legacy and sound

- The 2019 behaviour is pinned (CLAUDE.md rule 1): the Original preset, `classic` instrument and
  legacy mapping are never edited; new sounds are new presets.
- Note scheduling keeps the rhythm grid until a note's time has (nearly) passed; it re-anchors only
  then, so main-thread stalls up to ~140 ms are inaudible (2026-10-17, R-010 third pass, PR #37).

## Numbers and series (R-011, R-012)

- Owner answers G-1…G-6 (2026-10-10), all as recommended: merge the series core first; golden
  slice before Fibonacci; Fibonacci defaults to **all digits**; positions stored as symbol indices
  and shown as terms; Fibonacci-word and Zeckendorf rhythms for every number; golden microtonal
  scale later (R-012 §6).
- Readings with other alphabets use **fixed reading ids** (`mod-12`), not a modulus parameter
  (F05.5 notes, PR #33). Symbols past 9 are written A, B… (one glyph per cell).

## Views

- Mosaic **Fit** fills the frame's width, also while sweeping; Fit off keeps one dot size in the
  sweep so the grid visibly narrows and widens (2026-10-12, B-024, PR #35).
- Heavy animated views spend at most ~25–35 % of the main thread on drawing (frame budgets that
  also watch late frames); on a slow device the animation gets choppier, never the sound (R-010).
- The harmonograph holds still while paused and keeps its phase across redraws (PR #39).
- The Typographic view bundles JetBrains Mono SemiBold so it looks the same on every device
  (B-027, PR #41).
- On phones (≤ 520 px) the sticky playback bar is two short rows; Full screen is an icon (B-025).

## Game of Life (F03.4, F03.21, R-013)

- Owner choices for Life from the mosaic (2026-10-18): the seed **follows the Show filter**
  (every digit → linked dots; groups of N+ → those groups; a census shape → that shape); cells keep
  **digit colours** (newborn = parents' majority colour, else the middle digit); edges **wrap**;
  **silent first** (sound for births is a later story, S03.21.9).
- One tap on Game of Life while playing pauses and launches (B-025).
- Life is a mode, not saved state, until `viewOptions.life` is added (S03.21.16, additive).
- **Every visualization declares its Life board** — topology, seed policy, cell positions, optional
  notes — or says why the raster fallback is enough, plus a launch-and-return e2e (CLAUDE.md rule
  10, owner request 2026-10-31, R-013).
- Build order (R-013): engine ✅ → board contract + generic view (mosaic moved onto it) → raster
  fallback (Life on every view) → worker for big boards → musical boards first (fretboard, sheet
  music, with sound) → grid views → graph/line boards.
