# 🧰 Open-source libraries for quant trading

A curated, opinionated list. Each entry gets one line on **when you'd use it**. ⭐ = good starting point. Before depending on a project, check its last commit date on GitHub; many trading libraries go quiet.

**Jump to:** Backtesting · Live trading & bots · Crypto · Indicators · Performance & risk · Portfolio optimisation · Pricing & derivatives · Data · ML & AI · Time series · Storage & compute · Visualisation · AI agents

> [!TIP]
> Looking for tools that plug straight into **Claude Code**? See MCP servers, skills & agents.

## Backtesting & research frameworks

| Project | Lang | Use it when… |
|---|---|---|
| ⭐ backtesting.py | Python | You want a small, readable single-asset backtester; great first target for Claude-written strategies |
| ⭐ vectorbt | Python | You want to test thousands of parameter combos fast with pandas/NumPy/Numba |
| bt | Python | You think in portfolios and rebalancing “algos” rather than single trades |
| pysystemtrade | Python | You want a full futures trend-following system in the style of Rob Carver's books |
| Backtrader | Python | You need an event-driven classic with lots of tutorials (development has slowed) |
| Zipline (reloaded) | Python | You want the Quantopian-style pipeline API, maintained by the ML4T author |
| PyBroker | Python | You want ML-driven strategies with walk-forward and bootstrap metrics built in |
| QuantConnect LEAN | C# / Python | You want one engine for research, backtest and live across many asset classes |
| NautilusTrader | Rust / Python | You need high performance and identical code for backtest and live |
| hftbacktest | Rust / Python | You're testing HFT / market making with queue position and latency |
| Qlib | Python | You're doing ML factor research end-to-end (Microsoft) |
| cvxportfolio | Python | You want multi-period optimisation + backtesting from Stanford's convex-optimisation group |

## Live trading engines & bots

| Project | Lang | Use it when… |
|---|---|---|
| Hummingbot | Python | Market making and arbitrage on CEXs and DEXs |
| Lumibot | Python | Simple path from backtest to live on several brokers |
| vn.py | Python | Full-featured platform popular in Chinese markets |
| ib_async | Python | Talking to Interactive Brokers from Python (successor of ib_insync) |
| alpaca-py | Python | Official Alpaca SDK, with free paper trading |

## Crypto

| Project | Lang | Use it when… |
|---|---|---|
| ⭐ CCXT | JS / Python / more | One API for 100+ exchanges: data, orders, funding |
| Freqtrade | Python | A complete crypto bot with backtesting, hyper-optimisation and dry-run |
| Jesse | Python | Clean research → live workflow for crypto strategies |
| Cryptofeed | Python | Normalised real-time websocket feeds from many exchanges |
| OctoBot | Python | Configurable bot with a web interface |

## Indicators & technical analysis

| Project | Lang | Use it when… |
|---|---|---|
| TA-Lib (Python wrapper) | C / Python | The standard library of 150+ indicators, fast |
| pandas-ta-classic | Python | Indicators directly on pandas DataFrames (community-maintained fork) |
| ta | Python | Lightweight pure-pandas indicators |

## Performance, risk & portfolio analytics

| Project | Lang | Use it when… |
|---|---|---|
| ⭐ QuantStats | Python | One line to get a full tear sheet of a return series |
| ffn | Python | Quick performance statistics and helpers |
| empyrical-reloaded | Python | Standard risk/return metrics (maintained fork) |
| pyfolio-reloaded | Python | Classic Quantopian-style tear sheets (maintained fork) |

## Portfolio optimisation

| Project | Lang | Use it when… |
|---|---|---|
| ⭐ skfolio | Python | Scikit-learn-style portfolio models with proper cross-validation |
| PyPortfolioOpt | Python | Mean-variance, Black–Litterman, HRP in a few lines |
| Riskfolio-Lib | Python | Dozens of risk measures (CVaR, drawdown) and risk-parity variants |

## Pricing & derivatives

| Project | Lang | Use it when… |
|---|---|---|
| QuantLib | C++ (Python bindings) | Industrial-grade pricing of bonds, swaps, options |
| FinancePy | Python | Readable pricing and risk for fixed income, equity, FX, credit derivatives |
| py_vollib | Python | Fast Black–Scholes, implied vol and Greeks |

## Data access

| Project | Lang | Use it when… |
|---|---|---|
| ⭐ yfinance | Python | Free daily/intraday prices from Yahoo (unofficial; fine for learning) |
| OpenBB | Python | One interface to dozens of data providers |
| pandas-datareader | Python | FRED, Fama–French factors and other remote sources |
| edgartools | Python | SEC filings, XBRL fundamentals, 13F, insider trades |
| AKShare | Python | Huge free catalogue, strongest on Chinese markets |
| FinanceDatabase | Python | Finding tickers: 300k+ symbols categorised |
| FinanceToolkit | Python | Transparent ratios and models from raw statements |

More: [data sources guide](data-sources.md)

## Machine learning & AI

| Project | Lang | Use it when… |
|---|---|---|
| scikit-learn | Python | Linear models, trees, pipelines: start here |
| LightGBM / XGBoost | C++ / Python | Gradient boosting on tabular features |
| PyTorch | Python | Deep learning when you really need it |
| Machine Learning for Trading (code) | Python | Hundreds of notebooks accompanying the ML4T book |
| FinRL | Python | Reinforcement-learning trading experiments |
| FinGPT | Python | Open financial language models and datasets |

## Time series & statistics

| Project | Lang | Use it when… |
|---|---|---|
| ⭐ statsmodels | Python | Regressions with t-stats, ADF tests, ARIMA, cointegration |
| arch | Python | GARCH models, bootstraps, unit-root tests |
| Prophet | Python | Business-style forecasting with seasonality (rarely useful for returns) |
| tsfresh | Python | Automatic time-series feature extraction |

## Storage & compute

| Project | Lang | Use it when… |
|---|---|---|
| ⭐ DuckDB | C++ | Fast SQL over parquet files on your laptop |
| ArcticDB | C++ / Python | Versioned, high-performance time-series storage (Man Group) |
| Polars | Rust / Python | A much faster DataFrame engine for big datasets |
| Ray / Dask | Python | Parallelising large parameter sweeps |

## Visualisation

| Project | Lang | Use it when… |
|---|---|---|
| mplfinance | Python | Candlestick charts with matplotlib |
| Plotly | Python | Interactive charts and dashboards |
| Lightweight Charts | JS | TradingView-style charts in your own web app |
| Streamlit | Python | Turn a research script into a dashboard in minutes |

## AI trading agents

| Project | Use it when… |
|---|---|
| TradingAgents | Studying multi-agent trading desks (analysts, researchers, trader, risk) |
| ai-hedge-fund | Learning how investor-persona agents debate (education only) |
