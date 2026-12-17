# Headroom Desk trading calculators (Claude plugin)

Exact trading arithmetic inside Claude. This plugin pairs five skills with the Headroom Desk calculators connector, so Claude knows when to use each calculator and how to present the result.

## Install

- **Claude (web, desktop) and Cowork:** Customize, Plugins, Discover, then search "Headroom Desk" (once the directory lists it).
- **Claude Code:** run `/plugin marketplace add headroomdesk/calculators`, then `/plugin install headroom-desk@headroom-desk`.

## What it contains

- **Connector:** the remote MCP server at `https://headroomdesk.com/mcp` (Streamable HTTP, no sign-in, read-only). 24 tools. No market data is fetched and nothing you type is stored; usage is counted only by tool name, client name and date. Privacy policy: https://headroomdesk.com/privacy/
- **Skills:**
  - `prop-firm-room`: loss-limit room, largest position inside it, consistency rules and payout checks for prop firm accounts.
  - `options-trade-math`: P/L and breakevens at expiry for up to 8 legs, model values before expiry, Black-Scholes value, Greeks, implied volatility, covered calls, cash-secured puts and rolls.
  - `position-and-risk-sizing`: position size from risk and a stop, forex lot size, futures tick value, margin and leverage, BTC perpetual liquidation price, funding cost.
  - `us-cash-account-rules`: good faith, freeriding and cash liquidation checks, T+1 settlement dates, intraday margin deadlines under FINRA Rule 4210 as amended.
  - `stock-and-dividend-math`: average cost, stock and coin trade gain or loss after fees, dividend income with and without reinvestment, annualized return.

The plugin runs no local code, hooks or scripts. Everything it does is a tool call to the connector above with the numbers you give Claude.

## Example questions

- "My FTMO 100k 2-Step account started today at $98,400 and equity is $97,100. How much room is left today, and how many lots fit with a 25-pip stop on EURUSD?"
- "Breakevens and max loss for this iron condor: sell the 440/460 strangle at 2.10 and 1.85, buy the 430/470 wings at 0.95 and 0.80."
- "I bought $5,000 of stock with unsettled cash on Monday and sold it Tuesday. Is that a good faith violation?"

Results are calculations on the numbers you supply, not trading, tax or legal advice. Firm rules are read from each firm's own pages; each result links to its method, sources and read date.

## Links

- Documentation: https://headroomdesk.com/mcp-server/
- Source and test vectors: https://github.com/headroomdesk/calculators
- Support: desk@headroomdesk.com

License: MIT.
