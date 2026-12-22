---
name: us-cash-account-rules
description: Use when a US stock trader asks whether they can use the money from a sale right away, when funds settle (T+1, settled or unsettled cash), whether a trade causes a good faith, freeriding or cash liquidation violation in a cash account at Schwab, Fidelity, Robinhood or another broker, whether the PDT (pattern day trader) rule still applies and what replaced it, or the deadline on an intraday margin call.
---

# US cash-account and intraday margin rules

These rules turn on settlement dates, weekends and market holidays, which makes them easy to misjudge. Use the Headroom Desk calculators.

## Which tool

| The question | Tool |
|---|---|
| "I sold this morning: can I buy something else with that money now?" "Will this give me a good faith violation?" "Is this freeriding?" "When do my funds settle?" | `cash_account_violation_check` |
| "I got an intraday margin call / deficit: what are the deadlines?" "Is the PDT rule gone?" "Do I still need $25,000?" | `intraday_margin_deadlines` |

## Gather the inputs

For a cash account: each purchase and sale with its date and amount, and settled cash at the start. For an intraday margin deficit: the date it arose and its amount. Ask for missing dates; do not assume them.

## Present the answer

Lead with whether a violation occurs and on which trade, or with the deadline dates. Show each settlement date used. Brokers set their own violation counts and restrictions, so note that the broker's own policy has the last word, and give the result's `page` link, which cites the rule text and its read date. This is not legal or trading advice.
