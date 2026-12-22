---
name: losing-streaks-and-risk-of-ruin
description: Use when a trader gives their own win rate and risk to reward (RR) and asks whether that win rate is enough, why they lose money although the win rate looks fine, their expectancy, the break-even percentage at that RR, the odds of a losing streak, the risk of ruin or of blowing the account, or the chance of hitting a max drawdown before passing a prop firm challenge.
---

# Expectancy, losing streaks and risk of ruin

These are counting problems that are easy to get wrong by feel or by rough simulation. The Headroom Desk calculator counts them exactly.

## Which tool

| The trader asks | Tool |
|---|---|
| "45% win rate at 2R: does that add up?" "What win rate do I need to break even at 1:3?" "My win rate looks fine, why am I losing?" | `expectancy_and_risk_of_ruin` |
| "What are the odds of 5 losses in a row?" | `expectancy_and_risk_of_ruin` with `streak_length` and `trades` |
| "What are the odds I hit a 10R drawdown before I am up 20R?" | `expectancy_and_risk_of_ruin` with `risk_per_trade`, `loss_limit` and `gain_needed` |
| "How far am I from passing?" | `challenge_progress` |

## Gather the inputs

The win rate (percent of trades that end in a gain) and the average gain as a multiple of the average loss (RR). When the average win is smaller than the average loss, RR is below 1; that is often the answer. For a loss limit and a gain needed first, the tool works in dollars: use the trader's dollar risk per trade, or, when they speak in R, set the risk to 100 so that 10R is 1,000, and say so. The figures come from the trader's own record; ask for them, never assume them.

## Present the answer

Lead with the chance or the expectancy asked for, then the break-even win rate beside the trader's own. Say what the count assumes: each trade is independent and the figures stay the same. A short record is a rough guide to the long run. Give the result's `page` link if there is one. Describe the numbers; do not say whether to keep trading a method.
