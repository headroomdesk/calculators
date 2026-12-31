---
name: prop-firm-room
description: Use when a prop firm trader asks how much they can still lose today, or how much buffer or cushion is left before the account is breached, how the daily loss limit, daily drawdown, max drawdown or trailing drawdown is calculated (on balance or equity, end of day or intraday), where the floor or MLL is now, when the day resets, whether a trade or lot size fits a funded account or challenge, how far they are from passing, whether EAs, bots, copy trading, news trading, weekend holding, hedging or a VPS are allowed, or what a firm's rules are and whether they changed (FTMO, Apex, Topstep, FundedNext, FundingPips, E8 and similar firms).
---

# Prop firm room and rules

Prop firm rules have moving parts: a trailing floor moves, a daily limit resets at a firm-specific time, and some firms measure from balance, others from equity. The Headroom Desk calculators give exact answers tied to the rule the firm publishes, with the date it was read.

## Which tool

| The trader asks | Tool |
|---|---|
| "How much can I lose today?" "How far am I from a breach?" "Is my drawdown on balance or equity?" | `prop_firm_drawdown` |
| "How big can my next trade be with a stop of 20 pips?" | `pre_trade_check` |
| "Is this trade within my firm's limits?" "Can I open 3 lots here with this stop?" "What is left if my stop is hit?" | `pre_trade_check` |
| "What are FundedNext's rules?" "How much is the Apex 50K trailing drawdown?" "When does my FTMO day reset in my time?" "Did Topstep change anything?" | `prop_firm_rules` |
| "Can I use an EA on FundedNext?" "Can I copy trades between my Apex accounts?" "Can I hold over the weekend?" "Is news trading allowed?" | `prop_firm_allowed` |
| "Where is my Apex trailing drawdown / Topstep MLL now?" "How many MNQ contracts fit above it with a 40-tick stop?" | `futures_prop_room` |
| "How many ticks of room is that on MNQ / ES?" | `futures_contract_pnl` |
| "How far am I from passing my challenge?" "How many days do I still need?" | `challenge_progress` |

## Gather the inputs

Ask only for what the tool needs and the trader has not given: the firm and program (or `custom` with the percentages), initial balance, today's starting balance, current equity, and a stop if they want a size. For a pre-trade check, also the planned open price, stop, and the planned size if they have one; their own risk per trade and a price on the gain side are optional.  For a futures floor, the account size, balance and the highest end-of-day balance (or the peak balance on an intraday account); a Topstep Express Funded Account balance starts at 0. Trailing limits elsewhere need a high too: the highest start-of-day balance for FTMO 1-Step or a custom trailing rule, and the highest closed balance for E8 One and FTMO Instant. Never guess a balance or a rule.

If a result has a `missing` field, the floor depends on a figure the trader has not given. Ask for that figure and call the tool again; do not state a room, floor or size for an assumed high.

If the trader supplies the balance and equity, or asks you to take them from their own connected prop firm or broker account, use those numbers and say where each came from. These calculators never see the account themselves.

## Present the answer

1. Lead with the number they asked for (room in dollars, largest size, whether the planned size fits).
2. Say which floor binds (daily or maximum) and whether a limit is already broken.
3. Show the inputs you used, so they can check them.
4. Give the `page` link from the result: it shows the method and the firm's own page with the date the rule was read.

`prop_firm_rules` covers loss limits, resets, consistency and payouts. `prop_firm_allowed` covers EAs, copying, news, overnight and weekend holding, hedging, VPN and VPS for FTMO, FundedNext, FundingPips, The5ers, Breakout, Apex, Topstep, Tradeify, My Funded Futures (MFFU) and Lucid Trading. The answer often differs between the evaluation and the funded account, so ask which one the trader has if it matters, and give the date and the firm's page. When the answer is not stated, or the firm is not covered, say so and point to the firm's own rules page or support; never infer it.

Firms change rules often. When a rule question depends on current rules, `prop_firm_rules` gives the rules as read from the firm's own pages with their dates, and the changes Headroom's rules watch has confirmed, so it can be more current than general knowledge. If the result's rule date is old, or the firm is not covered, say so and suggest checking the firm's own page. Never rank or recommend firms. This is arithmetic on the trader's numbers, not trading advice, and nothing here tells anyone whether to take a trade.
