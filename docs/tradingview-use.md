# TradingView Desktop — LLM Integration Reference

## Architecture

```
Host machine                Docker container
┌─────────────────┐        ┌──────────────────────────┐
│ TV Desktop       │        │ Your app / agent          │
│ --remote-debug-  │        │                           │
│   ging-port=9222 │        │ Direct CDP import:        │
│   (127.0.0.1)    │        │ connection.js              │
└────────┬─────────┘        │                           │
         │                  │ OR standalone script:     │
         │ socat bridge     │ capture-fixtures.mjs       │
         │ 0.0.0.0:19222   │                           │
         │ → 127.0.0.1:9222│ OR MCP tools (if spawned) │
         │                  │                           │
         ▼                  └──────────────────────────┘
  host.docker.internal:19222
```

The bridge is a `socat` process on the host forwarding `0.0.0.0:19222 → 127.0.0.1:9222`.
From inside Docker, connect to `host.docker.internal:19222`.

---

## Does the TradingView MCP Work?

**Partially.** The server is configured in `.mcp.json` (`enabled: true`) but in this
environment only `vault-filesystem` + `context7` MCP servers are actually spawned.
The workaround — **direct CDP import** — always works and is the recommended approach.

### Three Ways to Interface (ranked by reliability)

| Method | Status | How |
|---|---|---|
| **Direct CDP import** | ✅ Proven, recommended | Import `connection.js` from `/vault/Tools/tradingview-mcp/` |
| **Standalone script** | ✅ Proven (`capture-fixtures.mjs`) | Full CDP cycle: connect → find chart → set symbol/tf → wait → read |
| **MCP tools** | ❌ Not spawned by opencode | Would use `tv_data`, `data_get_study_values` — server exists but isn't running |

```js
// Direct CDP import — always works
import { getClient, evaluate, disconnect }
  from "/vault/Tools/tradingview-mcp/src/connection.js";

const client = await getClient();
const title = await evaluate('document.title');
// ... do work ...
await disconnect();
```

---

## Prerequisites (Host Machine)

TradingView Desktop must be running with remote debugging enabled:

```bash
/opt/TradingView/tradingview --remote-debugging-port=9222 --remote-allow-origins=*
```

| Check | Command |
|---|---|
| TV Desktop running | `pgrep -f TradingView` |
| CDP port open | `ss -tlnp \| grep 9222` (expect `127.0.0.1:9222`) |
| socat bridge | `pgrep -f "socat.*19222"` |
| Docker DNS | `getent hosts host.docker.internal` from inside container |
| Chart open | TV must have a visible chart tab with the indicator applied |

Also: the docker-compose must NOT have `"9222:9222"` port mapping (conflicts with host
TV). The socat bridge uses 19222 instead.

### Install / Fix the CDP Bridge

```bash
# Copy installer from container to host, then run on host:
docker cp agent-env:/vault/Tools/tradingview-mcp/setup/install-host-bridge.sh /tmp/i.sh
sudo bash /tmp/i.sh
systemctl enable --now tv-cdp-bridge
```

After install, relaunch TradingView from the app menu (the installer adds a wrapper
that injects `--remote-allow-origins=*` into the .desktop launcher).

### Verify Connection (from inside container)

```bash
curl -s -H "Host: localhost" http://host.docker.internal:19222/json/version
```

Expected: JSON with `"Browser"` and `"webSocketDebuggerUrl"`.

### Full Diagnostic Script

```bash
./scripts/tv-cdp-setup.sh --check     # diag only
./scripts/tv-cdp-setup.sh             # setup + diag
```

---

## Extracting AlgoAlpha Smoothed Gaussian Trend Filter Signals

The indicator outputs its signal via **Pine table cells** (not standard study values).
Reading them requires accessing the internal graphics primitives API via evaluated JS.

### The Core Function (from `scripts/capture-fixtures.mjs`)

