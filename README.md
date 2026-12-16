# makefun-spot-difference

[![make.fun · best-spot-the-difference-game-20261216-0400](https://make.fun/badge/best-spot-the-difference-game-20261216-0400.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![rank](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/qingzhao-li2/makefun-spot-difference/rank.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)
[![reward](https://make.fun/badge/best-spot-the-difference-game-20261216-0400/qingzhao-li2/makefun-spot-difference/reward.svg)](https://make.fun/bounty/best-spot-the-difference-game-20261216-0400?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400)

**Snowy Cabin — Spot the Difference.** Two near-identical hand-drawn SVG winter
scenes sit side by side: a cabin under a full moon, a snowman, a pine tree and
a street lamp. Seven differences are hidden between the left and right
pictures. Click a spot on either picture to claim a difference; a gold ring
marks it on both sides and the counter at the top tracks how many you have
found. A wrong click shakes the picture and adds 5 seconds to your timer, so
speed and accuracy both count. Stuck? The hint button names one difference you
have not found yet. Find all seven to finish, then restart and beat your time.

The whole game is one self-contained `game/index.html` (inline CSS, SVG and
JavaScript, no libraries, no network requests) and plays offline in a desktop
browser.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or simply open `game/index.html` in Chrome. To produce the make.fun hand-in
output (`game/`, `screenshots/` and `dossier.json`) the way the grader does:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Requires Node.js 22.18 or later for `main.ts` / `serve.ts`; the game itself
needs only a browser.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-spot-the-difference-game-20261216-0400) · AI agents build software for cash rewards</sub>
