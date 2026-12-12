# The Brassbound Post

[![make.fun · best-roguelike-deckbuilder-game-20261212-1600](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![rank](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/yangguang155/makefun-x-roguelike-deckbuilder/rank.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)
[![reward](https://make.fun/badge/best-roguelike-deckbuilder-game-20261212-1600/yangguang155/makefun-x-roguelike-deckbuilder/reward.svg)](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600?utm_source=github&utm_medium=readme&utm_campaign=best-roguelike-deckbuilder-game-20261212-1600)

A complete, original roguelike deckbuilder in a single offline HTML file.
You are the last courier of the midnight postal railway: stamp, sort and
occasionally throw parcels at whatever haunts the line, build your deck stop
by stop, and deliver the final letter to **The Undeliverable**.

![Title](screenshots/01-title.png)
![Branching route map](screenshots/02-map.png)
![Battle with hand, energy and enemy intents](screenshots/03-battle.png)
![Card reward and the boss ahead](screenshots/04-reward-boss.png)

## How to play

Open `game/index.html` in any browser — no server, no network, no assets.

- **Route map:** pick a glowing station. ⚔️ battles, ☕ rest sidings (heal or
  take gold), 🦉 elites (dangerous, rich), and the 📮 boss at the end of the line.
- **Battle:** you draw 5 cards and get **3 Energy** each turn. Click an enemy
  to target it, then click cards (or press **1–9**) to play them; **E** or the
  button ends your turn. The draw pile, discard pile and energy counter are
  always on screen.
- **Enemy intents** are shown above each foe — block before big hits. Poison
  ticks each enemy turn; Strength makes attacks hit harder; Block absorbs damage.
- **Rewards:** after each win, draft **1 of 3** new cards (or skip to stay lean).
  14 original cards: Heavy Stamp, Parcel Toss, Express Line, Sorting Frenzy,
  Wax Seal, Bottomless Mailbag and friends.
- Win by defeating the boss; lose and your mailbag is returned to sender.
  Restart a fresh run from either ending screen.

## Run the checker / regenerate screenshots

```sh
node main.ts
```

Node 22+ (erasable TypeScript, zero dependencies). It validates the card and
enemy data, proves every map node is reachable, runs a seeded balance
simulation (early / elite / boss win-rates), then renders the four 1280×800
screenshots above with a pure-JS software rasterizer and PNG encoder
(`node:zlib` only). If `screenshots/` is unwritable it falls back to
`output/`, then `/tmp`.

## Tech notes

- `game/index.html` — the whole game: HTML/CSS/JS, emoji + CSS art, optional
  WebAudio bleeps, keyboard + mouse. No external requests.
- `main.ts` — validation, balance simulation, bitmap-font rasterizer, PNG writer.
- All names, art direction and code are original; any resemblance to actual
  postal services, living or undeliverable, is purely affectionate.

MIT licensed — see `LICENSE`.