```js
async function getAlgoSignals(client) {
  const raw = await evaluate(client, `
    (function() {
      var chart = window.TradingViewApi._activeChartWidgetWV.value()._chartWidget;
      var sources = chart.model().model().dataSources();
      var items = [];
      for (var si = 0; si < sources.length; si++) {
        var s = sources[si];
        if (!s.metaInfo) continue;
        try {
          var meta = s.metaInfo();
          var name = meta.description || meta.shortDescription || '';
          if (name.indexOf('AlgoAlpha') === -1 && name.indexOf('Smoothed') === -1) continue;
          var g = s._graphics;
          if (!g || !g._primitivesCollection) continue;
          var pc = g._primitivesCollection;
          var tcOuter = pc.dwgtablecells;
          if (tcOuter) {
            var tcColl = tcOuter.get('tableCells');
            if (tcColl && tcColl._primitivesDataById && tcColl._primitivesDataById.size > 0) {
              tcColl._primitivesDataById.forEach(function(v, id) { items.push({tid: v.tid, row: v.row, col: v.col, t: v.t}); });
            }
          }
        } catch(e) {}
      }
      return items;
    })()
  `);

  if (!raw || raw.length === 0) return null;

  // Group by table ID, then by row, then by column
  const tables = {};
  for (const v of raw) {
    const tid = v.tid || 0;
    if (!tables[tid]) tables[tid] = {};
    if (!tables[tid][v.row]) tables[tid][v.row] = {};
    tables[tid][v.row][v.col] = v.t || "";
  }

  // Extract column 0 (timeframe label) → column 1 (signal)
  const signals = {};
  for (const rows of Object.values(tables)) {
    for (const rowData of Object.values(rows)) {
      const cols = Object.values(rowData).filter(Boolean);
      if (cols.length >= 2) {
        signals[String(cols[0]).trim()] = String(cols[1]).trim();
      }
    }
  }
  return signals;
}
```

**Returns:** `{ "5m": "Bullish", "15m": "Bullish", "1h": "Ranging", "4h": "Bearish", "1D": "Ranging" }`

**Signal values:** `"Bullish"`, `"Bearish"`, or `"Ranging"` — the three states of the
AlgoAlpha Smoothed Gaussian Trend Filter.

**Key internal path:** `window.TradingViewApi._activeChartWidgetWV.value()._chartWidget.model().model().dataSources()` — scan for sources whose `metaInfo().description` contains `"AlgoAlpha"` or `"Smoothed"`.

---

## Full Poll Cycle (Asset × Timeframe)

From `scripts/capture-fixtures.mjs`, the complete flow for one poll run:

```js
const apiPath = "window.TradingViewApi._activeChartWidgetWV.value()";

// For each asset:
for (const asset of ASSETS) {
  const isCrypto = asset === "BTCUSD";
  const tvSymbol = isCrypto ? `BITSTAMP:${asset}` : asset;

  // For each timeframe:
  for (const tf of TIMEFRAMES) {           // ["5","15","60","240","1D"]
    const label = TF_LABELS[ti];           // ["5m","15m","1h","4h","1D"]
    const tvTf = tf === "1D" ? "D" : tf;   // TV uses "D" not "1D"

    // Set symbol + resolution
    await evaluate(client, `${apiPath}.setSymbol(${JSON.stringify(tvSymbol)})`);
    await sleep(400);
    await evaluate(client, `${apiPath}.setResolution(${JSON.stringify(tvTf)})`);

    // Wait for chart + indicator to load
    await waitChartReady(client, asset);   // ~3s stability check
    await sleep(2500);                     // extra settle time

    // Read OHLCV bar (optional)
    const bar = await getBarData(client);

    // Read AlgoAlpha signal
    const allSignals = await getAlgoSignals(client);
    const signal = allSignals?.[label] || "Unknown";

    // Store
    console.log(`${asset} ${label}: ${signal} @ ${bar.close_price}`);
  }
}
```

### Key Timing

- `waitChartReady` polls DOM every 250ms, needs 3 consecutive stable reads (~3s minimum)
- Extra 2500ms settle after chart loads (indicator computation)
- **Total: ~4-6 seconds per (asset, timeframe) pair**
- For 3 assets × 5 timeframes = ~60-90 seconds per full poll cycle

### Crypto Symbol Convention

Use exchange prefix: `"BITSTAMP:BTCUSD"`, not bare `"BTCUSD"`.

### Timeframe Mapping

| Internal | TV `setResolution` | Display label |
|---|---|---|
| `"5"` | `"5"` | `"5m"` |
| `"15"` | `"15"` | `"15m"` |
| `"60"` | `"60"` | `"1h"` |
| `"240"` | `"240"` | `"4h"` |
| `"1D"` | `"D"` | `"1D"` |

---

## Available Tools in `/vault/Tools/tradingview-mcp/`

