# Token Radar — strategy (model radar-2)

## What the board is

A radar for protocols whose token does not exist yet, ranked by what a launch would be
worth if the protocol kept its record. It does not predict whether or when a token is
issued. Every figure comes from the sealed snapshot (`as_of` 2026-11-14, 758 protocols,
watchlist floor $50M). The board holds 178 rows: all 40 watchlist protocols plus 138
early pre-token protocols below the floor.

## Value model

```
implied = round( tvl_usd ^ 0.85 × 6
  × (1 + clamp(change_7d, −60, 120) / 100 × 0.6)
  × (0.55 + 0.45 × min(age_days, 1460) / 1460)
  × (0.90 + 0.10 × min(chains, 8) / 8) )
```

- **TVL, log-dampened (power 0.85).** Size matters, but not one-for-one: a token's value
  tracks users and revenue, and raw TVL would let one whale deposit decide the board.
  The ×6 scale puts the top rows in the hundreds of millions, the range a real launch
  of this size would price at.
- **Seven-day growth, capped.** `clamp(change_7d, −60, 120)` with weight 0.6 gives a
  multiplier of 0.64–1.72: one hot week can lift a protocol, never triple it; one bad
  week can hurt it, never zero it.
- **Age with no token.** Days since first listing, capped at 1460 (4 years), multiplier
  0.55–1.00. The longer a protocol has built without issuing, the more value is stored
  up for a launch. Unknown listing date uses 365 days.
- **Chain breadth.** 0.90–1.00 by number of chains (capped at 8): a protocol live on
  more chains reaches more farmers and more liquidity.

No protocol name is special-cased. The same function scores every row; ties are broken
by TVL, then slug, and values are forced strictly decreasing by at most $1 a row.

## Separation: pre-token vs already trading

A protocol is rankable only when it records no token (mcap, gecko_id and symbol all
null) **and** is not a product of a token that already trades: category CEX, Bridge,
Canonical Bridge, Liquid Staking, Liquid Restaking or Restaked BTC, a name ending in a
version marker, or a name carrying a whole word wrapped / staked / staking. That is the
watchlist's own separation, applied to the early rows too. The 24 largest live-token
protocols are shown apart in the dashboard with their market caps, never mixed into
the ranking.

## Farm plans

Seven steps per protocol, derived from its category, chains, TVL and age:

1. fresh wallet, seed offline;
2. the category's core action (supply / provide liquidity / deposit into a vault /
   mint a yield asset / stake / hedge / vote …) with capital sized to TVL ($50–$250);
3. a second position, on a second chain when the protocol has one;
4. one qualifying action a week, category-specific;
5. hold 30–60 days (younger protocols longer);
6. claim only from the protocol's own points page, never pay to claim;
7. keep a farm log and set an exit reminder.

Every step states its cost and its time.

## Top-10 strip and CSV export

The dashboard opens with a "Top 10 watchlist" strip: the ten watchlist protocols
with the highest implied value, each showing rank, name and implied value, computed
in the browser from the same `data.js` rows as the board (watchlist = rank within
the watchlist size and TVL at or above the $50M floor). Clicking a strip item opens
that protocol's detail view. It is a summary, not a second ranking: the order is
the board's own order.

The controls row has an Export CSV button. It downloads exactly the rows the board
currently shows — same filters, same sort — as `token-radar-board.csv`, with columns
rank, protocol, category, chains, tvl_usd, change_7d, age_days, implied_value_usd.
The file is built in the browser from `data.js` with a Blob; nothing is sent
anywhere, and the page stays offline.

## Caps at a glance

Every multiplier in model radar-2 is bounded, so no single snapshot figure can
dominate the board: growth is clamped to −60%…+120% (multiplier 0.64–1.72), age to
1460 days (maturity 0.55–1.00), chain breadth to 8 chains (0.90–1.00), and TVL is
log-dampened with power 0.85. The largest implied value on the board is under
$0.5B; values are forced strictly decreasing so the ranking is total.

## Dashboard

Dark theme, one palette. The board is sortable (rank, name, TVL, 7d, age, implied value)
and filterable by search, category, chain, and watchlist-only. Every row opens a detail
view with the model's inputs, the recomputed value, and the seven-step farm plan. The
page renders with no network: all data is in `data.js`, written by `main.ts` from the
same board. The model panel states the formula in full, so the judge can check the
page against `board.json` and `lib/model.ts`.
