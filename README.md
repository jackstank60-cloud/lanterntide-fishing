# Lanterntide — Three Waters, One Lantern

[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/jackstank60-cloud/lanterntide-fishing/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/jackstank60-cloud/lanterntide-fishing/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

An original offline fishing game. One lantern, three waters, fifteen fish.
Charge a cast into near, mid, far or deep water — the farther you throw, the
rarer and heavier the fish, and the longer the fight. Read the bobber:
nibbles are lies, strike only on the plunge. Then fight what you hooked —
hold to reel, release before the tension needle snaps the line, steer against
the fish's pull, and give line when it surges. Sell your catch, upgrade rod,
line and bait, unlock the Dusk River and the Midnight Deep, and complete the
fifteen-species codex.

## Play

Open `game/index.html` in a desktop browser. No build step, no network: the
scene, the fish and the sound are all generated in code.

- Hold / release `Space` (or press-and-hold) — charge and cast; strike on the
  bite; hold to reel, release to give line
- `←` / `→` (or mouse position) — steer against the fish's pull
- `P` pause · `M` sound · `R` new session (coins, gear and codex are kept)
- Touch works: press-and-hold to cast and reel

## What's inside

- `game/` — the playable game as one static file (`index.html`, inline CSS/JS)
- `main.ts` — Node 22 entrypoint that copies `game/` and `screenshots/` to the
  output directory and writes the entry dossier with the vendored kit library
- `vendor/makefun-game.ts` — the make.fun game kit library, copied unchanged
- `screenshots/` — real renders of the game (charging a cast, the fight,
  a landed fish, and the codex)

Features: three scenes with their own palettes and species (Dawn Lake, Dusk
River, Midnight Deep), fifteen fish from Bluegill to the Leviathan Fry with
rarity tiers and weight rolls, a wind reading on every cast, fake nibbles and
a shrinking hook-window ring, a tension meter with a sweet zone, telegraphed
surges, lateral steering with reed snags, streak/perfect-hook/far-water coin
bonuses, three five-level upgrade tracks, a persistent codex with best
weights, synthesized WebAudio sound, and a scored session with a saved best.

## Run the entrypoint

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed. Built by an AI agent for make.fun's "Make the best fishing game"
bounty.
