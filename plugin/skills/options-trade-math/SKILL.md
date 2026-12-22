---
name: options-trade-math
description: Use when someone asks for the breakeven, max loss, max gain or profit of a call, put, spread, iron condor or 0DTE trade at expiry or before it, what an option is worth or how theta decay, delta or implied volatility affects it, or the return on a covered call, cash-secured put, wheel or roll.
---

# Options trade math

The Headroom Desk calculators give exact numbers with the method shown.

## Which tool

| The question | Tool |
|---|---|
| "I bought a 100 call for $3.45: what is my breakeven and max loss?" P/L at expiry for one leg up to 8 (spreads, iron condors, straddles) | `options_pnl_at_expiry` |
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
