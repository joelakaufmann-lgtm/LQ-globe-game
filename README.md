# LQ Globe — WHERE IN THE WORLD ARE THE LEGALQUANTS?

A single-file, retro-CRT terminal globe that maps the LegalQuants community
around the world — member-city beacons, meetup sites, world clocks, live
orbital/air/sea feeds, strategic-infrastructure layers, international court
seats, an AI-service operability board, LQ Radio, and a live financial
ticker. v28 adds a discovery Terminal that turns the directory into a
collection game. Read [WHY.md](WHY.md) for the story behind it.

Everything runs from one HTML file opened in a browser. No build step, no
server, no framework, no API keys.

![LQ Globe](docs/screenshot.png)

**License:** [Apache License 2.0](LICENSE) · Copyright 2026 Joel A. Kaufmann
**Contributing:** [CONTRIBUTING.md](CONTRIBUTING.md) (includes the roadmap)

---

## The game

Open `index.html` (locally, or via GitHub Pages) and you'll find yourself at
a blinking green terminal. Getting past it is the game. The entry phrase is
intentionally documented nowhere in this repository — not in the code, not
in the docs, not in the commit history. The terminal itself plays fair:
`help` tells you the command format, and the page is not shy about what it
is. LegalQuants know the way in.

No spoilers in issues or pull requests, please.

## After you're in

| Key | Function | Key | Function |
|---|---|---|---|
| `SPACE` | Auto-spin | `I` | Infrastructure suite |
| `R` | Panel | `D` | Discovery Terminal |
| `C` | World clocks | `K` | Chokepoints |
| `G` | Labels | `P` | Ports / naval bases |
| `M` | LQ Radio | `A` | Airbases |
| `O` | AI operability | `Y` | Subsea cables |
| `U` | Meetup lights | `E` | Grid layer |
| `T` | Traffic | `J` | Court seats |
| `N` | Day/night | `B` | AI data centers |
| `L` | Live/sim master | `Q` | Critical infrastructure |
| `F` | Financial ticker | `W` | Weather radar |
| `H` | World news ticker | `ESC` | Deselect |

The globe begins with directory signals waiting to be acquired. Open the
Discovery Terminal and use `help` to learn its in-game grammar. Successful
searches reveal beacons or meetup signals and add them to the Panel, whose
counters show found and remaining entries. Discovery progress persists in
the browser, while duplicate searches are harmless.

Drag to rotate, scroll to zoom, and click a found beacon for signal intel
with local time and live weather.

## Live data feeds

Every feed is best-effort with a clearly labeled deterministic simulation as
the permanent fallback — SIM is the design, not an error state. The HUD
chips (`ISS: LIVE`, `FIN: SIM`, ...) always tell the truth. No API keys are
embedded in this repository, ever.

| Layer | Source | Keyless? | Notes |
|---|---|---|---|
| ISS | wheretheiss.at | Yes | ~10 s polling |
| Aircraft | OpenSky Network | Yes (anonymous) | Relay/OAuth optional |
| Ships | aisstream.io | Key via relay only | `#sea=relay:URL` |
| Weather | Open-Meteo | Yes | Optional MCP bridge (`?weatherBridge=`) |
| AI status | Official status pages + aidown.io | Yes | 90 s auto-refresh |
| FX | ECB reference rates via Frankfurter | Yes | Day-over-day change |
| Crypto | CoinGecko (Binance fallback) | Yes | 24 h change |
| News | GDELT (Hacker News fallback) | Yes | 10 min poll; NewsAPI via bridge |
| Grid (cross-border) | Global Transmission Database | Yes (bundled) | Static open dataset, not a live feed |

The financial ticker also accepts a local MCP bridge (`#fin=bridge:URL`,
schema `lq.fin.snapshot.v1`). Details in
[docs/LQ-Financial-Ticker-Integration-v1.md](docs/LQ-Financial-Ticker-Integration-v1.md)
and [docs/LQ-MCP-Integration-Guide.md](docs/LQ-MCP-Integration-Guide.md).

## How the live data works

The globe has no server and no build step, so every live layer is a small
self-contained adapter running inside the page. They all follow the same
pattern, which is what makes the file trustworthy years from now:

1. **Direct, keyless, CORS-open sources only.** The page can only call
   APIs that allow anonymous browser requests from any origin (including
   `file://`). That constraint decides which providers are used: the ISS
   feed polls wheretheiss.at, weather comes from Open-Meteo, FX from the
   ECB's reference rates via Frankfurter, crypto from CoinGecko with
   Binance as a same-shape fallback, and world headlines from GDELT with
   Hacker News as fallback. Anything that needs an API key is
   architecturally excluded from the file itself (rule: no secrets in a
   shareable artifact) and must come through a relay or bridge instead.

2. **A poll loop with a state machine per feed.** Each adapter cycles
   `CONNECTING → LIVE`, degrades to `STALE` when data outlives roughly
   three poll intervals, drops to `SIM` after repeated failures, and can
   be toggled `OFF`. Requests carry hard timeouts (~8–10 s via
   `AbortController`); failures back off rather than busy-loop; polling
   pauses when the tab is hidden as rate-limit courtesy. Poll cadence
   matches the data: ~10 s for the ISS, 90 s for crypto and AI status,
   10 min for FX (the ECB publishes one fix per working day).

3. **The HUD never lies.** The feed chips in the top-left
   (`ISS: LIVE`, `AIR: SIM`, `FIN: SIM`, ...) are wired directly to each
   feed's state machine, and the legend shows data age. If a chip says
   SIM, you are looking at the deterministic simulation, full stop.

