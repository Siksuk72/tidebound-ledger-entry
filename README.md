# 🌊 Tidebound Ledger — The Drowned Archive

![cards](https://img.shields.io/badge/cards-38-1b7f79) ![relics](https://img.shields.io/badge/relics-12-d9a441) ![floors](https://img.shields.io/badge/floors-15-12405a) ![potions](https://img.shields.io/badge/potions-6-8a6fd6) ![events](https://img.shields.io/badge/events-8-c94f4f) ![enemies](https://img.shields.io/badge/enemy_kinds-14-3a3055) ![license](https://img.shields.io/badge/license-MIT-green)

**38 cards, 12 relics, 6 potions, 15 named floors, 8 events, 14 enemy kinds, one rising tide.**

Entry for the make.fun bounty [Make the best roguelike deckbuilder game](https://make.fun/bounty/best-roguelike-deckbuilder-game-20261212-1600).

You are **Mara Vell**, tide-cartographer. Below the harbour, an archive is drowning
one ledger page at a time — and the **Keeper of Hours** is shelving the last dry hour.
Chart a course through 15 named rooms (the Salt Index, the Vault of Borrowed Hours,
Madame Brine's Exchange…), build a deck of ink, salt and anchor-iron, and read every
enemy's intent before the tide reads you.

## How to play

Open `game/index.html` in desktop Chrome — no build step, no network requests,
everything (art, sound, code) is in that one file.

- **Chart:** pick a glowing room on the branching map. Three acts — the Shallows,
  the Sunken Stacks, the Keeper's Hour — end at the Keeper on floor 15.
- **Combat:** 3 Energy a turn, a hand of 5. Click a card, then click its target.
  Enemy intents above their heads show exactly what happens next; Block absorbs
  damage and fades at your next turn.
- **The Tide:** wave cards and every passing round fill the Tide gauge. At 5 pips
  it **surges** — 8 damage to all enemies, 6 Block for Mara.
- **Statuses:** Inkbleed (poison), Soaked (+50% damage taken), Frayed (−25% damage
  dealt), Resolve (+damage), Barnacles (thorns).
- **Build:** draft 1 of 3 cards after every fight (or skip and stay lean), win
  relics from elites, buy cards/relics/potions or tear a page out at the salvage
  counter, rest to heal or rewrite a card stronger, and gamble in 8 strange events.
- **Keys:** `1–9` select card · `Z X C V` target enemy · `Space` end turn ·
  `B` deck viewer · `M` mute · `Esc` close/cancel. Mouse works everywhere too.

Every run is seeded (the seed word is in the HUD) and fully reproducible.
Win by shelving the Keeper of Hours; lose, and the tide keeps the ledger.

## What's inside

- 38 original cards across starter/common/uncommon/rare, each with an upgraded `+` form
- 12 relics with real passive effects, 6 potions in a 3-slot belt
- Branching 15-floor map: combat, elites, events, rests, shops, treasure, boss
- 14 enemy kinds with telegraphed intents; the Keeper has a phase II and summons an Hour Hand
- Hand-drawn-feel SVG figures and a flooded-archive backdrop painted per act
- WebAudio synth sound effects (mutable), damage floaters, shake/lunge animations, combat log
- Deck viewer, draw/discard/exhaust piles, run stats, win and death screens

## Handing it in

`node main.ts` copies `game/` and `screenshots/` to `/output` (or
`MAKEFUN_OUTPUT_DIR`) and writes `dossier.json` via the kit's
`vendor/makefun-game.ts`, unchanged.

## License

MIT — see `LICENSE`.
