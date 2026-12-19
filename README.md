# VANTIQ V7 — Market Engine Repair Release

**Understand the market. Master your strategy.**

VANTIQ is an educational paper-trading simulator. It is not a broker, does not place real orders, and does not provide investment advice.

## What this release changes

V7 keeps the existing V6 interface, academy, practice desk, portfolio, scenarios, replay, backtest and visual strategy builder. The main changes are repairs to the underlying engine and PWA update behavior.

### Market engine
- Volatility is scaled to elapsed time using daily volatility assumptions rather than an oversized multiplier.
- Price ticks use venue-aware trading-time scaling; closed venues stop printing synthetic trades.
- Equity and futures session clocks use IANA time zones, so daylight-saving transitions are handled by the browser time-zone database.
- Futures venues have overnight sessions with a daily maintenance break; forex observes the modeled Friday-to-Sunday closure; crypto remains 24/7.
- Candle timestamps are aligned to timeframe boundaries. Live updates update OHLCV and create a new candle when a timeframe rolls over, including longer chart intervals. Cached history is reused instead of being regenerated on every chart redraw.
- Quotes use instrument-specific minimum price increments for major FX pairs, listed crypto pairs, and the futures/commodity symbols in the catalog.
- The order book remains simulated and is explicitly separate from a real exchange order book.

### Orders and portfolio accounting
- Order side, type, time-in-force, quantity, limit/stop prices and protective values are validated.
- Market orders consume simulated displayed depth and account for spread, slippage, impact and commissions. Unfilled market-order remainder is cancelled; IOC/FOK behavior is enforced for pending orders.
- Limit and stop-limit fills respect the limit price. Stop orders become market orders after triggering and can experience gap/slippage risk.
- DAY orders placed while a venue is closed queue for the next session, then expire at that session’s end even if the app was not running. GTC orders remain queued until filled or cancelled.
- Long and short positions use signed quantity accounting. Buy-to-cover, partial close, position reversal, realized P/L, fees and position averages are handled consistently.
- Protective exits avoid duplicate triggers while an exit is being processed.
- Equity curves update independently for every paper account.
- Trade history distinguishes opening fills from closing fills so analytics do not count entries as closed trades.

### Replay and testing
- Replay uses a point-in-time copy of candles, so live ticks cannot alter the bars while replay is in progress.
- The basic EMA/SMA backtest uses completed-bar signals and executes on the following bar open, with spread, slippage and commissions.
- The visual strategy runner also executes entries and rule-based exits no earlier than the next bar open; built-in protective stops/targets inspect the current bar range and use conservative gap-aware fill assumptions.
- All generated historical candles and non-crypto prices remain synthetic. Results are demonstrations, not evidence of a profitable strategy.

### Persistence, performance and PWA
- The app now uses a V7 state key and starts with a clean $10,000 paper account rather than importing V6 account data. Once V7 is running, its own account state is saved locally for subsequent visits.
- Imported state is version-gated and validated before it can replace accounts, positions, orders, prices or strategies.
- UI rendering is throttled for the order book and chart to reduce repeated canvas/DOM work on phones.
- The service worker uses a new cache version, network-first navigation, cache refresh for static assets, and client claiming so updates are less likely to leave a stale/mixed app shell installed.
- Optional Coinbase public crypto ticker reconnects with bounded backoff and stale-feed detection. Fresh crypto ticker prices are not overwritten by synthetic ticks, and crypto orders/stops continue processing while the feed is active. If the feed disconnects or goes stale, simulation resumes. Only crypto last-trade prices can be live; all other asset prices and all depth remain simulated.

## Important realism limits

This is a browser-based simulation, not a consolidated market-data terminal. The catalog prices, non-crypto ticks, synthetic history, simulated order book, event stream and fills are not official exchange data. The optional public crypto ticker is a last-trade feed, not a full executable order book. Exchange hours are practical educational approximations for the venues represented; holidays, special sessions, halts, contract rolls, corporate actions, borrow availability, margin, futures multipliers, options, routing and venue-specific fee schedules are not fully modeled.

## Run locally

```bash
python -m http.server 8080
```

Open `http://localhost:8080`. For PWA installation, use HTTPS or localhost.

Run the built-in engine regression tests with `node tests/market-engine.test.js` (Node.js required; the browser app itself has no build step).

## Files

| File | Purpose |
|---|---|
| `index.html` | Existing VANTIQ interface and UI logic |
| `market-engine.js` | Market simulation, sessions, candles, orders, accounts and backtests |
| `manifest.webmanifest` | PWA metadata |
| `sw.js` | Versioned offline shell and update strategy |
| `icon.svg` | Existing VANTIQ icon |
| `tests/market-engine.test.js` | Dependency-free engine regression checks |

## Data policy

- No paid market-data API is required.
- Stocks, ETFs, forex, commodities, bonds and futures are simulated.
- Crypto can optionally subscribe to Coinbase's public ticker WebSocket.
- No private API keys are stored in the frontend.
- Paper results are not real performance and should not be treated as predictions.
