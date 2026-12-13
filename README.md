# Aurora Reel — Night Fishing on the Frozen Fjord

[![make.fun bounty](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/smarttochoice/best-fishing-game-20261213-1200/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/smarttochoice/best-fishing-game-20261213-1200/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200)

An original, complete fishing game in a single static HTML file
(`game/index.html`, Canvas 2D, no network, no libraries). You fish one
polar night from a lantern-lit boat under the aurora borealis.

## How to play

- **Cast:** hold SPACE or the mouse to charge, release to cast. Aim for deep water.
- **Hook:** tap the instant the bobber dives and the bite alarm sounds.
- **Reel:** hold to reel, release when tension climbs into the red — keep the
  needle in the green zone or the line snaps; too slack and the fish shakes free.
- **Log & shop:** press L for the catch log (all 10 species, counts, best
  weights, what the night was worth) and S for the dockside shop — sell the
  basket, upgrade Carbon Rod, Glow Bait, Aurora Lantern and Braided Line.
- **The night:** 5 minutes of polar night, then dawn totals your score.
  P pauses, M mutes the synthesized WebAudio sound.

## What's in it

- 10 species across Common → Legendary (Fjord Minnow … The Aurora
  Leviathan), each with its own art, weight range, value and fight strength.
- Animated aurora, stars, moon, snow-capped fjord, pine shore, ice floes,
  light shafts, kelp, bubbles and fish that swim up to inspect your bobber.
- Tension/stamina/distance reeling mini-game, catch cards with running
  totals, basket economy, four 5-level upgrades, pause, title and dawn
  summary screens.

## Run

Open `game/index.html` in a desktop browser, or serve it:

    node serve.ts        # http://localhost:8080

`main.ts` (Node 22) is the make.fun entrypoint: it copies `game/` and
`screenshots/` to the output directory and writes `dossier.json` with the
vendored `vendor/makefun-game.ts` library, unchanged from the kit.

## License

MIT — see LICENSE.