| Path | What it provides |
|---|---|
| `src/connection.js` | `getClient()`, `evaluate()`, `evaluateAsync()`, `disconnect()` — raw CDP wrappers |
| `src/core/data.js` | `getStudyValues()`, `getOhlcv()`, `getQuote()`, `getPineTables()`, `getPineLines()`, `getPineLabels()` |
| `src/core/indicators.js` | `setInputs()`, `toggleVisibility()` — modify indicator settings |
| `src/core/capture.js` | Screenshot capture of chart regions |
| `src/core/health.js` | Connection health check |
| `src/core/stream.js` | WebSocket streaming of chart data |
| `src/cli/` | 14 CLI commands: `tv_data`, `tv_health`, `tv_chart`, etc. |
| `src/tools/` | 15 MCP tool definitions (run only if MCP server is spawned) |

### Most Useful Functions

```js
// Read ALL indicator study values from the data window
import { getStudyValues } from "/vault/Tools/tradingview-mcp/src/core/data.js";
const result = await getStudyValues({ study_filter: "AlgoAlpha" });
// Returns: { studies: [{ name, values: { "5m": "...", "15m": "..." } }] }
// NOTE: AlgoAlpha Gaussian Filter outputs via table cells, not dataWindowView.
// Use getAlgoSignals() from capture-fixtures.mjs instead.

// Read OHLCV bar summary
import { getOhlcv } from "/vault/Tools/tradingview-mcp/src/core/data.js";
const bars = await getOhlcv({ count: 100, summary: true });

// Read Pine table data (alternate approach to getAlgoSignals)
import { getPineTables } from "/vault/Tools/tradingview-mcp/src/core/data.js";
const tables = await getPineTables({ study_filter: "AlgoAlpha" });
```

---

## Known Stability Issues

### 1. WebSocket Host Header Rejection

The `chrome-remote-interface` library's WebSocket sends `Host: host.docker.internal`
which Chrome CDP rejects (expects `Host: localhost`).

**Fix applied permanently** via `patch-package` in `/vault/Tools/tradingview-mcp/patches/`.
Survives `npm install`/`npm ci` via `postinstall` script.

If it breaks:
```bash
cd /vault/Tools/tradingview-mcp && npm install
grep -c 'headers.*Host.*localhost' node_modules/chrome-remote-interface/lib/chrome.js
# Should output: 1
```

### 2. HTTP Host Header (already fixed in connection.js)

`connection.js` line 96-97 forces `Host: localhost` on `/json/list` requests. This patch
is permanent in the source — no action needed.

### 3. `local: true` (already fixed in connection.js)

`connection.js` passes `local: true` to the CDP constructor, which skips the
`/json/protocol` HTTP fetch and uses a bundled `protocol.json`. Permanent fix.

### 4. Chart Loading Timeouts

`waitChartReady` has a 15s timeout per symbol. If TV Desktop is slow (data fetching,
indicator computation), signals can time out. Increase timeout or add retry.

### 5. TV Desktop Free Tier Bar Limit

Free tier limits visible bars (~300). The Gaussian filter needs ~500 bars for
convergence on 1D timeframes. Desktop free tier has this limit; higher-tier
subscriptions have more. This causes signal divergence on some (asset, timeframe)
pairs when comparing against the local computed version.

### 6. Single Chart Tab

The CDP connection only sees one chart tab at a time. You must `setSymbol` + `setResolution`
between each asset/timeframe — no parallel access.

### 7. Indicator Must Be Visible

The AlgoAlpha indicator must be applied and visible on the active chart tab for
`getAlgoSignals` to find it. If the indicator is removed or hidden, the function
returns `null`.

### 8. MCP Server Not Spawned by opencode

The MCP server binary exists at `/vault/Tools/tradingview-mcp/src/server.js` and
is configured in `.mcp.json`, but opencode only spawns `vault-filesystem` and
`context7` servers. Use direct CDP import instead — it always works.

---

## Quick Reference — Getting Started

```bash
# 1. Verify connection
curl -s -H "Host: localhost" http://host.docker.internal:19222/json/version

# 2. Run the capture script (proves end-to-end)
node scripts/capture-fixtures.mjs

# 3. Import in your own code
import { getClient, evaluate, disconnect }
  from "/vault/Tools/tradingview-mcp/src/connection.js";
import { getPineTables }
  from "/vault/Tools/tradingview-mcp/src/core/data.js";

const client = await getClient();
const signals = await getAlgoSignals(client);  // defined in capture-fixtures.mjs
await disconnect();
```
