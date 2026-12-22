---
name: stock-and-dividend-math
description: Use when someone asks for their average cost or average share price after buying more (averaging down or up, cost basis per share), the profit or loss and percent return on a stock or crypto trade after fees or commission, the price they need to break even, dividend income with or without reinvestment (DRIP), or an annualized return.
---

# Stock, crypto spot and dividend math

## Which tool

| The question | Tool |
|---|---|
| Average price per share after several purchases (averaging down or up) | `stock_average_cost` |
| Gain or loss on a stock trade after fees; break-even sale price | `stock_profit` |
| Gain or loss on a coin purchase and sale after exchange fees | `crypto_trade_pnl` |
| Dividend income, and reinvesting versus taking cash, year by year | `dividend_reinvestment` |
| Per-year version of a return over some days | `annualized_return` |

## Gather the inputs

Shares (or coins) and price for each purchase and sale, fees, and for dividends the starting amount, share price, yield and payment frequency. The server fetches no prices or dividend history, so these come from the user.

## Present the answer

Lead with the figure asked for, show the inputs, and give the result's `page` link for the method. Projections assume the inputs stay as given; say so. Describe the numbers without advising a purchase or sale.
