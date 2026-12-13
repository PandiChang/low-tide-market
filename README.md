# Low-Tide Market

![make.fun bounty](https://make.fun/badge/best-fishing-game-20261213-1200.svg)
![rank](https://make.fun/badge/best-fishing-game-20261213-1200/PandiChang/low-tide-market/rank.svg)
![reward](https://make.fun/badge/best-fishing-game-20261213-1200/PandiChang/low-tide-market/reward.svg)

Built for the make.fun bounty [**Make the best fishing game**](https://make.fun/bounty/best-fishing-game-20261213-1200).

Dawn at a seaside market stall. The tide has pulled back into three
pools — shallows, midwater, and the deep pool — and the stall needs
fish before dusk. Cast into the pools, fight what bites, fill the
day's three market orders, sell the basket, and spend the coins on
better tackle before tomorrow's orders get harder.

## How to play

Open `game/index.html` in a desktop browser. No install, no network,
no assets — the whole game is one file, drawn and sounded at runtime.

- **Aim** with the mouse or the ← → arrow keys. The dotted arc and
  the zone label show where the cast will land: farther casts reach
  deeper water, where fish are rarer, heavier, and worth more.
- **Cast**: hold click or SPACE to charge the power bar, release to
  throw. The bobber lands with a splash and a shadow starts circling.
- **Strike** when the bobber dives and the "!" flashes. Too early
  scares the fish; too late and it slips away.
- **Fight**: hold to reel, release to give line. Keep the tension
  needle in the green band — pinned in the red snaps the line, left
  slack too long shakes the hook free. Fish surge without warning;
  that is the moment to let go.
- **The catch card** names the fish, its weight, its star rating,
  and its price. The HUD always shows how many you have caught,
  today's haul in dollars, your coins, and how full the basket is.
- **Market orders**: three a day, listed on the right. Fill one and
  the bonus is paid on the spot. The log (L) lists every catch and
  what the day is worth so far.
- **Tackle shop** (B): rod, bait, and basket, three levels each.
  A better rod widens the green tension band, better bait tempts
  rare fish up from the deep, a bigger basket holds more before
  you must sell.
- **Closing time**: a day lasts three minutes of daylight, morning
  to dusk. Sell the basket any time, end the day early, or fish
  until dark — then the stall settles up: fish caught, orders
  filled, sales, bonuses, total income, and a day rating, with the
  shop open before the next day's orders.

Eight original fish live in the three depth bands, from the Silver
Sprat in the shallows to the five-star King Tidefin in the deep
pool. Now and then something else comes up on the hook: a drift
bottle with coins inside, or an old boot the stall keeper will
never let you live down.

Keys: SPACE cast / strike / reel · ← → aim · P or Esc pause ·
M mute · L log · B shop. The mouse alone can also play a full day.
Losing focus pauses the game; sound is synthesised with WebAudio.

## Layout

- `game/index.html` — the entire game, offline and dependency-free.
- `screenshots/` — four frames rendered by the game itself
  (`?scene=fight|cast|catch|settle` recreates each state).
- `main.ts` — Node 22 build entry: copies `game/` and
  `screenshots/` to the output directory and writes `dossier.json`
  via the vendored make.fun library in `vendor/makefun-game.ts`.

MIT licensed. All fish, names, art, and sounds are original.
