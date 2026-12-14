[![make.fun · best-fishing-game-20261213-1200](https://make.fun/badge/best-fishing-game-20261213-1200.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![rank](https://make.fun/badge/best-fishing-game-20261213-1200/mattchen1029/fishing-game-20261214/rank.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)
[![reward](https://make.fun/badge/best-fishing-game-20261213-1200/mattchen1029/fishing-game-20261214/reward.svg)](https://make.fun/bounty/best-fishing-game-20261213-1200?utm_source=github&utm_medium=readme&utm_campaign=best-fishing-game-20261213-1200)

# 🎣 Mistwater — A Day at Emberfin Lake

An original dawn-to-dusk fishing game for the [make.fun fishing bounty](https://make.fun/bounty/best-fishing-game-20261213-1200). One self-contained `game/index.html`: every pixel is canvas-drawn and every sound is synthesized with WebAudio, so it plays offline in a desktop browser with no network requests.

![Reeling in an Ember Koi](screenshots/1-reel.jpg)

## How to play

1. **Aim** with the mouse — farther casts reach deeper water and rarer fish.
2. **Cast** — hold SPACE or the mouse to charge power, release to throw.
3. **Wait** — nibbles ripple the bobber; don't strike early.
4. **Hook** — when "!" flashes, press SPACE or click instantly.
5. **Reel** — hold to reel in, but watch the line tension: red snaps the line. Ease off during surges, reel hard when the fish rests.
6. **Sell & upgrade** — press B for the lakeside shop and day log: sell the creel, buy a better rod and bait, and see what the day was worth.

Keys: `B` shop · `L` log · `H` help · `P` pause · `M` mute · `R` reel in empty · `←`/`→` fine aim.

## What's in the lake

- **8 species** from Mist Minnow to the legendary Golden Sturgeon, each with its own art, rarity, weight range, price and fighting strength
- A full **day cycle** (06:00–18:00): dawn mist, midday glitter, dusk lantern light, and an end-of-day summary
- **Shop & log**: sell the creel, upgrade through Willow → Carbon → Emberglass rods and Garden Worms → Glow Grubs → Star Lure bait (progress saves between days)
- Animated scenery: sun arc, snow-capped mountains, pine shore, lily pads, reeds, ambient fish, birds, splash particles and ripples
- Synthesized sound: cast whoosh, splashes, bite alarm, reel clicks, catch jingles and coin chimes

## Run it

```sh
node serve.ts        # then open http://localhost:8080
# or just open game/index.html in a desktop browser
```

Screenshot staging for the entry photos: `game/index.html?shot=cast|reel|catch|shop`.

## Layout

- `game/index.html` — the whole game (inline CSS/JS, no assets)
- `main.ts` — Node 22 entry that copies `game/` + `screenshots/` to `/output` and writes the dossier
- `vendor/makefun-game.ts` — make.fun library, copied from the kit unchanged
- `screenshots/` — real renders of the game

MIT licensed.
