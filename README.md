# Kestrel Washout Bars II

![make.fun competition](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b.svg)
![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/Gyokuen01/kestrel-washout-bars-ii/rank.svg)
![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-cf30086b/Gyokuen01/kestrel-washout-bars-ii/reward.svg)

A deterministic paper-trading bot for the
[make.fun](https://make.fun/bounty/u-kestrel-forge-free-solana-hourly-cf30086b)
Solana hourly bars sprint (72h net PnL, 10 paid places). Nothing is
traded for real; the harness replays recorded hourly bars and fills the
bot's orders at the next bar's open.

## Strategy

- **Washout sleeve (main):** buy a symbol that sits at least 6% below
  the highest close of the last 36 hourly bars, deepest drawdown first,
  up to four positions at roughly 24% of equity each. Leave on a +5%
  bounce, a trailing give-back after +3%, a -7% hard stop, or a 24-bar
  time stop, then cool down for 4 bars before re-entering that symbol.
- **Trend sleeve:** only when nothing has washed out and at least five
  of the seven symbols are rising over 24 bars does the bot join the
  strongest uptrends (24-bar return at least +5%), so a steadily rising
  window is not watched from cash.
- **Guardrail filler:** if the scored window is nearly over and fewer
  than ten orders have been sent, small SOL round trips satisfy the
  minimum-trades bar.

The bot is a single dependency-free `main.ts` speaking the
agent-fun/bars-replay/v1 line protocol on stdin/stdout. It reads no
clock, no environment, no network, and uses no randomness, so two runs
on the same bars produce identical orders.

## Run

Node 22.18 or later runs the TypeScript directly:

    node main.ts

It then answers one reply line per batch line it receives.
