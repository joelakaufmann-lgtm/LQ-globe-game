# LQ Globe — Financial Ticker Integration (v1)

**Introduced in:** the game build (`index.html`, v27-based, 16 Jul 2026)
**Toggle:** `[F]` key or the `FIN` feed chip · start disabled with `#fin=off`
**Debug hooks:** `window.__lqFinTickerState()`, `__lqFinTickerToggle()`, `__lqFinTickerConfig()`

A scrolling market tape at the bottom of the screen (just above the footer
hints), styled to the CRT phosphor aesthetic. Hovering pauses the scroll.
The corner clock shifts up while the ticker is on. As of v24 the bar stays
invisible until the pre-boot gate and boot sequence finish — the game intro
is a pure black screen — while data fetching warms up in the background.

---

## 1. What it shows

| Group | Symbols | Source (primary → fallback) | Change figure | Poll |
|---|---|---|---|---|
| FX | EUR/USD, GBP/USD, USD/JPY, USD/CHF | Frankfurter `.dev` → `.app` (ECB reference rates) | Day-over-day between the last two ECB fixes | 10 min |
| Crypto | BTC/USD, ETH/USD, SOL/USD | CoinGecko `simple/price` → Binance `ticker/24hr` | 24-hour | 90 s |

Both sources are **keyless and CORS-open**, so the tape goes live even from
a `file://` page with no infrastructure — consistent with the project's
"no secrets in the artifact" rule. Note the FX caveat: ECB publishes one
reference fix per working day (~16:00 CET), so FX changes move once daily
and show ▲/▼ against the prior fix; the crypto pairs are the "live" motion.

## 2. Modes

`LIVE` → data flowing from at least one real source ·
`STALE` → last good data older than 3× its poll interval ·
`SIM` → all sources failed twice; tape switches to a **deterministic,
clearly labeled illustrative simulation** (every SIM row carries a `SIM`
badge — never presented as market data) ·
`CONNECTING` → first fetch in flight · `OFF` → hidden.

The chip in the HUD feed row (`FIN: LIVE` etc.) always tells the truth about
the mode, matching the ISS/AIR/SEA chip conventions. The tape is
informational only and is not investment advice.

## 3. How it is wired into the HTML (anatomy)

The module is fully self-contained so it can be lifted into other builds:

1. `<style id="fin-ticker-style">` before `</head>` — bar, tag, tape,
   up/down colors, `prefers-reduced-motion` handling, roster-open shift.
2. One line added to the footer hint (`[F] FIN`).
3. `<script id="lq-fin-ticker">` before `</body>` — an IIFE that:
   - creates `#fin-ticker` (bar) and appends a `feed-chip` to `#feed-status`;
   - runs per-group state machines with soft-fail counters
     (`maxSoftFails: 2`) and 8.5 s `AbortController` timeouts;
   - renders the tape as 4 concatenated copies animated `translateX(-50%)`
     for a seamless loop, duration scaled to content width (~56 px/s);
   - binds `[F]` with the same guards as the main key handler (ignored
     during the pre-boot gate and when focus is in an input/button);
   - pauses SIM updates when `document.hidden` (quota/battery courtesy).

Configuration merge order: defaults ← `window.LQ_FIN_CONFIG` ← URL hash
(`#fin=off`, `#fin=bridge:URL`).

## 4. Changing the symbols

Edit `CFG.fx` / `CFG.crypto` at the top of the module:

```js
fx:     [{sym:'EUR/USD', ccy:'EUR', invert:true,  dp:4}, ...],
// invert:true  → displayed as units of USD per CCY (1/rate from base USD)
// invert:false → CCY per USD (rate as returned)
crypto: [{sym:'BTC/USD', gecko:'bitcoin', binance:'BTCUSDT', dp:0}, ...],
```

Add a matching baseline in `CFG.simBase` for the SIM fallback. Frankfurter
supports any ECB-published currency; CoinGecko ids are its API ids
(`bitcoin`, `ethereum`, `solana`, ...).

## 5. MCP bridge mode (`lq.fin.snapshot.v1`)

The ticker can source the whole tape from a local MCP bridge instead of the
public APIs — useful for keyed providers or an MCP finance server. Enable:

```text
index.html#fin=bridge:http%3A%2F%2F127.0.0.1%3A8788%2Fapi%2Ffin
```

or, before the module runs:

```js
window.LQ_FIN_CONFIG = { bridgeUrl: "http://127.0.0.1:8788/api/fin" };
```

The bridge endpoint returns:

```json
{
  "schema": "lq.fin.snapshot.v1",
  "asOf": "2026-07-16T17:45:00Z",
  "fx":     [{ "sym": "EUR/USD", "px": 1.0842, "chgPct": 0.12, "dp": 4 }],
  "crypto": [{ "sym": "BTC/USD", "px": 100000, "chgPct": -0.90, "dp": 0 }]
}
```

Rules: `px` must be a positive number; `chgPct` is a percentage; `dp`
optional (display decimals). The bridge is polled every 60 s and is
best-effort — on any failure or schema mismatch the direct keyless feeds
keep running underneath. Build the bridge per `LQ-MCP-Integration-Guide.md`
(loopback only, keys server-side, allowlisted fields, timeouts).

## 6. Extending to stock indices and commodities

There is **no free, keyless, CORS-open browser source** for real-time
index/equity quotes — that data is licensed. Two compliant paths:

1. **Recommended — bridge:** get a free-tier key from a provider
   (e.g., Finnhub or Twelve Data), keep it in the bridge's environment, and
   have `/api/fin` merge index rows into the `lq.fin.snapshot.v1` payload.
   The HTML never changes and never sees the key. Mind free-tier terms:
   most cover personal/display use only, delayed data for some exchanges,
   and per-minute call caps — cache in the bridge accordingly.
2. **Not acceptable:** pasting a provider key into the HTML file. The file
   is shared; the key leaks and gets revoked (see plan doc §5.1).

For commodities (gold, oil), the same bridge path applies.

## 7. Verification checklist

Console checks after boot:

```js
__lqFinTickerState()        // {mode:'LIVE'|..., fx:{live,source,updatedAt}, crypto:{...}, items:[...]}
__lqFinTickerToggle()       // flips [F]; returns new state
__lqFinTickerConfig()       // {bridgeUrl, polls, symbols}
__lqV20VisualAudit().ok && __lqV21IntelWeatherAudit().ok && __lqSignalIsolationAudit().ok
```

v23 was verified headless (Chromium/Playwright): audits pass identically to
the v22 baseline; chip and `[F]` toggling verified; SIM fallback verified by
running with network egress blocked; deterministic SIM values confirmed
stable across reloads.
