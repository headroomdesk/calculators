<img src="assets/icon-512.png" alt="Headroom Desk" width="96" height="96">

# Headroom Desk trading calculators (MCP server)

Exact trading arithmetic and prop firm rules for AI assistants, 32 tools: options P/L at expiry and breakevens for up to 8 legs, Black-Scholes value, Greeks and implied volatility, covered calls and cash-secured puts; stock average cost and stock P/L; CME futures tick value; dividend income with DRIP; crypto trade P/L after fees; prop-firm consistency, payout and drawdown checks, futures trailing drawdown room (Apex, Topstep), challenge progress and a pre-trade check by each firm's published rules; expectancy and risk of ruin; position size, margin, BTC perpetual liquidation price, funding cost and forex lot size; US intraday margin deadlines and cash-account violations. A free remote MCP server, read-only, no sign-in, nothing stored.

**Endpoint:** `https://headroomdesk.com/mcp` (Streamable HTTP, JSON-RPC 2.0, no authentication)
**Docs:** https://headroomdesk.com/mcp-server/
**Official MCP Registry:** `io.github.headroomdesk/calculators`

[![headroomdesk/calculators MCP server](https://glama.ai/mcp/servers/headroomdesk/calculators/badges/score.svg)](https://glama.ai/mcp/servers/headroomdesk/calculators)
[![Headroom Desk trading calculators — listed on Serverdex](https://serverdex.io/brand/badge.svg)](https://serverdex.io/server/io-github-headroomdesk-calculators?utm_source=badge)

## Claude plugin (skills + this connector)

Since server 1.6.0 (22 December 2026) the same skills are also served by the endpoint itself through the MCP Skills extension (protocol 2026-07-28), so clients that load skills from a server get them without installing the plugin. The files in `plugin/skills/` are the source; the server serves byte-identical copies.

The [`plugin/`](plugin/) folder packages eight skills that tell Claude when to use each calculator, together with this server. In Claude Code: `/plugin marketplace add headroomdesk/calculators`, then `/plugin install headroom-desk@headroom-desk`. In Claude (web, desktop) and Cowork it is listed in the connectors directory as [Headroom Desk trading calculators](https://claude.ai/directory/connectors/headroom-desk-options-calculators).

## Add it to your assistant

| Client | How |
|---|---|
| Claude (web, desktop, mobile) | Settings, Connectors: add a custom connector with the endpoint above. |
| Claude Code | `claude mcp add --transport http headroom-desk https://headroomdesk.com/mcp` |
| ChatGPT | In developer mode, create a connector with the endpoint above and no authentication. |
| Cursor | `~/.cursor/mcp.json`: `{ "mcpServers": { "headroom-desk": { "url": "https://headroomdesk.com/mcp" } } }` |
| VS Code | `.vscode/mcp.json`: `{ "servers": { "headroom-desk": { "type": "http", "url": "https://headroomdesk.com/mcp" } } }` |
| Windsurf | `mcp_config.json`: `{ "mcpServers": { "headroom-desk": { "serverUrl": "https://headroomdesk.com/mcp" } } }` |
| Gemini CLI | `settings.json`: `{ "mcpServers": { "headroom-desk": { "httpUrl": "https://headroomdesk.com/mcp" } } }` |

## Tools

| Tool | What it returns |
|---|---|
| `options_pnl_at_expiry` | Net premium, breakevens, highest and lowest P/L at expiry (or "Unlimited"), P/L at each strike, for up to 8 legs of calls, puts and shares. |
| `options_pnl_before_expiry` | Black-Scholes model estimate of a position's P/L on a later day at a given underlying price. |
| `black_scholes` | Model value per share and per contract, delta, gamma, theta per day, vega, rho. |
| `implied_volatility` | The volatility at which the model value equals a given price, or a message when none fits. |
| `covered_call` | Net debit, breakeven, return if called and if not, each with per-year figures beside it. |
| `cash_secured_put` | Cash secured, breakeven and return on cash, with per-year figures. |
| `covered_call_roll` | What a roll adds or takes away, the new breakeven and the return if called at the new strike. |
| `annualized_return` | A return over any number of days as simple and compounded per-year figures, beside the period return. |
| `call_vs_put` | For one strike and both premiums: the four positions (long/short call, long/short put) at expiry, with breakevens and P/L at chosen prices. |
| `stock_average_cost` | Average cost per share across purchases (fees optional), and the shares at a price that bring the average to a chosen figure. |
| `stock_profit` | Profit or loss on a stock trade after fees, the return on cost and the break-even sale price. |
| `crypto_trade_pnl` | P/L of a spot coin purchase and sale after percentage fees, and the break-even sale price. |
| `dividend_reinvestment` | Dividend income and value over 1-50 years, reinvested (DRIP) and taken as cash, side by side. |
| `futures_contract_pnl` | For 16 CME contracts: move in ticks and points, P/L per contract and in total, and how many ticks a loss room covers. |
| `prop_firm_consistency_check` | Largest day as a share of the net gain against a firm's consistency rule, and the gain needed for it to fit. |
| `futures_prop_payout_check` | Whether an Apex or Topstep account can request a payout now, and the most it can request. |
| `prop_firm_drawdown` | Room left before FTMO, FundedNext Stellar, FundingPips 2 Step Standard or E8 One daily and maximum loss rules break, or a custom rule. |
| `pre_trade_check` | One planned trade against a prop firm account's loss rules: room left, largest size inside it, whether a planned size fits, room left if the stop is hit, optional own risk rule, reward-to-risk. |
| `prop_firm_rules` | A prop firm's current loss-limit, reset, consistency and payout rules as read from its own pages, with dates and links, plus changes confirmed by Headroom's rules watch. |
| `prop_firm_allowed` | What FTMO, FundedNext, FundingPips, The5ers, Breakout, Apex, Topstep, Tradeify, My Funded Futures (MFFU) and Lucid Trading say about EAs and bots, copy trading, news trading, overnight and weekend holding, hedging, and VPN or VPS, by account type, with the firm's page and read date. |
| `futures_prop_room` | Futures prop maximum loss floor and room: Apex PA end-of-day or intraday trailing drawdown, Topstep trailing or static Maximum Loss Limit, with contracts that fit a stop in ticks. |
| `challenge_progress` | Gain still needed to pass a prop challenge, days left, room above the floor; Topstep Combine with its 55% rule. |
| `expectancy_and_risk_of_ruin` | Expectancy, chance of a losing run and chance of reaching a loss limit (or a gain needed) first, from the trader's own figures. |
| `intraday_margin_deadlines` | The 5th and 15th business-day dates after an intraday margin deficit (FINRA Rule 4210 from 4 June 2026) and the small-deficit test. |
| `cash_account_violation_check` | Good faith, freeriding and cash liquidation violations in a list of cash-account trades (T+1 on NYSE business days). |
| `position_size` | Position size from the share of the account accepted as a loss at the stop. |
| `forex_lot_size` | Forex or gold lot size from the risk and the stop in pips, with pip value per lot. |
| `margin_and_leverage` | Initial margin at a leverage, the largest size a balance can open, and leverage on equity. |
| `liquidation_price` | Isolated BTC perpetual liquidation price on Binance USD-M, Bybit or Delta Exchange India, by each venue's published formula. For Bybit and Delta you give the maintenance rate the venue shows. |
| `delta_trade_cost` | A BTCUSD trade on Delta Exchange India: fee, 18% GST and funding together, the break-even price, and the result after all costs. |
| `delta_option_settlement` | What a BTC option on Delta Exchange India pays at expiry on the 30-minute average, after premium, fee and GST, and the average needed to break even. |
| `funding_cost` | Cost of holding a perpetual (funding) or a forex position (swap) over days. |

No quote, interest rate, dividend yield or volatility is built in: tools that need them ask for them. When an input has no answer (a loss over 100%, a date after expiry, a price no volatility can produce), the tool returns a message, never a number.

What every answer carries:
- Exact at expiry for the numbers you typed. Not included: fees and commissions, early assignment, dividends, and what your broker does at expiry.
- Model: Black-Scholes. No early exercise, constant volatility and rate, dividends as a continuous yield. For American options (most US stock options) the price, Greeks and implied volatility are approximations, least reliable for deep in-the-money puts and around dividend dates.
- The tools do not know your broker, account type, tax position or fees.

## What is in this repository

| Path | What it is |
|---|---|
| `src/headroom_calc_v1.js` | The options engine (HeadroomCalc v1.1.0), the same file the web calculators load. Money in exact $0.0001 ticks. |
| `src/mcp_server.js` | The MCP server as first published (v1.0.1, the 8 options tools). The 16 tools added in v1.2.0 (2026-12-01) run on the same engines as the web calculators on headroomdesk.com, each tested on every deploy; their source is not in this repository yet. |
| `reference/headroom_calc_reference_v1.py` | An independent Python reference of the same arithmetic. |
| `reference/build_vectors_v1.py` | Checks the reference against published anchors (for example Hull's 4.76 / 0.81 Black-Scholes example) and writes the test vectors. |
| `tests/headroom_calc_vectors_v1.json` | 3,123 test cases from the reference. |
| `tests/run_vectors_v1.js` | Replays the vectors against the JS engine. |
| `tests/mcp_smoke.mjs` | Runs the server locally and calls the tools. |

Check it yourself (Python 3 and Node 18+):

```
cd reference && python3 -I build_vectors_v1.py && cd ..   # anchors pass; vectors regenerate byte-equal
node tests/run_vectors_v1.js tests/headroom_calc_vectors_v1.json src/headroom_calc_v1.js
node tests/mcp_smoke.mjs
```

Checked against 3,123 test cases (2026-11-20). The live server's tests also run on every deploy.

## Privacy

The server works only on the numbers in each request and keeps none of them. For each tool used it counts the tool's name, the client software's name and the date, with no IP address, identifier or input value. https://headroomdesk.com/privacy/

## Support

Questions or a wrong result: desk@headroomdesk.com. Not financial advice: arithmetic on the numbers you supply.

## Licence

MIT, see `LICENSE`.
