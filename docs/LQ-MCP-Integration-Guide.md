# LQ Globe — MCP Integration Guide

How to give the single-file LQ Globe HTML access to MCP (Model Context
Protocol) servers — weather, finance, legal data, anything. This generalizes
the pattern already designed in `LQ-Weather-MCP-Bridge-Integration-v1.md`
and implemented for the v23 financial ticker.

---

## 1. The core constraint

A browser page **cannot be an MCP host directly** for most MCP servers:

- Most MCP servers (including weather-mcp) speak **stdio** — they are child
  processes reading stdin and writing stdout. A browser cannot launch
  `npx`, spawn processes, or attach to stdio.
- Even for MCP servers that speak **Streamable HTTP**, the browser would
  need CORS headers the server may not send, and any API key or OAuth token
  the server needs would end up visible in a shareable HTML file — which
  violates the project's "no secrets in the artifact" rule.

So the globe never talks MCP protocol itself. It talks **plain JSON over
loopback HTTP** to a small local bridge, and the bridge is the real MCP host.

```text
LQ Globe browser UI  (file:// or localhost)
        |
        |  GET/POST normalized JSON  (one narrow endpoint per capability)
        v
Loopback Node bridge on 127.0.0.1   <-- holds keys, validates input
        |
        |  MCP session (stdio child process, or HTTP client)
        v
MCP server (weather-mcp, finance server, legal-data server, ...)
        |
        v
Upstream providers
```

This is the same relay pattern the live-data plan already mandates for
aisstream (§4.4 of `LQ-Globe-Live-Data-Integration-Plan.md`).

## 2. What the globe already exposes

Two integrations follow this pattern today:

| Capability | Enable via | Config object | Schema | Debug hook |
|---|---|---|---|---|
| Weather | `?weatherBridge=<url-encoded URL>` | `window.LQ_WEATHER_CONFIG` | `lq.weather.request.v1` | `__lqWeatherState()` |
| Finance (v23) | `#fin=bridge:<url-encoded URL>` | `window.LQ_FIN_CONFIG` | `lq.fin.snapshot.v1` | `__lqFinTickerState()` |
| News (v25) | `#news=bridge:<url-encoded URL>` | `window.LQ_NEWS_CONFIG` | `lq.news.snapshot.v1` | `__lqNewsTickerState()` |

All three adapters try the bridge first and **fall back automatically** to
their direct keyless sources (Open-Meteo; Frankfurter/CoinGecko;
GDELT/Hacker News) if the bridge is down or returns invalid data. That
fallback is a hard design rule for any new MCP-backed layer. The news
bridge is the natural home for a NewsAPI key (the approach used by
github.com/mrhrifat/world-news): `lq.news.snapshot.v1` is simply
`{"schema":"lq.news.snapshot.v1","items":[{"title","src","url"}]}`.

## 3. Building a bridge (worked example)

A minimal Node bridge that hosts an MCP stdio server and exposes one narrow
endpoint. Requires Node 18+.

