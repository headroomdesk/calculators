---
name: us-cash-account-rules
description: Use when a US stock trader asks about good faith, freeriding or cash liquidation violations in a cash account, when sale proceeds settle under T+1, or about intraday margin calls and the FINRA rule that replaced the pattern day trader rule.
---

# US cash-account and intraday margin rules

These rules turn on settlement dates, weekends and market holidays, which makes them easy to misjudge. Use the Headroom Desk calculators.

## Which tool

| The question | Tool |
|---|---|
| "Will this trade give me a good faith violation?" "Is this freeriding?" "When do my proceeds settle?" | `cash_account_violation_check` |
| "I got an intraday margin call / deficit: what are the deadlines?" "What replaced the pattern day trader rule?" | `intraday_margin_deadlines` |

## Gather the inputs

For a cash account: each purchase and sale with its date and amount, and settled cash at the start. For an intraday margin deficit: the date it arose and its amount. Ask for missing dates; do not assume them.

## Present the answer

Lead with whether a violation occurs and on which trade, or with the deadline dates. Show each settlement date used. Brokers set their own violation counts and restrictions, so note that the broker's own policy has the last word, and give the result's `page` link, which cites the rule text and its read date. This is not legal or trading advice.
