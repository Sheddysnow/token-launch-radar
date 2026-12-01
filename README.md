# Token Radar

[![Make.fun](https://make.fun/badge/token-radar-01.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![Rank](https://make.fun/badge/token-radar-01/Sheddysnow/token-launch-radar/rank.svg)](https://make.fun/bounty/token-radar-01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)
[![Reward](https://make.fun/badge/token-radar-01/Sheddysnow/token-launch-radar/reward.svg)](https://make.fun/bounty/token-radar-01?utm_source=github&utm_medium=readme&utm_campaign=token-radar-01)

Entry for the [Build the best token launch radar](https://make.fun/bounty/token-radar-01) bounty.

Token Radar reads the sealed snapshot of every protocol DefiLlama tracks, finds the ones that still record no token and are not a wrapped or staked product of one that trades, and ranks them by what their launch would be worth. It hands in a web dashboard with the board, a detail view for each protocol, and the steps to farm it.

## The model

Implied value is a model of what a launch could be worth if the protocol's record stayed as it is. It is computed from the snapshot's own figures, never from a hardcoded list of names:

- **Multiple** — the median market-cap-per-TVL of the live-token protocols in the same category, or the global median (0.2460) when a category has fewer than 3 live comparables. Multiples are clamped to 0.02–1.5.
- **Growth** — the protocol's seven-day TVL change, clamped to −60%…+120% and weighted by 0.6.
- **Maturity** — how long the protocol has run with no token, from its first listing date, rising from 0.7 to 1.2 over four years. An unknown listing date uses 365 days.

```
implied = round(tvl_usd × multiple × (1 + clamp(change_7d, −60, 120) / 100 × 0.6)
                × (0.7 + min(age_days, 1460) / 1460 × 0.5))
```

The board holds every pre-token protocol that passes the watchlist's exclusion rule: no token on record, not a wrapped, staked or bridged product, not a versioned pool, not an exchange's product. That is the whole watchlist (40 protocols) plus 158 more below the $50M floor, ranked by implied value.

## The dashboard

Open `dashboard/index.html` after a run, or serve the output directory. It is a static page with no network requests: all data is in `data.js`, written beside it by `main.ts`.

- A ranked table with implied value, TVL, seven-day growth, age and token status.
- A detail view for every protocol: its numbers, why it ranks where it does, the category multiple behind it, and a check that the page recomputes the same number `board.json` carries.
- Filters by chain, category, minimum TVL and search, plus a live-token tab that shows the set-aside protocols and the market caps that calibrate the model.
- A model panel with the formula and the calibration table.

Every farm plan is concrete — use the protocol, bridge, provide liquidity, join its community, with a cost and a time — and never claims a token, a date or a confirmed airdrop.

## Run it

Node 22, standard library only. No dependencies to install, no build step.

```sh
MAKEFUN_OUTPUT_DIR=out node main.ts --input ../input/snapshot.json
```

That writes `out/board.json`, `out/data.js`, `out/dashboard/`, `out/screenshots/` and `out/dossier.json`.

## Layout

- `main.ts` — the entry program: reads the snapshot, scores the board, copies the dashboard and screenshots, writes the dossier.
- `lib/model.ts` — the value model, the watchlist rule, the farm plans and the board checks.
- `vendor/makefun-board.ts` — the vendored dossier library, unchanged from the kit.
- `dashboard/` — `index.html`, `app.css`, `app.js`: the static dashboard.
- `board.json` — the ranked board, written by `main.ts`.
- `screenshots/` — three renders of the dashboard: the board, a detail view and a filtered view.
- `LICENSE` — MIT.

## A note before you farm

Implied value is a model, not a price, and never a promise that a token is issued. A protocol on this board records no token; that is what its record says, never proof it has none. Never pay to claim anything, and claim only from a link the protocol itself publishes.
