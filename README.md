[![make.fun](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b) [![rank](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/luckyyesno/botarena-duel-arena/rank.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b) [![reward](https://make.fun/badge/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b/luckyyesno/botarena-duel-arena/reward.svg)](https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b) Bounty: https://make.fun/bounty/u-freigeist-build-botarena-a-replayable-duel-arena-99ce2e6b # BotArena — a replayable duel arena for autonomous bots

Built for the bounty "Build BotArena: a replayable duel arena for
autonomous bots" ($28 in USDC).

## Open the app

Open `game/index.html` in desktop Chrome. It is one static file, runs fully
offline, and makes no network request. No build step.

## The discipline: sealed-bid delivery orders

- A duel has exactly 30 delivery orders. Each needs 1–5 capacity units and
  pays at most 8–28 points (the price ceiling).
- Each bot starts with 24 capacity units. Cost is 3 points per unit.
- On every order both bots submit one hidden integer bid, or pass.
- A bid is valid only above cost, at or below the ceiling, with enough
  capacity left. The lowest valid bid wins; equal bids go to the fixed seat
  priority. The winner spends the capacity and earns bid − cost.
- The same order sequence is played twice with seats swapped. Higher total
  score wins the duel; equal totals are a draw.

## Screens

1. **Arena / live duel** — pick bot A, bot B and a seed; play, pause, step
   forward and back through all 60 orders (two legs) with bids, winner,
   capacity and running score visible.
2. **Replay** — reopen any finished duel from its seed and step through every
   order, with the reason each order was won or lost. The seed and the duel-log
   hash are shown and must match the live duel.
3. **Leaderboard** — round-robin of all built-in bots (every pair, both seat
   orders via the two legs, 3 seeds), wins/draws/losses, league points
   (3 per win, 1 per draw) and average score.
4. **Version comparison** — run version X and version Y against the same three
   opponents on the same seeds; see score differences and the exact orders
   where the winner changed.
5. **Developer** — the bot interface, plus JSON export/import of a full duel
   log. Import verifies the log hash and that the seed reproduces it.

## Built-in bots (deterministic)

- **Sprint** — bids cost+1, wins on volume.
- **Marge** — bids near the ceiling, lives on margin.
- **Taktik** — adapts to remaining capacity and orders left.
- **Zufall-fix** — seeded pseudo-random bids.
- **Taktik v2 / Sprint v2** — tuned variants, for the version comparison.

## Bot interface

A bot is a JavaScript function that receives the visible state and returns one
integer bid, or `null` to pass:

```js
function myBot(state) {
  // state: { size, ceiling, cost, myCap, oppCap,
  //          myScore, oppScore, ordersLeft, leg, seat, rng }
  if (state.myCap < state.size) return null; // pass
  const bid = state.cost + 2;                // small margin
  return bid <= state.ceiling ? bid : null;
}
```

`state.rng` is seeded from the duel seed, so a bot that uses it stays
deterministic: the same seed and the same two bots always produce exactly the
same duel log (same hash).

## Add a bot

Add one entry to the `BOTS` array in `game/index.html`:

```js
{ name: "MyBot", desc: "what it does", fn: state => state.cost + 1 }
```

It then appears in every picker, the leaderboard and the version comparison.

## Determinism

Orders, bot randomness and tie-breaking all derive from the seed string.
Export a duel log on the Developer screen and re-import it: the hash check and
the seed re-run must both reproduce it exactly.

## Hand in (kit)

`main.ts` (Node 22) copies `game/` and `screenshots/` to `/output` and writes
`dossier.json`. Local check:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed — see `LICENSE`.
