---
name: prop-firm-consistency-and-payout
description: Use when a prop firm trader asks how a consistency rule works (50%, 40%, 30% or another percent), whether their biggest day breaks it, how to fix it or how much more they need to make, whether they are eligible to request a payout and how much, or why a payout was denied under the firm's published rules (Apex, Topstep, FTMO, FundedNext, FundingPips and similar firms).
---

# Consistency rule and payout checks

A consistency rule compares the biggest day with the total gain, so one large day can block a payout until the total grows. The Headroom Desk calculators work it out from the trader's daily results, with the date the firm's rule was read.

## Which tool

| The trader asks | Tool |
|---|---|
| "Did I break the consistency rule?" "How do I fix it?" "How much more do I need before I can withdraw?" | `prop_firm_consistency_check` |
| "Can I request a payout on my Apex or Topstep account, and how much?" | `futures_prop_payout_check` |
| "Does this firm have a consistency rule?" "Does it apply to the evaluation or only when funded?" "Did the payout rules change?" "What are the payout terms on FundingPips Zero or Flex?" | `prop_firm_rules` |

## Gather the inputs

The firm and program (or `custom` with the percent), and the result of each trading day in the period the rule counts. That is often since the last payout, but FundingPips counts the whole life of the account; `prop_firm_rules` says which. For a payout also the balance and account size; a Topstep Express Funded Account balance starts at 0. Ask for missing days; never guess a rule or a balance.

## Present the answer

1. Lead with whether the biggest day is within the limit, its share of the total, and how much more gain is needed if it is not.
2. For a payout, say which condition is still missing and the amount shown by the tool.
3. Show the days used and give the result's `page` link, with the date the rule was read.

For a denied payout, compare the trader's numbers with the published rule and say what the numbers show. The firm decides, and its dashboard is the authority: do not say a denial was right or wrong. Never rank or recommend firms. This is arithmetic, not trading or legal advice.
