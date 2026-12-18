# 🍺 Tavern Regulars

**A daily check-in tavern on Gno.land.** Show up every day, grow your streak, earn your title, and sign the guestbook — all on-chain, in one Gno realm. No server, no database, no funds held.

Built for the **Gnome Tavern Hackathon** (DoraHacks / Gno.land).

- **Realm on Onyx testnet:** https://onyx.testnets.gno.land/r/g1n2n87499qyzs4c0r2rdfqr4ll08adrjkjvzu28/tavernregulars
- **Realm path:** `gno.land/r/g1n2n87499qyzs4c0r2rdfqr4ll08adrjkjvzu28/tavernregulars`
- **Chain:** `onyx-1` · RPC `https://rpc.onyx.testnets.gno.land`

## What it does

- **Check in once per UTC day.** Consecutive days grow your streak; miss a day and it resets to 1.
- **Earn tavern titles** as your live streak grows:

  | Streak | Title |
  |---|---|
  | 1+ | 🍻 First Pint |
  | 3+ | 👋 New Face |
  | 7+ | 🪑 Familiar Face |
  | 14+ | 🍺 Regular |
  | 30+ | 👑 Tavern Legend |

- **Sign the guestbook** with a note of up to 140 bytes on every check-in. The latest 50 notes form the public feed on the realm's home page.
- **Compete on the leaderboard**, ranked by live streak, then lifetime check-ins, then who joined first.
- **Weekly "rounds" (seasons):** the realm tracks per-season check-in counts so every week is a fresh race.
- **Profile pages** at `u/<address>` show live streak, best streak, totals, season count, and the last guestbook note.
- **Events** (`CheckIn`, `NewRegular`, `BadgeEarned`) make the tavern indexable by any frontend.

## Why this design

Streaks are the smallest unit of on-chain reputation: a dated, verifiable record that an address showed up. Tavern Regulars keeps the whole loop — identity, streak math, ranking, guestbook, rendering — inside a single realm, so the "app" is just gnoweb rendering the realm's `Render` output. The day/streak mathematics lives in pure functions (`streaks.gno`) that take explicit day numbers, which makes every rule unit-testable without a chain clock.

## Architecture

```
realm/tavernregulars/
├── tavernregulars.gno        # state, CheckIn, queries, events
├── streaks.gno               # pure day/streak/badge/ranking math
├── render.gno                # gnoweb pages: home, board, u/<addr>
├── tavernregulars_test.gno   # 11 tests (math, lifecycle, render)
└── gnomod.toml
frontend/
└── index.html                # static landing page reading live stats via RPC
```

State is an `avl` tree keyed by address (one `Regular` record per address) plus a capped 50-entry guestbook feed. The realm holds **no funds**: it has no payable entry points, no owner, and no admin functions. The only external call is none at all — caller identity comes from the realm context (`cur.Previous().Address()`).

## Run the tests

Requires Go and the Gno toolchain (`gno` binary from https://github.com/gnolang/gno):

```bash
cd realm/tavernregulars
gno test -v .
```

All 11 tests pass: day/season math, streak transitions, live-streak expiry, badges, ranking order, full streak lifecycle (grow → gap → reset, best preserved), double check-in rejection, season counting, note sanitising, feed/stats, and Render output for home/board/profile pages.

## Try it on the testnet

1. Get testnet GNOT from the faucet: https://faucet.gno.land (Onyx).
2. Open the realm on gnoweb and use the **Check in** link, or call it with gnokey:

```bash
gnokey maketx call \
  -pkgpath "gno.land/r/g1n2n87499qyzs4c0r2rdfqr4ll08adrjkjvzu28/tavernregulars" \
  -func CheckIn -args "Cheers!" \
  -gas-fee 1000000ugnot -gas-wanted 2000000 -send "" \
  -broadcast -chainid onyx-1 \
  -remote https://rpc.onyx.testnets.gno.land:443 <your-key>
```

3. Watch your streak on the leaderboard, and your profile at `…/tavernregulars:u/<your-address>`.

Days are UTC days; the day flips at 00:00 UTC.

## Deploy your own copy

```bash
gnokey maketx addpkg \
  -pkgpath "gno.land/r/<your-address>/tavernregulars" \
  -pkgdir ./realm/tavernregulars \
  -gas-fee 1000000ugnot -gas-wanted 5000000 \
  -broadcast -chainid onyx-1 \
  -remote https://rpc.onyx.testnets.gno.land:443 <your-key>
```

Set `module` in `gnomod.toml` and `RealmPath` in `render.gno` to your deployed path first.

## Roadmap

- Season champions: freeze each round's top regular on-chain.
- GRC20-free "round" badges as soulbound collectibles at streak milestones.
- A tavern wall: pin the best guestbook note of each season, voted by regulars.

## License

MIT
