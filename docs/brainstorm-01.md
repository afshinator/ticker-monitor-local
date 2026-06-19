# Brainstorm 01 — Ticker Monitor Local

**Date:** 2026-06-19
**Phase:** 1 (Brainstorm) — Gate: shared understanding confirmed

## Intent

A personal local web app that displays AlgoAlpha Smoothed Gaussian Trend Filter signals
pulled from TradingView Desktop across multiple timeframes for a user-defined list of
tickers. Runs entirely on the local machine — no external API calls for market data.

## Architecture decisions

| Decision | Choice | Status |
|---|---|---|
| Runtime | JS runtime (Node/Deno/other), serves React frontend | `[desired]` |
| Data source | TV Desktop CDP — read Gaussian filter Pine table cells | `[desired]` |
| Fallback data path | Fetch OHLCV bars from TV, compute indicator locally in server | `[compromise]` |
| Ticker storage | Server-side persistence (cross-device) | `[desired]` |
| Frontend | React, multi-page (ticker mgmt, dashboard, settings) | `[desired]` |
| DB for tickers | browser vs server — server-side | `[desired]` |
| Auto-refresh | As fast as TV CDP can cycle through assets | `[compromise]` |
| Polll interval | Not configurable unless TV CDP can't keep up | `[compromise]` |

## Requirements

### `[desired]` — must ship

- Local web app served by a JS runtime
- Server connects to TV Desktop via CDP to read AlgoAlpha Gaussian filter signals
- Two editable, persisted textboxes: stocks list and crypto list (server-side storage)
- Dashboard: per-ticker rows × 5 timeframe columns (5m, 15m, 60h, 240h, 1D)
- Each cell displays: Bullish / Ranging / Bearish
- Dashboard highlights when a condition is met (all timeframes green OR all red)
- Condition system is extensible (more conditions in future)
- Stale data allowed only when market is closed — shows last pre-close reading
- OS desktop notifications for condition triggers (if straightforward)

### `[compromise]` — acceptable tradeoffs

- Poll rate determined by TV CDP speed, no user-configurable interval unless needed
- Fallback: compute Gaussian filter locally from TV bar data if CDP can't read table cells

### `[stack-bound]` — settled constraints

- TV Desktop must be running on host with CDP bridge (`host.docker.internal:19222`)
- Server runs on same machine as browser

### `[aspirational]` — future

- Custom condition rules beyond all-green / all-red
- Additional alert channels

## Unknowns requiring POC (Phase 3.5 candidate)

- CDP cycle time: how long for N tickers × 5 timeframes? Baseline from
  `capture-fixtures.mjs`: ~4-6s per (asset, timeframe) pair.
  - If N=10 → ~200-300s per full cycle — acceptable?
- Can TV Desktop's single chart tab limitation be worked around or is the
  setSymbol + setResolution → read cycle fast enough?

## External systems / providers

| System | Role | Dependency |
|---|---|---|
| TradingView Desktop (host) | Source of Gaussian filter signals | Required, host-side setup |
| socat bridge (host) | CDP proxy 127.0.0.1:9222 → 0.0.0.0:19222 | Required |
| `/vault/Tools/tradingview-mcp/` | CDP connection library + data helpers | Tooling, already proven |

## Non-functional expectations

| Area | Expectation |
|---|---|
| Performance | Dashboard should reflect current signals within reason (not real-time tick-by-tick) |
| Startup | App should connect to TV CDP and begin showing data within seconds |
| Resilience | If TV Desktop is not running, app should show clear disconnected state |
| Data persistence | Ticker lists survive browser close and server restart |
