# Board

_Last updated with session memory and the `/resume-work` and `/wrap-up` skills (F06.7). Next: S03.21.2._

## Epics

| Epic | Title                                       | Status      | Phase |
| ---- | ------------------------------------------- | ----------- | ----- |
| E01  | Modernise the foundation                    | in-progress | 0     |
| E02  | Music theory engine: scales, modes & rhythm | in-progress | 1     |
| E03  | Visualization gallery & playgrounds         | in-progress | 2     |
| E04  | Learn: guided lessons                       | backlog     | 4     |
| E05  | More numbers: Fibonacci, φ, e, √2, primes   | in-progress | 3     |
| E06  | Developer experience & AI agents            | in-progress | ∞     |
| E07  | Backend platform: API, authN & authZ        | in-progress | 5     |
| E08  | Save, gallery & share                       | in-progress | 6     |
| E09  | Platform quality: PWA, accessibility, perf  | backlog     | ∞     |
| E10  | Local-first saved pieces & installable PWA  | in-progress | 2.5   |

## Next: F03.21 — Game of Life from any view (R-013)

Standing rule (CLAUDE.md rule 10): every visualization declares its Life board.

| Story       | Title                                                       | Status  |
| ----------- | ----------------------------------------------------------- | ------- |
| S03.21.1    | Engine: square, graph and line topologies; rules            | done    |
| S03.21.2    | LifeBoard contract, seed policies, generic Life view        | ready   |
| S03.21.3    | Raster fallback: Life from every view                       | backlog |
| S03.21.4    | Big boards in a Web Worker                                  | backlog |
| S03.21.5–15 | Per-view boards (fretboard, sheet music, golden rectangle…) | backlog |

## Now: F01.7 — start anywhere in π

| Story   | Title                                | Status  |
| ------- | ------------------------------------ | ------- |
| S01.7.1 | "Where in π": jump, search, share    | done    |
| S01.7.2 | More than a million digits (chunked) | backlog |

## Next: E10 — save on device & PWA (R-007)

| Feature | Title                                           | Status |
| ------- | ----------------------------------------------- | ------ |
| F10.1   | Versioned piece schema & compatibility contract | done   |
| F10.2   | VisualConfig: one state for the view            | done   |
| F10.3   | On-device piece store                           | done   |
| F10.4   | Save & "My pieces"                              | done   |
| F10.5   | Installable, offline PWA                        | ready  |

## Now: E05 — more numbers (R-011, R-012)

| Milestone | Feature / story | Title                                                                   | Status      |
| --------- | --------------- | ----------------------------------------------------------------------- | ----------- |
| M0        | R-011           | Shared architecture and phased plan                                     | done        |
| M1        | S05.1.1         | SymbolSource and series registry (π only)                               | done        |
| M1        | S05.1.2         | SourceConfig in share links and saved pieces                            | done        |
| M1        | S05.1.3         | Series-aware playback hook and labels                                   | done        |
| M2        | F05.3           | Constants: φ, e, √2                                                     | done        |
| G         | S05.8.1         | Golden slice (swing, string art, harmonograph, spirals)                 | done        |
| G         | S05.8.2         | Fibonacci-word and Zeckendorf rhythms                                   | done        |
| M3        | F05.2, F05.4    | Fibonacci in base 10 and affordances done; primes in PR #27             | in-progress |
| M4        | F05.5           | Any alphabet: k symbols everywhere, Fibonacci mod 12 done; binary next  | in-progress |
| M5        | F05.7           | Series-native views: Golden rectangle done; ratio → φ, Pisano loop next | in-progress |
| Later     | F05.6           | User sequences                                                          | backlog     |

## E02 progress (previous slice: configurable music, presets, pleasant sound)

| Story   | Title                                               | Status      |
| ------- | --------------------------------------------------- | ----------- |
| S02.1.1 | Scale & mode catalogue in the core                  | done        |
| S02.1.2 | Choose scale, root and octave in the UI             | done        |
| S02.2.1 | Selectable digit → pitch mapping strategies         | done        |
| S02.3.1 | Tempo-locked playback with BPM control              | done        |
| S02.3.2 | Selectable rhythm encodings                         | done        |
| S02.4.1 | Instrument selection                                | done        |
| S02.5.1 | Versioned CompositionConfig with URL sharing        | done        |
| S02.6.1 | Out-of-the-box presets                              | done        |
| S02.6.2 | Offline render & loudness harness                   | done        |
| S02.4.2 | Harmony: drones (done), intervals, chords           | in-progress |
| S02.6.3 | Owner listening review & preset iteration           | ready       |
| S02.1.3 | Explain the selected scale as math                  | ready       |
| S06.2.1 | Rebrand and relocate to Math Art (owner-driven)     | ready       |
| S02.3.3 | Euclidean rhythms and swing (swing done)            | in-progress |
| S02.4.3 | Export the performance as MIDI                      | backlog     |
| S02.4.4 | Reliable audio on iOS and Android                   | backlog     |
| S02.4.5 | Electric guitar + “Pentatonic rock” preset          | done        |
| S02.4.6 | Classic keyboards, acoustic guitar, analog synth    | done        |
| F02.7   | Web MIDI out (Nord Electro 4) done; owner test next | in-progress |

