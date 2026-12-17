---
name: stock-and-dividend-math
description: Use when someone asks for their average cost per share after several purchases, the gain or loss on a stock or coin trade after fees, the break-even sale price, dividend income with or without reinvestment (DRIP), or what a return works out to per year.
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
