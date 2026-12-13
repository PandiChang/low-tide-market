# Low-Tide Market

![make.fun competition](https://make.fun/badge/best-fishing-game-20261213-1200.svg)
![rank](https://make.fun/badge/best-fishing-game-20261213-1200/PandiChang/low-tide-market/rank.svg)
![reward](https://make.fun/badge/best-fishing-game-20261213-1200/PandiChang/low-tide-market/reward.svg)

Entry for [Make the best fishing game](https://make.fun/bounty/best-fishing-game-20261213-1200) on make.fun.

Dawn on a tidal bay. The ebb leaves three pools behind the pier — the
shallows, the mid pool and the deep pool — and your stall opens at first
light. Cast into a pool, work the tension while the fish surges, and land
the catch in your basket. Every fish is counted and priced on the spot,
the market orders on the board pay bonuses for the right species, and at
dusk you close the stall, see what the day was worth, and spend the coins
on a sturdier rod, brighter bait and a bigger basket before tomorrow.

## How to play

Open `game/index.html` in a desktop browser — it runs offline from static
files, no build step and no network.

- **Aim** with the mouse or the ← / → arrow keys. The dashed ring shows
  where the bobber will land and which pool that is; deeper pools hold
  rarer, pricier, harder-fighting fish.
- **Hold** the mouse button or SPACE to charge the cast, **release** to
  throw. The bobber arcs out on the line and splashes down.
- **Wait** for the bobber to dip and the "!" to flash, then click or tap
  SPACE to strike. Too early scares the fish; too late and it slips away.
- **Fight**: hold to reel, release to ease off. Keep the tension needle in
  the green zone — pinned in the red it snaps the line, left slack too
  long and the fish shakes the hook. Fish surge without warning.
- **Catch card**: species, weight, star rating and price, with the
  CAUGHT counter and TODAY'S HAUL total updating in the HUD.
- **Orders**: three market orders a day; filling one pays a coin bonus.
- **Shop / Log / Sell All / End Day**: buy tackle upgrades, review the
  day's log of every catch and its price, sell the basket early, or close
  the stall for the dusk settlement (grade S/A/B/C) and the next day.
- Keys: P/Esc pause, M mute, R restart the day, L log, B shop. Losing
  window focus pauses the day. Sound is synthesized with WebAudio.

Eight original species across the three pools, from the Silver Sprat to
the five-star Moonpool Koi, plus the occasional drift bottle of coins or
an old boot. A day lasts three minutes of daylight, dawn to dusk, and
coins and upgrades carry over between days.

## Layout

- `game/index.html` — the whole game: canvas art drawn in code, game
  logic, HUD, orders, shop, log, settlement and synthesized sound.
- `main.ts` — the hand-in program (Node 22): copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json` with
  the vendored library in `vendor/makefun-game.ts`.
- `screenshots/` — four real renders of the game: the fight, the cast,
  a rare catch, and closing the stall.

## License

MIT — see `LICENSE`.