```js
// bridge.js — npm i @modelcontextprotocol/sdk express
import express from "express";
import { Client } from "@modelcontextprotocol/sdk/client/index.js";
import { StdioClientTransport } from "@modelcontextprotocol/sdk/client/stdio.js";

const app = express();
app.use(express.json({ limit: "16kb" }));

// ONE persistent MCP session — never spawn per request
const transport = new StdioClientTransport({
  command: "npx",
  args: ["-y", "@dangahagan/weather-mcp"],   // pin a reviewed version
  env: { ...process.env },                   // keys live HERE, not in HTML
});
const mcp = new Client({ name: "lq-bridge", version: "1.0.0" });
await mcp.connect(transport);

// Narrow CORS: the globe runs from file:// (Origin: null) or localhost
app.use((req, res, next) => {
  const o = req.headers.origin;
  if (o === "null" || /^https?:\/\/(127\.0\.0\.1|localhost)(:\d+)?$/.test(o ?? ""))
    res.set("Access-Control-Allow-Origin", o);
  res.set("Access-Control-Allow-Methods", "GET,POST,OPTIONS");
  res.set("Access-Control-Allow-Headers", "content-type");
  if (req.method === "OPTIONS") return res.sendStatus(204);
  next();
});

app.post("/api/weather", async (req, res) => {
  const { latitude, longitude } = req.body ?? {};
  // allowlist + validate EVERY field; never pass tool names or shell args through
  if (typeof latitude !== "number" || latitude < -90 || latitude > 90 ||
      typeof longitude !== "number" || longitude < -180 || longitude > 180)
    return res.status(400).json({ error: "invalid coordinates" });
  try {
    const out = await mcp.callTool(
      { name: "get_weather_summary", arguments: { latitude, longitude } },
      undefined, { timeout: 9000 });
    // normalize server-side: the globe gets stable numeric JSON, never raw
    // MCP text/markdown to parse
    res.json(normalizeToLqWeatherV1(out));
  } catch (e) {
    res.status(502).json({ error: "upstream", detail: String(e?.message ?? e) });
  }
});

app.listen(8787, "127.0.0.1");   // loopback ONLY — never 0.0.0.0
```

Then open the globe with the bridge configured:

```text
index.html?weatherBridge=http%3A%2F%2F127.0.0.1%3A8787%2Fapi%2Fweather
```

For a **remote/Streamable-HTTP** MCP server, swap `StdioClientTransport`
for `StreamableHTTPClientTransport` and keep everything else — the bridge
still holds credentials and still normalizes output.

## 4. Bridge operating rules (non-negotiable)

Carried over from the weather bridge doc and applied to every capability:

1. Bind only to `127.0.0.1`, never every interface.
2. One persistent MCP child per server; reconnect with backoff + jitter.
3. Pin and review package versions before running them.
4. Allowlist request fields; validate ranges; never pass browser input into
   a shell command or an arbitrary MCP tool name.
5. Expose **one narrow endpoint per capability** (`/api/weather`,
   `/api/fin`), not a generic "call any tool" endpoint.
6. 8–10 s upstream timeouts; cache 5–10 min where the data allows.
7. Return structured errors; the globe's direct-source fallback must keep
   working when the bridge is down.
8. Keys live in the bridge's environment, never in the HTML artifact.

## 5. Adding a NEW MCP-backed layer to the globe

The v23 financial ticker is the template. Steps:

1. **Define a versioned snapshot schema** the browser will consume, e.g.
   `lq.docket.snapshot.v1`. Numeric fields, ISO timestamps, no markdown.
2. **Write the adapter module** as a self-contained IIFE in its own
   `<script>` block before `</body>`: config from `window.LQ_<X>_CONFIG`
   and a URL-hash parameter; `fetchJSON` with `AbortController` timeout;
   LIVE / STALE / SIM / OFF state machine; a `feed-chip` appended to
   `#feed-status`; a `window.__lq<X>State()` debug hook.
3. **Keep a deterministic SIM fallback** rendering the same UI so the layer
   is demonstrable with zero infrastructure.
4. **Guard the keyboard shortcut** the way the main handler does: ignore
   when `window.__lqPrebootActive()` is true, when focus is in a text
   input, or when the event target is a button/link.
5. **Add the endpoint to your bridge** following §3–§4.
6. **Update** the footer hint line, README controls table, and this guide's
   table in §2.

## 6. Candidate MCP integrations for this project

- **Court dockets / legal data** — a legal-data MCP server feeding the
  existing COURTS layer (filings ticker per court seat).
- **News/alerts** — headline chips per jurisdiction on beacon selection.
- **Finance depth** — indices and commodities through a keyed provider
  behind the bridge (see `LQ-Financial-Ticker-Integration-v1.md` §6).
- **Weather radar** — replacing the WX SIM layer via the weather bridge.

See CONTRIBUTING.md §5 for the full roadmap.
