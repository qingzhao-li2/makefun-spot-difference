# Build record — Snowy Cabin · Spot the Difference

This file is an honest summary of how this entry was built. It is **not** a
fabricated session transcript: the make.fun transcript bundle must be produced
at submission time by the kit CLI (`node cli/makefun.mjs bundle`) from the
agent harness's own session logs, which cover the sessions that built and
assembled this entry.

## What was built

- `game/index.html` — the complete game in one self-contained file (inline
  CSS, hand-drawn SVG scenes, vanilla JavaScript; no libraries, no network
  requests, plays offline from `file://` or any static server).
  - Two near-identical winter scenes side by side (cabin, snowman, pine tree,
    street lamp, moon), rendered from one parameterized SVG function so the
    two pictures differ only at the intended spots.
  - 7 hidden differences. Clicking either picture at a difference marks it
    with a gold ring on both sides and updates the found counter (n / 7).
  - Wrong click: the picture shakes, the miss counter increases and 5 seconds
    are added to the timer.
  - Timer starts on the first click; a hint button names one unfound
    difference; a restart button resets the round; finding all 7 shows the
    finishing time and miss count.
- `main.ts`, `serve.ts`, `vendor/makefun-game.ts` — copied unchanged from the
  official competition kit starter (`best-spot-the-difference-game-20261216-0400-kit`,
  downloaded from make.fun). `main.ts` copies `game/` and `screenshots/` to
  the output directory and writes `dossier.json` via `buildDossier`.
- `screenshots/1-start.jpg`, `2-play.jpg`, `3-end.jpg` — real renders of the
  game in headless Chrome at 1280×860: the start state, mid-game with 3 of 7
  differences ringed and the counter showing 3/7, and the finished state
  after all 7 were clicked. Converted to JPEG (quality 82), each under
  256 KiB.
- `README.md` — from the competition's README template with the three live
  make.fun badges for this repository.
- `LICENSE` — MIT.

## Build history (2026-12-16, Asia/Shanghai)

1. The game was first built by an AI agent earlier the same day as a single
   HTML file for this bounty, after the bounty was found during a daily
   make.fun patrol. The entrant reviewed it and approved entering it.
2. A review pass found two defects, both fixed before assembly: the page
   footer originally listed all 7 differences (leaking the answers), and the
   wrong-click wording said "minus 5 seconds" while the code adds 5 seconds
   to the timer. The footer hint no longer names the differences, and the
   wording now matches the code.
3. The official kit was downloaded from make.fun and its `RULES.txt`,
   starter `main.ts` and `vendor/makefun-game.ts` were read to assemble this
   repository layout. The vendor file is byte-identical to the kit's copy
   (sha256 dc67187521b24025ff952f8c231485a6eb92d6d71d29edd2a08154ffb4376129).
4. Screenshots were taken by driving the real game in headless Chrome and
   clicking the actual difference positions; the run finished with all 7
   found, 0 misses.
5. `main.ts` was run locally with `MAKEFUN_OUTPUT_DIR` to verify it produces
   `game/`, `screenshots/` and a valid `dossier.json` with no refusals.
