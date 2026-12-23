---
name: position-and-risk-sizing
description: Use when someone asks how to calculate position size or lot size before entering a trade, how many shares, lots, coins or units for a 1% risk (or any percent or dollar amount) and a stop loss, how much they are risking per trade, the lot size for gold (XAUUSD), forex pairs or MT5, what a move in pips or points is worth, the margin or leverage a position uses, the liquidation price of a BTC perpetual, or funding and swap costs.
---

# Position and risk sizing

Sizing from a fixed risk is simple to state and easy to miscalculate under pressure. Use the Headroom Desk calculators.

## Which tool

| The question | Tool |
|---|---|
| "How many shares should I buy if I risk 1%?" Size from account risk and a stop | `position_size` |
| The same question on a prop firm account, checked against the firm's daily and maximum loss limits | `pre_trade_check` |
| Forex or gold lot size from risk and a stop in pips, and what each of those pips is worth | `forex_lot_size` |
| Tick or point value, P/L in ticks or dollars for ES, MES, NQ, MNQ, CL, GC and other CME contracts | `futures_contract_pnl` |
| Margin needed, largest position a balance can open, effective leverage | `margin_and_leverage` |
| Liquidation price of an isolated BTC perpetual (Binance, Bybit, Delta Exchange India) | `liquidation_price` |
| Funding or swap cost over days | `funding_cost` |

## Gather the inputs

Account balance or risk amount, entry and stop (or stop distance), instrument or contract, leverage where it matters, and the venue for liquidation. Ask for anything missing; the server fetches no prices.

On a funded or challenge account, ask which figure the percent is taken from: 1% of a $50,000 account is $500, but 1% of its $2,000 loss room is $20. Show both when the trader has not said; do not pick for them.

## Present the answer

Lead with the size or the price asked for, then the loss at the stop so the trader can see the risk in dollars. Show the inputs and give the result's `page` link for the method. These are calculations on the user's numbers, not a view on the market or on whether to trade.