4. **Motion between polls is dead reckoning.** Feeds deliver fixes, not
   continuous motion. Markers never teleport: each update sets a target,
   positions interpolate toward it, and between updates objects advance
   along their last known course and speed (the ISS along its track,
   planes along heading/velocity). A 15-minute polling cadence still
   reads as continuous world traffic.

5. **The simulation is permanent, deterministic, and labeled.** Every
   layer ships with an illustrative fallback (seeded pseudo-random, so it
   is identical on every load) and switches to it automatically when a
   provider fails, throttles, or disappears. SIM rows in the financial
   tape carry a visible `SIM` badge. The file therefore works offline,
   on an airplane, and after any hobby API's eventual death.

6. **Keyed sources go through relays or bridges.** Providers that require
   credentials (ship AIS, registered OpenSky, stock indices) are reached
   through a small loopback process you run yourself, configured at
   runtime via URL parameters — `#sea=relay:URL`, `#fin=bridge:URL`,
   `?weatherBridge=URL` — or `window.LQ_*_CONFIG` objects. The key lives
   in the relay's environment, never in the HTML, and the page falls back
   to its direct sources when the relay is down. The stated direction is
   for future editions to ship a live MCP connection as a first-class
   data path — see [docs/LQ-MCP-Integration-Guide.md](docs/LQ-MCP-Integration-Guide.md).

7. **Static datasets are bundled with provenance.** Layers that don't
   change minute-to-minute (topography, infrastructure, the grid) are
   compiled into the companion files with source, license, retrieval
   date, and filter recorded in each file's header — e.g., the
   cross-border grid links come from the Global Transmission Database
   v0.1 (Brinkerink et al. 2023, CC-BY-4.0), filtered to existing
   capacity > 0 MW and drawn as MW-scaled arcs between load centers.

## Running it

- **Locally:** clone the repo, keep `index.html` and the three
  `legalquants-*.js` companions together, open `index.html`.
- **GitHub Pages:** Settings → Pages → deploy from the default branch; the
  site serves `index.html` at the root.
- **QuantsArcade cartridge:** open `index.html?arcade=1`. Arcade mode keeps
  the discovery game and deterministic simulations local, disables the
  optional live-data uplinks and local-only audio, and installs a restrictive
  browser policy that blocks third-party requests. It also implements the
  `lqai:init`, `lqai:mute`, and `lq-globe-game:ready` cabinet messages described
  in [`lqai.plugin.json`](lqai.plugin.json).

Audio note: the LQ Radio stations and boot theme look for MP3 tracks beside
the HTML (`BIANCA.mp3`, `mixkit-*.mp3`). Those tracks are not distributed in
this repository for licensing reasons — the app degrades gracefully without
them (`AUDIO LINK FAILED` in the radio panel is expected). Drop your own
licensed tracks beside `index.html` to enable the radio; `*.mp3` is
gitignored so they stay local.

## Repository layout

| Path | What it is |
|---|---|
| `index.html` | The globe (v28-based game build) — all CSS/JS inline |
| `lqai.plugin.json` | QuantsArcade cartridge metadata and cabinet message contract |
| `legalquants-arcgis-topo-v13.js` | Topographic/geography companion data |
| `legalquants-infra-v14.js` | Infrastructure-layer companion data |
| `legalquants-worldgrid-v25.js` | World grid: curated corridors + GTD cross-border links |
| `docs/` | Integration guides and data-feed plans |
| `WHY.md` | Why this exists |
| `CONTRIBUTING.md` | How to contribute + roadmap + project rules |

## Privacy

Member locations are city-level only — name of city, country, coordinates
of the city center, and timezone. No personal names, addresses, or any
other identifying information appear in the data or the code. The local
discovery save contains only stable signal IDs and no personal information.

## Integration/debug hooks

The build exposes `window.__lq*` functions for automated checks, including
`__lqV20VisualAudit()`, `__lqV21IntelWeatherAudit()`,
`__lqSignalIsolationAudit()`, `__lqPanelState()`, `__lqWeatherState()`, and
`__lqFinTickerState()`. v28 adds `__lqDiscoveryState()`,
`__lqTerminalState()`, and `__lqDiscoveryAudit()`. All audits must return
`ok: true` before a change is accepted — see CONTRIBUTING.md.

## Third-party data attributions

Topography: ArcGIS World Topo (Esri, TomTom, Garmin, FAO, NOAA, USGS,
© OpenStreetMap contributors, GIS user community); relief ETOPO1; coast/hydro
NE/GSHHG. AI data-center estimates: Epoch AI (CC BY). Cable statistics: ITU.
Grid: HIFLD / DOE CESER (US); cross-border interconnectors from the
[Global Transmission Database](https://zenodo.org/doi/10.5281/zenodo.10063445)
v0.1, Brinkerink et al. 2023, CC-BY-4.0. Feeds: wheretheiss.at, The OpenSky
Network, aisstream.io, Open-Meteo, aidown.io. Financial data: ECB reference
rates via Frankfurter, CoinGecko, Binance public API. News headlines: the
GDELT Project (linking to the originating outlets) and the Hacker News API;
ticker concept inspired by
[mrhrifat/world-news](https://github.com/mrhrifat/world-news).
Semiconductor-fab locations reference OpenStreetMap. All positions are
approximate and illustrative — not operational data. The financial tape is
informational only and is not investment advice; headlines belong to their
publishers.
