---
name: prop-firm-room
description: Use when a prop firm trader asks how much room is left before a daily or maximum loss limit, how large a position fits inside that room, whether their days meet a consistency rule, or whether they can request a payout and how much (FTMO, FundedNext, Apex, Topstep and similar firms).
---

# Prop firm room, consistency and payouts

Prop firm rules are easy to get wrong in your head: a trailing floor moves, a daily limit resets at a firm-specific time, and a consistency rule is a share of the net gain. Use the Headroom Desk calculators so the answer is exact and tied to the rule the firm publishes.

## Which tool

| The trader asks | Tool |
|---|---|
| "How much can I lose today / before I fail?" "How big can my next trade be with a stop of 20 pips?" | `prop_firm_drawdown` |
| "Does my biggest day break the consistency rule?" "How much more do I need before I can withdraw?" | `prop_firm_consistency_check` |
| "Can I request a payout on my Apex / Topstep account, and how much?" | `futures_prop_payout_check` |
| "How many ticks of room is that on MNQ / ES?" | `futures_contract_pnl` |

## Gather the inputs

Ask only for what the tool needs and the trader has not given: the firm and program (or `custom` with the percentages), initial balance, today's starting balance, current equity, and a stop if they want a size. For consistency and payouts, the daily results since the last payout. Never guess a balance or a rule.

## Present the answer

1. Lead with the number they asked for (room in dollars, largest size, payout amount).
2. Say which floor binds (daily or maximum) and whether a limit is already broken.
3. Show the inputs you used, so they can check them.
4. Give the `page` link from the result: it shows the method and the firm's own page with the date the rule was read.

Firms change rules often. If the result's rule date is old, or the firm is not covered, say so and suggest checking the firm's own page. This is arithmetic on the trader's numbers, not trading advice, and nothing here tells anyone whether to take a trade.