## Recent slices (sheet music, spectrogram, export; artistic gallery 2b-1 to 2b-3)

| Story   | Title                                                                                                | Status  |
| ------- | ---------------------------------------------------------------------------------------------------- | ------- |
| S03.8.1 | Scrolling grand staff                                                                                | done    |
| S03.8.2 | Spot and label coincidental chords                                                                   | done    |
| S03.9.1 | Live scrolling spectrogram view                                                                      | done    |
| S02.6.4 | Spectrogram snapshot regression tests                                                                | done    |
| S02.4.3 | Export the performance as MIDI                                                                       | done    |
| S08.4.1 | Record video and audio of a session                                                                  | done    |
| S03.8.3 | Metric notation for tempo presets                                                                    | backlog |
| F03.1   | Visualization registry & shared palettes                                                             | done    |
| F03.3   | Digit ring / chord ribbons                                                                           | done    |
| F03.5   | π walk                                                                                               | done    |
| F03.2   | Sunflower (phyllotaxis)                                                                              | done    |
| F03.10  | Music clock                                                                                          | done    |
| F03.4   | Neighbour mosaic                                                                                     | done    |
| F03.11  | Times-table string art                                                                               | done    |
| F03.7   | Poster mode (+ poster snapshot tests)                                                                | done    |
| F03.12  | Harmonograph (pure vs tempered ratios)                                                               | done    |
| F03.13  | Hilbert carpet (zooming live view)                                                                   | done    |
| F03.14  | Oscilloscope (vectorscope / waveform)                                                                | done    |
| F03.17  | Cymatics (Chladni plate)                                                                             | done    |
| F03.20  | Guitar fretboard (tunings, fingering model)                                                          | done    |
| F09.2   | Keyboard shortcuts (Space, →, M)                                                                     | done    |
| F03.15  | Typographic π                                                                                        | done    |
| —       | Later: gallery slice 2b-4 (WebGL particles, cymatics, 3D helix, synaesthetic field) or E05 Fibonacci | ready   |

## Done

E01 stories S01.1.1, S01.1.2, S01.2.1, S01.3.1, S01.3.2, S01.4.1, S01.5.1, S01.5.2, S01.6.1,
S01.7.1 ·
E06 story S06.1.1 · E02 stories listed above as done.

## Bugs

| Bug   | Title                                                        | Severity | Status  |
| ----- | ------------------------------------------------------------ | -------- | ------- |
| B-001 | Inline π digits corrupted near the end                       | medium   | done    |
| B-002 | Playback auto-starts on load and audio is blocked            | high     | done    |
| B-003 | Chart.js loaded twice from CDN                               | low      | done    |
| B-004 | Tone.js loaded unpinned from unpkg                           | medium   | done    |
| B-005 | Functions leak as implicit globals                           | low      | done    |
| B-006 | Memory logger runs forever and is Chrome-only                | low      | done    |
| B-007 | Duplicate DOM ids and unused containers                      | low      | done    |
| B-008 | `Math.random(0, 9)` arguments ignored; 0 ms delays           | low      | done    |
| B-009 | Layout not usable on phones or tablets                       | medium   | done    |
| B-010 | Page title is “Document”                                     | low      | done    |
| B-011 | Pentatonic generator only correct for C                      | medium   | done    |
| B-012 | Pause then quick resume can double the tempo                 | medium   | done    |
| B-013 | Indigo digits low contrast; palette repeats colours          | low      | done    |
| B-014 | Orphaned `charts-of-pie` submodule pointer                   | low      | backlog |
| B-015 | Tone's first reverb render in a page differs from later ones | low      | done    |
| B-016 | Canvas views blank when opened while paused                  | medium   | done    |
| B-017 | My pieces "Name + Save" row overflows at 360 px              | low      | done    |
| B-018 | Neighbour mosaic blank after turning Sweep off               | high     | done    |
| B-021 | Typographic decimal point after a jump / for whole numbers   | low      | done    |
| B-022 | CI: flaky full-screen e2e on the mobile viewport             | medium   | done    |
