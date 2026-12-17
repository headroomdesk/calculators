---
name: options-trade-math
description: Use when someone asks for the P/L, breakevens, max gain or max loss of an option trade or spread at expiry or before it, an option's Black-Scholes value, Greeks or implied volatility, or the numbers on a covered call, cash-secured put or a roll.
---

# Options trade math

Option payoffs with several legs are where in-conversation arithmetic slips. Use the Headroom Desk calculators for exact numbers.

## Which tool

| The question | Tool |
|---|---|
| P/L, breakevens, highest and lowest P/L at expiry (spreads, iron condors, straddles, up to 8 legs) | `options_pnl_at_expiry` |
| Call versus put at one strike | `call_vs_put` |
| What the position may be worth before expiry at a price and date | `options_pnl_before_expiry` |
| Theoretical value and Greeks | `black_scholes` |
| Implied volatility from a market price | `implied_volatility` |
| Covered call, cash-secured put, rolling a written call | `covered_call`, `cash_secured_put`, `covered_call_roll` |
| Per-year version of a return | `annualized_return` |

## Gather the inputs

Each leg: call, put or stock; long or short; quantity; strike; premium per share. For model estimates also the underlying price, days to expiry, volatility and rate. The server fetches no market data, so every price, volatility and rate comes from the user. Ask for missing values; never fill them in.

## Present the answer

Lead with what they asked (breakevens, max loss, value). Label model values as estimates; results at expiry are exact. Mention what is left out (fees, early assignment, dividends). Give the `page` link from the result for the method. Describe the numbers; do not say whether to place the trade.
