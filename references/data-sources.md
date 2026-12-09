
# 📡 Data sources

Good research starts with data you understand. Free data is fine for learning; know its limits before trusting a result.

## Stocks & ETFs

| Source | Cost | Notes |
|---|---|---|
| Yahoo Finance via yfinance | Free | Daily adjusted prices, decent history; unofficial, occasional gaps; **current** tickers only (survivorship bias) |
| Alpha Vantage | Free key / paid | Prices, fundamentals, options with Greeks, indicators; has an official MCP for Claude |
| Massive (formerly Polygon) | Free tier / paid | Stocks, options, FX, crypto, news; official MCP |
| Financial Datasets | Paid | Prices, statements and filings shaped for AI agents |
| SEC EDGAR | Free | Official US filings; use edgartools or the SEC EDGAR MCP |
| Broker APIs (Alpaca, IBKR, Zerodha…) | With account | Often the best free real-time data, see [brokers & APIs](brokers-and-apis.md) |
| Indian markets | Free / account | NSE/BSE via Kite MCP and community servers |

## Factors & academic data

| Source | Notes |
|---|---|
| Ken French Data Library | Free factor returns (market, size, value, momentum, profitability, investment) back to 1926. Essential for checking “is my alpha just a factor?” |
| AQR datasets | Free factor and strategy return series (value, momentum, quality, BAB, time-series momentum) |
| Open Source Asset Pricing | Free replications of 200+ published stock-return predictors |

## Macro

| Source | Notes |
|---|---|
| FRED | 800k+ US and global macro series; there's a FRED MCP for Claude. Beware revisions: use ALFRED vintages for point-in-time |
| World Bank, IMF, OECD | Cross-country macro |

## Futures, FX & options

| Source | Notes |
|---|---|
| Broker APIs (IBKR) | Futures and options data with an account |
| CBOE | VIX and index-option data, some free |
| QuantConnect | Large multi-asset dataset inside its platform; official MCP |

## Crypto & on-chain

| Source | Notes |
|---|---|
| Exchange APIs via CCXT | Free OHLCV, order books, funding rates from 100+ exchanges |
| CoinGecko | Free, keyless market data; hosted MCP |
| DexPaprika | DEX pools and trades across 30+ chains, no key |
| DefiLlama | TVL, yields, fees, stablecoins; skills for Claude |
| Bitquery | On-chain trading analytics |
| 0xArchive | Historical Hyperliquid & Lighter order books, trades, funding |

See on-chain data for what's worth measuring.

## Who's trading what (public filings)

13F holdings, insider trades, congressional trades, short interest and whale wallets: the **Jane Street live terminal** shows what Jane Street reports holding.

## Data hygiene checklist

- [ ] Adjusted for splits/dividends (or you adjust yourself)
- [ ] Dead/delisted assets included, or survivorship bias acknowledged
- [ ] Timestamps and time zones aligned
- [ ] Point-in-time: fundamentals/macro as known **then**, not as revised later
- [ ] Spot-checked: plot it, look for spikes and flat lines
