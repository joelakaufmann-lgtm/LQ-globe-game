# LQ Globe Weather MCP Bridge Integration

## Current v21 behavior

`index.html` works as a standalone file with live global weather from Open-Meteo. It now uses Celsius as its canonical temperature and derives Fahrenheit locally, so every current, feels-like, high, and low temperature displays both units without a second network request.

The globe is also ready to use a Weather MCP bridge. When a bridge URL is configured, the page tries it first and automatically falls back to direct Open-Meteo data if the bridge is unavailable or returns invalid data.

## Why a bridge is required

[weather-mcp/weather-mcp](https://github.com/weather-mcp/weather-mcp) is a Node.js MCP server that communicates over standard input/output. A browser page cannot launch `npx`, attach to a process's stdin/stdout, or act as the local MCP host. The smallest reliable architecture is:

```text
LQ Globe browser UI
        |
        | POST normalized JSON
        v
Loopback Node bridge on 127.0.0.1
        |
        | persistent MCP stdio session
        v
@dangahagan/weather-mcp
        |
        v
NOAA / Open-Meteo / supported public weather providers
```

The official project requires Node.js 18 or newer and exposes its server through `StdioServerTransport`. See its [server source](https://github.com/weather-mcp/weather-mcp/blob/main/src/index.ts), [transport declaration](https://github.com/weather-mcp/weather-mcp/blob/main/server.json), and [tool reference](https://github.com/weather-mcp/weather-mcp/blob/main/docs/TOOLS.md).

## Browser-to-bridge request

The bridge should expose one narrow endpoint, such as `POST /api/weather`, and accept only validated weather fields:

```json
{
  "schema": "lq.weather.request.v1",
  "latitude": -33.87,
  "longitude": 151.21,
  "cityName": "Sydney, Australia",
  "units": "metric",
  "days": 1,
  "detail": "summary",
  "include": ["current", "forecast", "alerts"]
}
```

Do not expose arbitrary MCP tool names or shell arguments to the browser.

## Normalized bridge response

The v21 adapter accepts this stable response shape:

```json
{
  "timezone": "Australia/Sydney",
  "timezoneAbbreviation": "AEST",
  "observedAt": "2026-07-15T14:45:00+10:00",
  "provider": {
    "upstream": "NOAA / Open-Meteo",
    "url": "https://github.com/weather-mcp/weather-mcp"
  },
  "current": {
    "conditionText": "Partly cloudy",
    "weatherCode": 2,
    "isDay": 1,
    "temperatureC": 21,
    "apparentC": 20,
    "humidityPct": 61,
    "precipitationMm": 0,
    "cloudPct": 34,
    "windKmh": 12,
    "windDirectionDeg": 160,
    "gustKmh": 20,
    "pressureHpa": 1014,
    "visibilityMeters": 18000
  },
  "day": {
    "highC": 24,
    "lowC": 14,
    "precipitationProbabilityPct": 18
  },
  "alerts": []
}
```

Weather MCP currently formats its tool results as text content, so the bridge should normalize the output server-side instead of making the browser parse Markdown. A practical bridge can call `get_weather_summary` for its richer summary and alerts while keeping structured numeric fields from the existing Open-Meteo request.

## Enabling the bridge in v21

Open the globe with a URL-encoded `weatherBridge` query parameter:

```text
index.html?weatherBridge=http%3A%2F%2F127.0.0.1%3A8787%2Fapi%2Fweather
```

Or define this configuration before the globe's application script runs:

```js
window.LQ_WEATHER_CONFIG = {
  mode: "auto",
  mcpBridgeUrl: "http://127.0.0.1:8787/api/weather",
  openMeteoFallback: true,
  timeoutMs: 8500
};
```

For the safest setup, serve the globe and `/api/weather` from the same loopback Node process. If the HTML remains a `file://` page, the bridge must handle `OPTIONS` and return a narrowly scoped CORS policy that permits the local page.

## Bridge operating rules

- Bind only to `127.0.0.1`, not every network interface.
- Keep one persistent Weather MCP child process instead of spawning `npx` per click.
- Pin and review a tested package version.
- Validate latitude as `-90..90` and longitude as `-180..180`.
- Allowlist the supported request fields; never pass browser input into a shell command.
- Use an 8-10 second upstream timeout and cache results for 5-10 minutes.
- Keep the Weather MCP `basic` preset unless additional tools are specifically needed.
- Return structured errors while preserving the globe's direct Open-Meteo fallback.

The globe exposes `window.__lqWeatherConfig()`, `window.__lqWeatherState()`, and `window.__lqIntelClockState()` for integration checks.
