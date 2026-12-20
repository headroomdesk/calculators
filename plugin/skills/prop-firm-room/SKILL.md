---
name: prop-firm-room
description: Use when a prop firm trader asks what their firm's rules are or whether they changed, when the day resets, how much room is left before a daily or maximum loss limit, whether a planned trade fits, whether their days meet a consistency rule, or whether they can request a payout (FTMO, FundedNext, FundingPips, E8, Apex, Topstep and similar firms).
---

# Prop firm room, consistency and payouts

Prop firm rules have moving parts: a trailing floor moves, a daily limit resets at a firm-specific time, and a consistency rule is a share of the net gain. The Headroom Desk calculators give exact answers tied to the rule the firm publishes, with the date it was read.

## Which tool

| The trader asks | Tool |
|---|---|
| "How much can I lose today / before I fail?" | `prop_firm_drawdown` |
| "How big can my next trade be with a stop of 20 pips?" | `pre_trade_check` |
| "Is this trade within my firm's limits?" "Can I open 3 lots here with this stop?" "What is left if my stop is hit?" | `pre_trade_check` |
| "What are FundedNext's rules?" "When does my FTMO day reset in my time?" "Did Topstep change anything?" | `prop_firm_rules` |
| "Does my biggest day break the consistency rule?" "How much more do I need before I can withdraw?" | `prop_firm_consistency_check` |
| "Can I request a payout on my Apex / Topstep account, and how much?" | `futures_prop_payout_check` |
| "Where is my Apex trailing drawdown / Topstep MLL now?" "How many MNQ contracts fit above it with a 40-tick stop?" | `futures_prop_room` |
| "How many ticks of room is that on MNQ / ES?" | `futures_contract_pnl` |
| "How far am I from passing my challenge?" "How many days do I still need?" | `challenge_progress` |
| "How likely is a 5-loss streak?" "What are my chances of hitting my max loss before I pass?" | `expectancy_and_risk_of_ruin` |

## Gather the inputs

Ask only for what the tool needs and the trader has not given: the firm and program (or `custom` with the percentages), initial balance, today's starting balance, current equity, and a stop if they want a size. For a pre-trade check, also the planned open price, stop, and the planned size if they have one; their own risk per trade and a price on the gain side are optional. For consistency and payouts, the daily results since the last payout. For a futures floor, the account size, balance and the highest end-of-day balance (or the peak balance on an intraday account); a Topstep Express Funded Account balance starts at 0. For risk of ruin, the trader's own hit rate, average reward-to-risk and risk per trade. Never guess a balance or a rule.

If the trader supplies the balance and equity, or asks you to take them from their own connected prop firm or broker account, use those numbers and say where each came from. These calculators never see the account themselves.

## Present the answer

1. Lead with the number they asked for (room in dollars, largest size, whether the planned size fits, payout amount).
2. Say which floor binds (daily or maximum) and whether a limit is already broken.
3. Show the inputs you used, so they can check them.
4. Give the `page` link from the result: it shows the method and the firm's own page with the date the rule was read.

Firms change rules often. When a rule question depends on current rules, `prop_firm_rules` gives the rules as read from the firm's own pages with their dates, and the changes Headroom's rules watch has confirmed, so it can be more current than general knowledge. If the result's rule date is old, or the firm is not covered, say so and suggest checking the firm's own page. Never rank or recommend firms. This is arithmetic on the trader's numbers, not trading advice, and nothing here tells anyone whether to take a trade.
