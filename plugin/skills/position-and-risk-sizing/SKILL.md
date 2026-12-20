---
name: position-and-risk-sizing
description: Use when someone asks how many shares, units, lots or contracts to trade for a set risk and stop, a futures contract's tick or point value, the margin or leverage of a position, where an isolated BTC perpetual would be liquidated, or what funding or swap costs over a holding period.
---

# Position and risk sizing

Sizing from a fixed risk is simple to state and easy to miscalculate under pressure. Use the Headroom Desk calculators.

## Which tool

| The question | Tool |
|---|---|
| Size from account risk (percent or dollars) and a stop | `position_size` |
| The same question on a prop firm account, checked against the firm's daily and maximum loss limits | `pre_trade_check` |
| Forex or gold lot size from risk and a stop in pips, and what each of those pips is worth | `forex_lot_size` |
| Tick or point value, P/L in ticks or dollars for ES, MES, NQ, MNQ, CL, GC and other CME contracts | `futures_contract_pnl` |
| Margin needed, largest position a balance can open, effective leverage | `margin_and_leverage` |
| Liquidation price of an isolated BTC perpetual (Binance, Bybit, Delta Exchange India) | `liquidation_price` |
| Funding or swap cost over days | `funding_cost` |
| Expectancy per trade, chance of a losing run, chance of reaching a loss limit first, from the trader's own figures | `expectancy_and_risk_of_ruin` |

## Gather the inputs

Account balance or risk amount, entry and stop (or stop distance), instrument or contract, leverage where it matters, and the venue for liquidation. Ask for anything missing; the server fetches no prices.

## Present the answer

Lead with the size or the price asked for, then the loss at the stop so the trader can see the risk in dollars. Show the inputs and give the result's `page` link for the method. These are calculations on the user's numbers, not a view on the market or on whether to trade.
