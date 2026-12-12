# Build notes — The Brassbound Post

Entry for make.fun bounty `best-roguelike-deckbuilder-game-20261212-1600`
(free, $100, deadline 2026-12-13T16:00Z). Built fresh from scratch for this
bounty; no code copied from any other entry and no starter kit used.

## Theme choice

Postal-train courier on a midnight mail line — deliberately away from the
lantern/ember/spire motifs common in deckbuilder entries and from any
commercial IP. All card/enemy names are original (Heavy Stamp, Sorting
Golem, Chief Inspector Vex, The Undeliverable).

## What was built

- `game/index.html` — complete loop in one offline file: title → branching
  map (7 columns: battle/rest/elite → boss) → turn-based battles (3 energy,
  5-card hand, draw/discard piles, block, poison, strength, enemy intents,
  target selection) → 1-of-3 card rewards, rest/heal rooms, elite, boss,
  win/lose screens, restart. Mouse + keyboard (1–9, E), optional WebAudio.
- `main.ts` — Node 22 erasable TypeScript, zero dependencies. Validates card
  and enemy data, BFS-proves map reachability, runs a seeded greedy-player
  balance simulation for early/elite/boss fights, then renders four 1280×800
  PNG screenshots with a hand-written software rasterizer (5×7 bitmap font,
  shapes, gradients) and PNG encoder (node:zlib only). Screenshot output
  falls back screenshots/ → output/ → /tmp if a directory is unwritable.
- `README.md` with the three live make.fun badges, how-to-play, screenshots.
- `LICENSE` (MIT).

## Verification performed

- `node main.ts` — validation + balance sim + screenshot rendering.
- Screenshots visually inspected (title, battle at minimum).
- Inline game script extracted and syntax-checked with `node --check`.
- Grep confirms no external http references in the game; only README badges.
