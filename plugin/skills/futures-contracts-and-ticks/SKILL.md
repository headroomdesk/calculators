---
name: futures-contracts-and-ticks
description: Use when a futures trader asks how many contracts, minis or micros to trade for a dollar risk and a stop in ticks or points, what a tick or point is worth, or the profit or loss of a futures trade on ES, MES, NQ, MNQ, YM, RTY, CL, GC, MGC and other CME contracts, including on a prop firm account.
---

# Futures contracts, ticks and points

Contract sizing trips up people who come from shares or CFDs, because each contract has its own tick value. The Headroom Desk calculators use the exchange's contract specifications.

## Which tool

| The trader asks | Tool |
|---|---|
| "How many ES contracts for $1,000 of risk and a 16-tick stop?" | `futures_contract_pnl` with `loss_room` = the dollar risk and `stop_ticks` = the stop |
| "What is a tick worth on MNQ?" "What did I make on 3 MES from 7300 to 7310?" | `futures_contract_pnl` |
| "How many micros fit above my Apex or Topstep floor?" | `futures_prop_room` |

## Gather the inputs

The contract symbol, long or short, open and close price, number of contracts, and the round-trip fee if known. For a size: the dollar risk and the stop in ticks (points divided by the tick size). A size or a tick value needs no prices. Never guess a price.

## Present the answer

Lead with the whole number of contracts, or the tick value or dollar result asked for, then the loss at the stop. If a mini does not fit, the micro of the same market is one tenth of it for the index contracts; show the number and leave the choice to the trader. A stop can fill worse than its price. Give the result's `page` link for the method. This is arithmetic on the trader's numbers, not a view on the market.
