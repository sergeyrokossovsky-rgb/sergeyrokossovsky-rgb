### Sergei Rokossovskii — founder of QuantState LLC

I build and run **[QuantState](https://quantstate.pro)** on my own: a market-microstructure research lab and an algorithmic-trading platform for CME index futures (ES · NQ · RTY).

**What I built:**
- **Trading engine** — event-driven C# / NinjaTrader 8 strategy:
  - ≈ 49k lines;
  - order-book liquidity registry and detectors;
  - several entry logics with shadow and combat modes;
  - a veto stack of risk and market-state gates;
  - asynchronous order lifecycle with broker reconciliation.
- **Data platform** — continuous order-book and tape recording:
  - ≈ 3.8 bn market events;
  - 79 GB of engine journals;
  - options open-interest and macro / earnings pipelines;
  - point-in-time stores with timestamp audits.
- **Research lab** — pre-registered studies, chronological DEV / VAL / TEST splits, realistic costs, bootstrap and permutation controls. Negative results are recorded and acted on.
- **Cloud platform** — FastAPI / Docker:
  - 298 endpoints, 89 tables, 769 tests;
  - licensing with assembly-hash verification;
  - over-the-air configuration (632 typed parameters, session profiles) and updates;
  - a live index service updated every minute;
  - Stripe billing, admin panel, client portal, Telegram bots.
- **Release engineering** — Developer and Commercial builds from one code base, obfuscation, signed one-click installers, staged OTA updates.

**Stack:**
- C# / .NET · NinjaTrader 8 (NinjaScript);
- Python (pandas, NumPy, SciPy, statsmodels, scikit-learn), FastAPI, SQLite, Docker, Cloudflare;
- Stripe API, Telegram Bot API, Jinja2 + Playwright, parquet.

**Public sample:** [quantstate-showcase](https://github.com/sergeyrokossovsky-rgb/quantstate-showcase) — architecture, research record, engineering log and tested modules. The production code is private.

support@quantstate.pro · [quantstate.pro](https://quantstate.pro)
