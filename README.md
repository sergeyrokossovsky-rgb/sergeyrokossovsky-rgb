<a href="https://terminal.quantstate.pro/?f=github"><img src="images/hero.webp" width="100%" alt="QuantState Terminal. The chart everyone sees, and the market behind it"></a>

I am **Sergei Rokossovskii**, founder of **QuantState LLC**. I design, write and run its whole product line on my own: a trading terminal, an algorithm for CME futures, the research behind both and the cloud that serves them.

<p align="center">
<a href="https://terminal.quantstate.pro/download?f=github"><b>Download the terminal</b></a> &nbsp;·&nbsp;
<a href="https://terminal.quantstate.pro/demo?f=github"><b>Watch it work, 74 seconds</b></a> &nbsp;·&nbsp;
<a href="https://github.com/sergeyrokossovsky-rgb/quantstate-terminal"><b>Repository</b></a> &nbsp;·&nbsp;
<a href="https://quantstate.pro"><b>Company</b></a>
</p>

## QuantState Terminal

A desktop terminal for crypto and futures, released in December 2026 for Windows and Mac, with an app for Android and iPhone. It shows what an ordinary chart hides: where the large orders stand, who is trading right now, how far the day can go and what the options market expects.

<a href="https://terminal.quantstate.pro/demo?f=github"><img src="images/tour.webp" width="100%" alt="The terminal at work: order map, stop pulled out of an order, options, a strategy on the chart, the phone app"></a>

<table>
<tr>
<td width="50%"><img src="images/flow.webp" alt="Clusters, a common order book and tape"><br><b>Order flow</b><br>Clusters, a map of resting orders, one order book and one tape for seven exchanges. Bitstamp and Bitfinex show every order separately.</td>
<td width="50%"><img src="images/options.webp" alt="Dealer gamma by strike, the smile and the chart"><br><b>Options</b><br>Dealer gamma by strike, walls, the flip, max pain, the volatility smile and 13 strategies on Deribit and Binance data.</td>
</tr>
<tr>
<td><img src="images/code.webp" alt="Trades of a Python strategy on the chart"><br><b>Your own code</b><br>Python, C#, C++ and Pine. One strategy gives the same trades in all four, because the terminal fills the orders for every one of them.</td>
<td><img src="images/mistakes.webp" alt="Review of trading mistakes with their cost"><br><b>Trading and a journal</b><br>Orders on Binance Futures from the chart, limits for a trade, a day and a month, and 24 checks that put a price on every costly habit.</td>
</tr>
<tr>
<td><img src="images/ai.webp" alt="The assistant answers about the open chart"><br><b>An assistant that is checked</b><br>It sees the same window as you. Every number of its answer is compared with the data on the screen, and it has no access to orders.</td>
<td><img src="images/phones.webp" alt="Charts, order map and options on a phone"><br><b>The same account on a phone</b><br>Charts with delta, a live order map, option levels, and alerts that arrive when the computer is off.</td>
</tr>
</table>

| 388 | 9 | 92 | 8 | 48,000 | 500 |
|:-:|:-:|:-:|:-:|:-:|:-:|
| functions | exchanges | indicators | interface languages | lines of C# | automatic tests |

**How it is built**
- **A price only when it is proved.** Each order book is checked by the exchange's own rules: sequence numbers, checksums. 1,220,195 comparisons in one run, no differences.
- **Orders leave from a separate process.** It has its own limits, the window holds no trading keys, stops stand on the exchange even when the program is closed.
- **Models tested on days they had never seen.** The range of the day: 79% of 539 days fell into a band meant for 80%.
- **Updates are signed.** If a new version does not start, the previous one returns by itself.
- **A robot with a real mouse** presses every button of every window: 28,953 presses in the last full run, no errors.

## MicroFlow, Analytics and B2V2: tools for CME futures

| | |
|---|---|
| [**MicroFlow**](https://quantstate.pro/microflow.html) | A trading algorithm for ES, NQ, RTY and their micro contracts on NinjaTrader 8. It reacts to every trade and every change of the order book, runs several independent entry logics and gives risk gates the right to say no. About 50,000 lines of C#, 42 releases in the current line. |
| [**QuantState Analytics**](https://quantstate.pro/analytics.html) | Indicators for NinjaTrader 8: the range of the day, readiness for a large move, market structure, option levels, absorption and the map of resting orders. |
| [**B2V2**](https://quantstate.pro/b2v2.html) | A daily swing strategy for index futures with a perpetual licence for one computer. |

## What stands behind the products

| | |
|---|---|
| **Data** | 3.8 billion market events (order book and tape), 22 GB of CME options open interest, one-minute history from 2019 |
| **Research** | Rules and acceptance criteria are written before the data is opened, the test set is opened once, negative results are kept. The published range forecast for the S&P 500: 81.3% of 439 sessions inside an 80% band |
| **Cloud** | 353 API endpoints, 111 tables, 860+ tests: accounts, licences, settings delivered over the air, billing, a client portal, Telegram bots |
| **Agents** | 19 software agents with rights enforced in code, approvals bound to a hash, an audit chain and hard budgets |
| **Releases** | Two builds from one code base, signed installers, staged updates, automatic rollback |

## Repositories

| | |
|---|---|
| [**quantstate-terminal**](https://github.com/sergeyrokossovsky-rgb/quantstate-terminal) | Program files for Windows and Mac, all 388 functions, libraries and examples for Python, C# and C++ under the MIT licence, the open protocol |
| [**quantstate-showcase**](https://github.com/sergeyrokossovsky-rgb/quantstate-showcase) | How the systems of the company are built: architecture, research record, engineering log and nine tested modules |
| [**smart-flow**](https://github.com/sergeyrokossovsky-rgb/smart-flow) | Liquidity sweeps, volume and delta zones for TradingView, Pine v6 |

**Stack:** C# 14, .NET 10, Avalonia, SkiaSharp · NinjaTrader 8 · Python, FastAPI, SQLite, Docker, Cloudflare · pandas, NumPy, SciPy, LightGBM · Stripe, Telegram Bot API · Playwright

support@quantstate.pro · [quantstate.pro](https://quantstate.pro) · [Telegram](https://t.me/QuantStatePro)

<sub>Trading futures and crypto-assets involves a substantial risk of loss. QuantState products are software for analysis and automation, not investment advice.</sub>
