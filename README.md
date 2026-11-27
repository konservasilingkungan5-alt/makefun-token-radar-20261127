[![make.fun · token-radar-01](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![rank](https://make.fun/badge/token-radar-01/konservasilingkungan5-alt/makefun-token-radar-20261127/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![reward](https://make.fun/badge/token-radar-01/konservasilingkungan5-alt/makefun-token-radar-20261127/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

# Token Radar — Build the best token launch radar

A launch is the token a protocol may issue one day. This entry reads a sealed snapshot of
every protocol DefiLlama tracks, works out what each protocol's token would be worth if it
launched one, and shows it on a dashboard a reader can use.

## What it does

- **Board** (`board.json`, 198 rows): every rankable pre-token protocol in the snapshot —
  the 40-protocol watchlist (all covered) plus every other pre-token protocol that could
  launch a token of its own. Wrapped, staked and bridged products of tokens that already
  trade are set aside, as the watchlist rule does. Protocols whose token already trades are
  never mixed into the ranking: they sit in the dashboard's Live token view at market cap.
- **Model "radar-2"** (see `lib/model.ts`, fully commented):
  `implied = round(tvl_usd x categoryMultiple x (1 + clamp(change_7d, -60, 150)/100 x 0.6)
  x ageMultiplier x (1 + 0.02 x min(chains - 1, 5)))`
  Category multiples run 0.34x (DEXs, Derivatives) to 0.14x (Bridge); the age multiplier
  peaks at 1.15x at two years with no token, then falls. No protocol name is special-cased.
- **Farm plans**: 8 steps per protocol, each naming its cost in USD and its time in minutes,
  days or weeks, derived from the protocol's category, first chain, TVL and age. Nothing
  here promises an airdrop.
- **Dashboard** (`dashboard/`): dark radar theme, sortable and filterable board (search,
  category, chain), a detail view for every protocol with its model breakdown and farm plan,
  and the model printed whole. No network: all data ships in `data.js` beside the page.

## Run it

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json|directory>
```

Node 22.18+ (the grader runs Node 22.23.4), standard library only, no install, no network.
The program runs twice and writes the same bytes both times (fully deterministic).

## Layout

- `main.ts` — entrypoint: reads the snapshot, writes `board.json`, `data.js`,
  `dashboard/`, `screenshots/` and `dossier.json`.
- `lib/model.ts` — the radar-2 model, the board builder and the farm plans.
- `vendor/makefun-board.ts` — make.fun's dossier library (vendored, unchanged).
- `dashboard/` — `index.html`, `app.css`, `app.js` (36 KB total, no network).
- `screenshots/` — the board, a protocol's detail view, a filtered view (1440x900 PNG).

## Bounty

[Build the best token launch radar](https://make.fun/bounty/token-radar-01) — $1,325 total,
closes Mon 14 Dec 2026 17:00 WIB.
